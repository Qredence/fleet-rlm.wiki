# SSE pipeline
Active contributors: Zachary BENSALEM


How a Turn's live stream reaches the store, and how durable reload re-projects committed Turns. This is the client half of the AI SDK UI v1 contract; the backend half lives in `src/fleet_rlm/api/sse.py` and `src/fleet_rlm/api/ui_stream.py`.

## Purpose

Every live Turn arrives as one SSE response with a strict ordering contract: the stream opens with transient preparation heartbeats, then a `start` chunk, mid-stream parts, exactly one terminal chunk (`finish` or `abort`), and a final `[DONE]` sentinel. The client validates both the shape of every frame and the ordering of the whole stream, then projects each accepted chunk into store events. Durable reload takes committed Turns from the history API and projects them through the same message builders, so live and reloaded Turns share one store and one renderer.

## Directory layout

```text
tools/fleet-tui/src/
├── fleet-turn-stream.ts                    # strict stream lifecycle + ordering grammar
├── sse.ts                                  # SSE frame split + chunk validation
├── generated/fleet-ui-chunk-validation.ts  # generated validator tables
├── tui/
│   ├── live-projection.ts                  # live SSE chunk -> StoreEvent[]
│   ├── durable-projection.ts               # durable reload -> StoreEvent[]
│   ├── projection-helpers.ts               # shared pure message builders
│   ├── store.ts                            # atomic hydration, pure reduce
│   └── runner.ts                           # Run start and cancellation
└── tests/
    ├── stream-fixture.test.ts              # golden stream cross-validation
    ├── fleet-turn-stream.test.ts
    ├── sse.test.ts
    └── tui/tests/{projection,store,runner}.test.ts
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| Stream lifecycle | `tools/fleet-tui/src/fleet-turn-stream.ts` | `streamFleetTurn` generator plus the `StreamLifecycle` ordering grammar. |
| Frame validation | `tools/fleet-tui/src/sse.ts` | `parseSSE` splits frames; `parseUIChunk` validates each chunk. |
| Validator tables | `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` | Generated chunk-type, field, and id-alternative tables. |
| Live projection | `tools/fleet-tui/src/tui/live-projection.ts` | `LiveTurnProjector.push` maps one chunk to store events. |
| Durable projection | `tools/fleet-tui/src/tui/durable-projection.ts` | `projectDurableTurns` maps committed parts to store events. |
| Message builders | `tools/fleet-tui/src/tui/projection-helpers.ts` | Pure `text`/`thinking`/`tool`/`code`/`output`/`result`/`skill`/`usage` constructors. |
| Store | `tools/fleet-tui/src/tui/store.ts` | `ConversationStore` dispatch/reduce and atomic hydration. |
| Run control | `tools/fleet-tui/src/tui/runner.ts` | `RunController` starts and cancels the active Run. |

## Stream lifecycle

`tools/fleet-tui/src/fleet-turn-stream.ts` owns the lifecycle. `streamFleetTurn` is an async generator: it opens the POST with `openWithOneNetworkRetry` (one retry for a status-0 network failure), reads `X-Fleet-Run-ID` as a fallback run id, iterates `parseSSE`, validates each chunk with `parseUIChunk`, feeds it to a `StreamLifecycle`, yields everything except `[DONE]`, and calls `assertComplete` when the response body ends.

`StreamLifecycle.accept` enforces the ordering grammar:

- One `start` chunk; a stream may instead end startless with a single `error` or `abort` terminal after preparation heartbeats.
- `start-step`/`finish-step` must pair and balance.
- Reasoning and text streams open with `*-start`, receive `*-delta`, and close with `*-end`; deltas for an inactive id throw.
- Tool calls open on `tool-input-available` and close on `tool-output-available` or `tool-output-error`.
- `error` must precede a `finish` with `finishReason: "error"`; `[DONE]` is last and unique.
- A clean `finish` (reason `stop`) also requires balanced steps and fully closed reasoning, text, and tool streams.

## SSE framing and chunk validation

`tools/fleet-tui/src/sse.ts` splits the byte stream. `parseSSE` buffers chunks, splits frames on `\r?\n\r?\n`, collects the `data:` lines of each frame, and yields the joined payload. `parseUIChunk` accepts the exact sentinel `[DONE]`, otherwise JSON-parses the payload and runs `isFleetUIMessageChunk`; any shape violation throws `"Fleet API returned an invalid AI SDK UI stream chunk"` mid-stream.

`isFleetUIMessageChunk` checks the `type` against the generated `chunkTypes` set, then validates per-type fields: non-empty ids and deltas for stream parts, `toolCallId`/`toolName`/`input` for tool input, `finishReason` limited to `stop` or `error`, and `data` payloads checked against the generated tables.

## Generated chunk validation

`tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` is regenerated from `openapi.yaml` by `scripts/generate_tui_chunk_validation.py` (run `make api-sync`; never hand-edit). It exports:

- `chunkTypes`: the 24 allowed chunk type strings.
- `dataFieldChecks`: per-`data-*` type field predicates (strings, nullable integers, booleans).
- `dataRequiredFields`: fields that must be present per type.
- `dataAlternatives`: accepted snake_case/camelCase id tolerances (for example `skill_id` or `skillId`, `artifact_id` or `artifactId`, `schema_id`/`schema_version` or `schemaId`/`schemaVersion`).

A shape change must land in the typed models (`src/fleet_rlm/api/ui_stream.py`) and the projector (`src/fleet_rlm/api/sse.py`) together, and the generated tables are refreshed afterwards. The golden-stream fixture test `tools/fleet-tui/src/tests/stream-fixture.test.ts` locks the wire format: it replays the backend-generated fixture (`scripts/generate_stream_fixture.py`) through `parseUIChunk` and `StreamLifecycle` and asserts every live chunk type appears.

## Live projection

`tools/fleet-tui/src/tui/live-projection.ts` is `LiveTurnProjector`. `push(chunk)` maps one validated chunk to `StoreEvent[]`:

- `start` becomes `run/start` with delivery and optional `traceId` from `messageMetadata`.
- `start-step`/`finish-step` become `run/step-start`/`run/step-finish`.
- Reasoning deltas append to the open thinking message; a canonical `:canonical`-suffixed stream id rejoins the live stream.
- Text parts stream into assistant `text` messages; a later `data-structured-result` absorbs the narrative.
- Tool input opens a `tool` message; `tool-output-available`/`tool-output-error` close it with status and elapsed time.
- `data-*` parts (status, skill, rlm-code, rlm-output, attachment, warning, artifact, usage) become their message kinds.
- `finish`, `abort`, and `error` become `run/finish`, `run/cancelled`, and an error message.

`liveId` gives repeated `data-*` parts unique ids by occurrence, so replayed or duplicate parts do not collide in the store.

## Durable reload projection

`tools/fleet-tui/src/tui/durable-projection.ts` is `projectDurableTurns(turns)`. Committed Turns from `listTurns` are already canonical `UIMessageResponse` objects, so this projection is direct: it walks each Turn's parts and emits the same message kinds the live projector would have produced (`reasoning`, `text`, `dynamic-tool`, `data-rlm-code`, `data-rlm-output`, `data-skill`, `data-attachment`, `data-warning`, `data-artifact`, `data-usage`, `data-structured-result`), adds a trace warning when `metadata.traceId` exists, and attaches an `executionSummary` to usage messages.

## Store hydration

`tools/fleet-tui/src/tui/store.ts` owns all state. `ConversationStore.dispatch` runs a pure `reduce`; there is no direct mutation. Hydration is atomic: `session/hydrate` folds the projected events over a fresh state so a reload replaces the conversation without intermediate frames. Streaming messages settle (`streaming: false`) on `run/finish`, `run/cancelled`, and `run/interrupted`. `message/upsert` inserts or replaces by id, splices reasoning in front of its first step detail, and counts tool messages into `run.toolCount`.

## How the pipeline fits together

```mermaid
sequenceDiagram
    participant C as cli.ts / editor
    participant R as RunController
    participant S as streamFleetTurn
    participant V as sse.ts validation
    participant P as LiveTurnProjector
    participant ST as ConversationStore
    participant B as FastAPI backend

    C->>R: submit prompt
    R->>B: POST /api/sessions/{id}/turns (Idempotency-Key)
    B-->>S: SSE response (X-Fleet-Run-ID header)
    S->>V: parseSSE frames
    V->>S: [DONE] or chunk payload
    S->>P: StreamLifecycle.accept + yield chunk
    P->>ST: StoreEvent[]
    ST->>ST: reduce -> state -> notify
    ST-->>C: render
    S->>S: assertComplete after body end
