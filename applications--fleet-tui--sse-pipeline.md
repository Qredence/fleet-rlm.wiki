# SSE pipeline

Active contributors: Zachary BENSALEM, Zochory

The SSE pipeline is the chain that turns one `POST /api/sessions/{id}/turns` response into store mutations in the Fleet TUI. It runs from the HTTP client through strict stream grammar enforcement, generated chunk validation, two wire adapters, one source-agnostic reducer, and two thin projection facades, ending in `store.dispatch`.

## Purpose

A Turn submission opens an AI SDK UI v1 SSE stream from the backend projector (`src/fleet_rlm/api/sse.py`). The client must fail fast on any protocol violation, reconcile live streaming and durable reload through one shared state machine, and never let wire-format casing or wrapper quirks leak past the adapters. P24 replaced per-source projection logic with a canonical event vocabulary plus one reducer; this page documents that design.

## Pipeline stages

| Stage | Type / function | File | Role |
| --- | --- | --- | --- |
| Request | `FleetApiClient.streamTurn` | `tools/fleet-tui/src/fleet-api-client.ts` | POSTs the Turn with `Idempotency-Key`; asserts the `x-vercel-ai-ui-message-stream: v1` header |
| Lifecycle | `streamFleetTurn`, `StreamLifecycle` | `tools/fleet-tui/src/fleet-turn-stream.ts` | One network retry; enforces start → parts → terminal → `[DONE]` |
| Framing | `parseSSE`, `parseUIChunk` | `tools/fleet-tui/src/sse.ts` | Data-frame splitting; validates every chunk against generated tables |
| Validation tables | `chunkTypes`, `dataFieldChecks` | `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` | Generated from `openapi.yaml` by `scripts/generate_tui_chunk_validation.py`; never hand-edited |
| Vocabulary | `CanonicalEvent` (20 kinds) | `tools/fleet-tui/src/tui/canonical.ts` | Closed semantic union mirrored from `src/fleet_rlm/events/canonical.py` |
| Live adapter | `adaptLiveChunk` | `tools/fleet-tui/src/tui/live-adapter.ts` | SSE chunk → canonical events; owns all snake/camel and wrapper compat |
| Durable adapter | `adaptDurableTurns` | `tools/fleet-tui/src/tui/durable-adapter.ts` | Committed `FleetTurn` parts → canonical events with positional ids |
| Reducer | `TurnEventReducer` | `tools/fleet-tui/src/tui/turn-reducer.ts` | Canonical → `StoreEvent`; owns all accumulation, pairing, and dedupe state |
| Facades | `LiveTurnProjector`, `projectDurableTurns` | `tools/fleet-tui/src/tui/live-projection.ts`, `tools/fleet-tui/src/tui/durable-projection.ts` | Stable call sites for the runner and hydration |
| Sink | `ConversationStore` | `tools/fleet-tui/src/tui/store.ts` | Atomic hydration; pure `reduce`; terminal settlement |

## How it works

```mermaid
graph TD
    REQ[streamTurn request] --> OPEN[headers committed + X-Fleet-Run-ID]
    OPEN --> RETRY{network error, status 0?}
    RETRY -->|one retry, same Idempotency-Key| REQ
    RETRY -->|no| GEN[streamFleetTurn]
    GEN --> PARSE[parseSSE frames]
    PARSE --> VALID[parseUIChunk validation]
    VALID --> LC[StreamLifecycle grammar]
    LC --> ADAPT[adaptLiveChunk / adaptDurableTurns]
    ADAPT --> RED[TurnEventReducer]
    RED --> STORE[store.dispatch]
```

### Strict stream lifecycle

`StreamLifecycle` in `tools/fleet-tui/src/fleet-turn-stream.ts` is the grammar enforcer. Legal order: optional transient `data-status` heartbeats, exactly one `start` (or, on claim/preparation failure, a startless `error`/`abort` terminal), balanced `start-step`/`finish-step` pairs, per-id balanced reasoning/text streams and tool calls, exactly one terminal (`finish` or `abort`), then exactly one `[DONE]` last. Any duplicate start, chunk after terminal, unclosed stream, `finish:error` without a preceding `error`, or `[DONE]` out of place throws immediately and the runner treats the stream as interrupted. The same class is exported so `tools/fleet-tui/src/tests/stream-fixture.test.ts` can validate a backend golden stream through the live grammar.

### Bounded same-key retry

`openWithOneNetworkRetry` retries the POST exactly once, and only when the error has `status` 0 (the `FleetApiError` code for "cannot connect") and the AbortSignal has not fired. The retry reuses the same `Idempotency-Key`, so a duplicated request resolves to the same Run on the backend. The run id is also surfaced from the `X-Fleet-Run-ID` response header via `onRunId` so the operator can cancel even if the stream is cut before the `start` chunk arrives.

### Generated validation

`tools/fleet-tui/src/sse.ts` is the strictest consumer of the wire contract: every non-`[DONE]` frame must parse as JSON and satisfy both the chunk-type set and the per-type field checks generated into `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` by `make api-sync`. A backend emission that violates the table throws "Fleet API returned an invalid AI SDK UI stream chunk" mid-stream. The contract therefore lives in three coordinated places: typed transport models (`src/fleet_rlm/api/ui_stream.py`), the backend projector (`src/fleet_rlm/api/sse.py`), and the regenerated validator tables, locked together by the golden-stream fixture test.

