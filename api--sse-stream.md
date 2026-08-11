# SSE stream
Active contributors: Zachary BENSALEM

`POST /api/sessions/{session_id}/turns` returns an AI SDK UI v1
`text/event-stream`. Each `data:` line is one validated JSON chunk; the final
wire sentinel is `[DONE]`. The response advertises
`x-vercel-ai-ui-message-stream: v1`, disables buffering, and starts with a
client keep-alive before claim and preparation finish.

## Lifecycle and ordering

```mermaid
sequenceDiagram
    participant Client
    participant Route as turns.py
    participant Coordinator
    participant Runner
    Client->>Route: POST + Idempotency-Key
    Route-->>Client: data-status(preparation, transient)
    Route->>Coordinator: open(command)
    loop until open resolves
        Route-->>Client: repeated preparation status
    end
    Coordinator->>Runner: prepared Run
    Runner-->>Route: Runtime Events
    Route-->>Client: typed UI chunks
    alt completed
        Route-->>Client: finish(stop)
    else failed
        Route-->>Client: error, finish(error)
    else cancelled
        Route-->>Client: abort
    end
    Route-->>Client: [DONE]
```

The prelude is:

```json
{
  "type": "data-status",
  "data": {"phase": "preparation", "status": "running", "message": null},
  "transient": true
}
```

It repeats at `runtime.heartbeat_seconds`, is not a Runtime Event, never enters
durable history, and must not be counted as Turn progress. After `open()` the
projector emits exactly one terminal Runtime Event and the route emits
`[DONE]`. A normal terminal sequence ends in `finish`; a failure sequence ends
in `error` then `finish(error)`; a cancellation sequence has one `abort` and
nothing after it.

## Typed chunk vocabulary

| Chunk type | Payload | Meaning |
| --- | --- | --- |
| `start` | `messageId`, `messageMetadata` | Run/session identity, delivery, schema, optional trace ID |
| `start-step`, `finish-step` | none | One RLM iteration boundary |
| `reasoning-start`, `reasoning-delta`, `reasoning-end` | `id`, optional `delta` | Bounded public reasoning part |
| `text-start`, `text-delta`, `text-end` | `id`, optional `delta` | Final answer text |
| `tool-input-available` | `toolCallId`, `toolName`, `input` | Host-mediated Tool call |
| `tool-output-available` | `toolCallId`, `output` | Successful Tool result |
| `tool-output-error` | `toolCallId`, `errorText` | Tool failure |
| `data-status` | phase/status/detail/message | Progress and warnings about lifecycle phases |
| `data-skill` | Skill ID/name/version/phase | Skill activation or progressive load |
| `data-rlm-code` | code, step, stream metadata | Interpreter-generated code observation |
| `data-rlm-output` | output, step, stream metadata | Interpreter output observation |
| `data-attachment` | attachment metadata | Attachment read evidence |
| `data-warning` | message and optional code | Bounded non-terminal warning |
| `data-artifact` | Artifact metadata/checksum | Committed Artifact publication |
| `data-usage` | bounded usage object | Observed iterations, token usage, duration |
| `data-structured-result` | schema ID/version/value | Declared non-text output |
| `finish` | `finishReason` `stop` or `error` | Normal or failed terminal |
| `abort` | reason | Cancelled terminal |
| `error` | `errorText` | Failed terminal detail before `finish(error)` |

All chunks belong to the closed discriminated union
`FleetUIMessageChunk`. Unknown top-level fields and undeclared nested fields are
rejected by validation. The live transport union is deliberately separate from
durable `AssistantPart` and reload `UIMessagePart` models.

## Stable stream identity

RLM code and output observations use one stable stream ID per `(kind, step)`.
Incremental output chunks therefore reuse the same `id` and carry `is_delta`
and `is_final` metadata. Text uses `text-{run_id}`. Reasoning that was already
closed by a live callback cannot be reopened by a later canonical trajectory
correction: the correction gets an `:canonical` suffix. This lets strict UI
clients render live evidence and later corrections without illegal part
reopening.

Tool chunks expose only the bounded Tool event view. A Tool without an
allowlisted view does not leak arguments or results. Provider chain-of-thought,
credentials, private paths, raw exceptions, Skill bodies, and arbitrary
callback payloads are not stream data.

## Failure rules

| Point of failure | HTTP behavior | Stream behavior |
| --- | --- | --- |
| Malformed JSON/body, missing or invalid `Idempotency-Key` | `422` before SSE | No stream |
| Structural Skill selection invalid | `422` with `invalid_skill_selection` | No stream |
| Composition not ready | `503` `turn_unavailable` | No Turn stream |
| Session missing, active claim, key mismatch, catalog rejection, preparation timeout | `200` stream | `error` + `finish(error)` + `[DONE]` |
| Provider/preparation internals | `200` stream after open | Closed public failure message only |
| Cancellation | `200` stream | `abort` + `[DONE]`; no `finish`, usage, or checkpoint metadata |
| Successful commit | `200` stream | evidence, text, usage/result/artifacts, `finish(stop)`, `[DONE]` |

The Run ID is in `start.messageMetadata.runId`, not a response header. A
successful stream is not durable until Turn Commit; replay is generated from
the committed Turn rather than stored SSE frames.

## Source and tests

| Responsibility | Full repository-root path |
| --- | --- |
| Turn route and preparation prelude | `src/fleet_rlm/api/routes/turns.py` |
| Runtime Event to chunk projection | `src/fleet_rlm/api/sse.py` |
| Typed chunk models and validator | `src/fleet_rlm/api/ui_stream.py` |
| Durable reload projection | `src/fleet_rlm/api/ui_message.py` |
| Runtime Event envelope | `src/fleet_rlm/rlm/events.py` |
| Chunk projection contract | `tests/contracts/backend/test_ai_sdk_ui_stream.py` |
| Turn lifecycle contract | `tests/contracts/backend/test_ai_sdk_ui_turn_contract.py` |
| FastAPI framing and prelude tests | `tests/contracts/backend/test_fastapi_sse_response.py` |