```

## Integration points

- Backend projector: `src/fleet_rlm/api/sse.py` (`AISDKUIProjector`) and `src/fleet_rlm/api/ui_stream.py` (typed chunk union).
- Durable reload contract: `src/fleet_rlm/api/ui_message.py` (canonical `UIMessageResponse` projection).
- Golden fixture: `scripts/generate_stream_fixture.py` plus `tools/fleet-tui/src/tests/stream-fixture.test.ts`.
- Stream tests: `tools/fleet-tui/src/tests/fleet-turn-stream.test.ts`, `tools/fleet-tui/src/tests/sse.test.ts`, `tools/fleet-tui/src/tui/tests/projection.test.ts`, `tools/fleet-tui/src/tui/tests/store.test.ts`.

## Entry points for modification

- Change the ordering grammar in `tools/fleet-tui/src/fleet-turn-stream.ts` (`StreamLifecycle.accept` and `assertComplete`).
- Change per-chunk validation in `tools/fleet-tui/src/sse.ts` and, for `data-*` fields, the generated tables in `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` after a backend contract change.
- Change how chunks become messages in `tools/fleet-tui/src/tui/live-projection.ts` or `tools/fleet-tui/src/tui/durable-projection.ts`.
- Change hydration or event handling in `tools/fleet-tui/src/tui/store.ts`.

## Key source files

| File | Role |
| --- | --- |
| `tools/fleet-tui/src/fleet-turn-stream.ts` | Stream lifecycle and ordering grammar. |
| `tools/fleet-tui/src/sse.ts` | Frame split and chunk validation. |
| `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` | Generated validator tables. |
| `tools/fleet-tui/src/tui/live-projection.ts` | Live chunk to store events. |
| `tools/fleet-tui/src/tui/durable-projection.ts` | Durable reload to store events. |
| `tools/fleet-tui/src/tui/store.ts` | Atomic hydration and reduce. |
| `tools/fleet-tui/src/tui/runner.ts` | Run start and cancellation wiring. |
| `src/fleet_rlm/api/sse.py` | Backend SSE projection. |
| `src/fleet_rlm/api/ui_stream.py` | Typed transport chunks. |
| `src/fleet_rlm/api/ui_message.py` | Durable UIMessage projection. |

See the [fleet-tui index](applications--fleet-tui) for the full client, the [API stream](api--sse-stream) for the server contract, and the [backend service](applications--backend-service) page for the transport contract owner.
