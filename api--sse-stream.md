# SSE stream
Active contributors: Zachary BENSALEM


Turn execution is the one streaming surface. `POST /api/sessions/{session_id}/turns` opens an AI SDK UI v1 `text/event-stream` immediately and projects transport-neutral Runtime Events as typed chunks. This page describes the framing, the chunk union, the lifecycle invariants, and the terminal ordering.

## Purpose

The stream gives the operator live visibility into a running Turn. Runtime Events are emitted by the RLM runner and host tools and defined in `src/fleet_rlm/rlm/events.py`; only `src/fleet_rlm/api/sse.py` projects them onto the wire. `src/fleet_rlm/api/ui_stream.py` owns the typed discriminated chunk union shared by SSE, the OpenAPI document, and the generated TUI validators. See [Runtime Events](primitives--runtime-events).

## Framing and validation

The route is `create_turn` in `src/fleet_rlm/api/routes/turns.py`. It sets the `x-vercel-ai-ui-message-stream: v1` header and streams `ServerSentEvent` frames with JSON chunk data. Every projected frame passes through `fleet_ui_chunk_payload` in `src/fleet_rlm/api/ui_stream.py`, which validates the chunk against `FleetUIMessageChunkAdapter` and returns canonical JSON with aliases applied and `None` fields omitted. Malformed frames are rejected before serialization.

The generated TUI validator tables in `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` mirror this contract, and `src/fleet_rlm/api/openapi.py` inlines the same chunk schema into the OpenAPI document under the name `FleetUIMessageChunk`.

## Chunk union

`src/fleet_rlm/api/ui_stream.py` defines the closed discriminated union keyed on `type`:

| `type` | Meaning |
| --- | --- |
| `start` | One per stream; carries `messageId` and `messageMetadata` with `runId`, `sessionId`, `createdAt`, `schemaVersion`, `delivery`, and optional `traceId` |
| `start-step` / `finish-step` | Step boundary markers |
| `reasoning-start` / `reasoning-delta` / `reasoning-end` | Live reasoning with an `id` and deltas |
| `text-start` / `text-delta` / `text-end` | Final answer text |
| `data-status` | Transient status, including the preparation prelude |
| `data-skill` | Skill activated/loaded |
| `data-rlm-code` / `data-rlm-output` | Generated code and interpreter output |
| `tool-input-available` / `tool-output-available` / `tool-output-error` | Host tool activity |
| `data-attachment` | Attachment read |
| `data-warning` | Warning event |
| `data-artifact` | Artifact created |
| `data-usage` | Usage record |
| `data-structured-result` | Structured result |
| `finish` | Terminal success/error with `finishReason` and `messageMetadata` |
| `abort` | Terminal cancellation, no other terminal follows |
| `error` | Closed error text, paired with a `finish` `finishReason: error` |

These chunks are separate from the durable `AssistantPart` vocabulary: durable parts describe one committed assistant Result, while these chunks describe ordered live SSE frames. See [Sessions and Turns](primitives--sessions-and-turns).

## Lifecycle invariants

The `AISDKUIProjector` in `src/fleet_rlm/api/sse.py` is stateful and enforces stream shape. One stream has exactly one `start`, at most one terminal, and `[DONE]` last (enforced in `tools/fleet-tui/src/fleet-turn-stream.ts`). Reasoning uses `is_delta`/`is_final` and optional `stream_id` for streaming deltas; the completed native trajectory reconciles gaps or corrections with a distinct canonical stream id suffixed `:canonical` so strict clients do not see a reopened part.

```mermaid
sequenceDiagram
    participant C as pi-tui client
    participant R as create_turn route
    participant S as AISDKUIProjector
    participant E as RuntimeEvents

    R->>R: yield transient data-status (preparation), repeat on heartbeat
    R->>E: wait for coordinator.open()
    alt open succeeded
        E-->>S: RunStarted, Status, reasoning, tools, output
        S-->>R: validated start/data/... chunks
        R-->>C: SSE frames
        E-->>S: RunCompleted
        S-->>R: text-end + finish (stop)
        R-->>C: finish then [DONE]
    else open failed
        S-->>R: error + finish (error)
        R-->>C: error, finish, then [DONE]
    else cancelled
        S-->>R: abort (reason)
        R-->>C: abort only, then [DONE]
    end
```

## Heartbeat and timing

Heartbeat coordination uses `runtime.heartbeat_seconds` (default 10) and `runtime.stale_after_seconds` (default 60). During claim and preparation, the route emits a transient `data-status` prelude (`phase=preparation`, `status=running`) immediately and then again on each heartbeat until `coordinator.open()` resolves. Prelude chunks are client-facing keep-alive only: they never enter durable Turn history or the event log, they may repeat, and consumers must not key state on their count. See [Turn pipeline](systems--turn-pipeline).

## Terminal ordering

Three closings apply. Success streams Runtime Events and ends with `finish` then `[DONE]`. Claim or preparation failures project the closed `error` + `finish` chunks that the old prepare-before-headers boundary used to map to HTTP statuses (`Session not found`, `A Turn is already running`, `Idempotency key input mismatch`, `Invalid Skill selection`, `Turn preparation timed out`, `Turn is unavailable`, `Invalid request`), followed by `[DONE]`. Because of this, transport/status 200 does not imply a successful Turn; the Run id lives in the `start` chunk metadata, not in response headers. Run cancellation closes the live stream with one terminal `abort` chunk and nothing after it (no `finish`, `data-usage`, or checkpoint metadata), and the cancelled attempt persists a bounded tombstone in committed history. See [Idempotency and cancellation](features--idempotency-cancellation).

## traceId metadata

When the selected TOML profile enables MLflow tracing, an optional `traceId` may appear as `messageMetadata` on the existing `start` and `finish` chunks. It is never a new RuntimeEvent kind or a credential-bearing payload. See [Observability](systems--observability).

## Integration points

- The TUI validates every received frame and owns strict stream lifecycle: `tools/fleet-tui/src/fleet-turn-stream.ts`, `tools/fleet-tui/src/sse.ts`, and `tools/fleet-tui/src/tui/live-projection.ts`.
- The durable assistant reload projection reuses the same typed chunks through `src/fleet_rlm/api/ui_message.py`.
- OpenAPI derives the stream schema from `src/fleet_rlm/api/ui_stream.py` via `src/fleet_rlm/api/openapi.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/turns.py` | SSE generator, prelude, heartbeat, terminal frames |
| `src/fleet_rlm/api/sse.py` | `AISDKUIProjector` RuntimeEvent to chunk projection |
| `src/fleet_rlm/api/ui_stream.py` | Typed discriminated chunk union and frame validation |
| `src/fleet_rlm/api/ui_message.py` | Durable assistant Result reload projection |
| `src/fleet_rlm/api/openapi.py` | OpenAPI derivation of the chunk schema |
| `src/fleet_rlm/rlm/events.py` | Transport-neutral Runtime Events |
| `tools/fleet-tui/src/fleet-turn-stream.ts` | TUI strict stream lifecycle |