### The P24 canonical-events redesign

Before P24, live SSE chunks and durable reload parts each had their own projection code with duplicated fold state. P24 (`feat(events)`, #463) introduced the closed 20-kind `CanonicalEvent` union in `tools/fleet-tui/src/tui/canonical.ts`, mirroring `src/fleet_rlm/events/canonical.py`:

- `adaptLiveChunk` in `tools/fleet-tui/src/tui/live-adapter.ts` is the only place live wire compat is resolved: snake/camel aliases (`skill_id`/`skillId`), the wrapped `data-usage` payload, and `messageMetadata` keys (`delivery`, `traceId`, `durationMs`, `checkpointVersion`).
- `adaptDurableTurns` in `tools/fleet-tui/src/tui/durable-adapter.ts` is the only place reload compat is resolved: camelCase `UIMessagePart` keys, unwrapped usage, merged `dynamic-tool` input/output states, and positional stream ids (`{turnId}:{index}`). Lifecycle edges (`turn_start`, `turn_status`, `turn_finish` semantics) are live-only by design; reload emits `turn_context` for run-id scoping and synthesizes a `warning` event carrying the `traceId` for assistant turns.
- `TurnEventReducer` in `tools/fleet-tui/src/tui/turn-reducer.ts` consumes nothing but canonical events. It owns, exactly once: delta accumulation for reasoning/text/code/output, text→structured-result replacement with narrative folding, tool call/result pairing, occurrence-based id dedupe (`{id}:{occurrence}`), and the per-run execution summary on usage messages.
- `serializeCanonicalEvent` in `tools/fleet-tui/src/tui/canonical.ts` mirrors the backend's `canonical_event_to_json` so cross-language fixtures share one stable snake_case representation.

### Store settlement

`ConversationStore` in `tools/fleet-tui/src/tui/store.ts` applies `session/hydrate` atomically: the initial durable `StoreEvent[]` list is folded against a fresh state in one dispatch, and the run record is reset to idle afterwards. On `run/finish`, `run/cancelled`, or `run/interrupted`, `settleStreamingMessages` flips any still-streaming text/code/output messages belonging to that run to non-streaming so a truncated stream never leaves permanent spinners. Pending skill selections cap at 4 and pending attachments at 8.

## Integration points

- Backend event source: `src/fleet_rlm/events/canonical.py` defines the vocabulary mirrored in `tools/fleet-tui/src/tui/canonical.ts` — see [Canonical semantic events and unified reducer (P24)](features--canonical-events).
- Wire transport: `src/fleet_rlm/api/sse.py` — see [SSE transport contract](api--sse-stream) and [Live native streaming over SSE](features--native-streaming).
- Stream consumer: `RunController` in `tools/fleet-tui/src/tui/runner.ts` feeds validated chunks into `LiveTurnProjector` and dispatches the resulting events; see [Commands](applications--fleet-tui--commands) for submission/cancellation behavior.
- Rendered output: the store events feed the [Rendering](applications--fleet-tui--rendering) layer.

## Entry points for modification

- Add a canonical event kind: extend `CanonicalEvent` and the reducer `switch` in `tools/fleet-tui/src/tui/turn-reducer.ts`, plus both adapters and the backend mirror.
- Change stream ordering rules: edit `StreamLifecycle` only; the fixture test `tools/fleet-tui/src/tests/stream-fixture.test.ts` must keep passing.
- Behavioral evidence: `tools/fleet-tui/src/tui/tests/projection.test.ts` (817 lines) covers both adapters through the shared reducer; `tools/fleet-tui/src/tui/tests/canonical-events.test.ts` locks `serializeCanonicalEvent` against backend JSON.

## Key source files

| File | Purpose |
| --- | --- |
| `tools/fleet-tui/src/fleet-turn-stream.ts` | Async generator + `StreamLifecycle` grammar (216 lines) |
| `tools/fleet-tui/src/sse.ts` | Frame splitting and generated shape validation (156 lines) |
| `tools/fleet-tui/src/tui/canonical.ts` | 20-kind canonical union + JSON serializer (247 lines) |
| `tools/fleet-tui/src/tui/live-adapter.ts` | Live chunk → canonical compat layer (217 lines) |
| `tools/fleet-tui/src/tui/durable-adapter.ts` | Durable parts → canonical compat layer (229 lines) |
| `tools/fleet-tui/src/tui/turn-reducer.ts` | Shared canonical → store reducer (304 lines) |
| `tools/fleet-tui/src/tui/live-projection.ts` | `LiveTurnProjector` facade over adapter + reducer |
| `tools/fleet-tui/src/tui/durable-projection.ts` | `projectDurableTurns` facade over adapter + reducer |
| `tools/fleet-tui/src/tui/projection-helpers.ts` | Message builders (`text`, `thinking`, `tool`, `artifact`, ...) |
| `tools/fleet-tui/src/tui/store.ts` | `ConversationStore`, pure `reduce`, stream settlement (567 lines) |
