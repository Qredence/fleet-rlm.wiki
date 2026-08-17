# SSE stream

`POST /api/sessions/{session_id}/turns` answers with a Server-Sent Events stream in the AI SDK UI message-stream v1 format. The route sets the `x-vercel-ai-ui-message-stream: v1` header and returns `text/event-stream` immediately, before the Turn claim and preparation resolve. Three modules own the projection:

- `src/fleet_rlm/api/routes/turns.py` runs the SSE generator: prelude heartbeats, open/claim failure mapping, and stream iteration.
- `src/fleet_rlm/api/sse.py` holds `AISDKUIProjector`, the stateful adapter from transport-neutral `RuntimeEvent` values to wire chunks.
- `src/fleet_rlm/api/ui_stream.py` defines `FleetUIMessageChunk`, the closed discriminated union of 24 chunk types with `extra="forbid"` models; `fleet_ui_chunk_payload` validates every frame before serialization, so a malformed chunk cannot reach the client.

## Stream lifecycle

```mermaid
graph LR
    A[POST turns + Idempotency-Key] --> B[data-status prelude]
    B --> C{coordinator.open}
    C -->|failure| D[error + finish]
    C -->|cancelled| E[abort]
    C -->|opened| F[start chunk]
    F --> G[event chunks]
    G --> H[finish / abort]
    D --> I[DONE]
    E --> I
    H --> I
```

The stream opens with a transient prelude chunk
`{"type": "data-status", "data": {"phase": "preparation", "status": "running", "message": null}, "transient": true}`,
repeated every `runtime.heartbeat_seconds` until the open completes. Prelude chunks are keep-alives only: they never enter the durable event log or Turn history, they may repeat, and clients must not key state on their count.

Once opened, the first real chunk is `start` with `messageId` set to the Run id and `messageMetadata` carrying `schemaVersion`, `runId`, `sessionId`, `createdAt`, and `delivery` (`live` or `replay`); policy may add a sanitized `traceId` (see [MLflow tracing](features--mlflow-tracing)). The stream ends with exactly one terminal: `finish` (reason `stop` or `error`), or `abort` for cancellation, followed by the `[DONE]` sentinel.

## Chunk kinds

`FLEET_UI_CHUNK_TYPES` in `src/fleet_rlm/api/sse.py` enumerates the closed set. Key groups:

| Kind | Source event | Notes |
| --- | --- | --- |
| `start`, `finish` | `RunStarted`, `RunCompleted` | `finish` carries `checkpointVersion`, `durationMs`, and `idempotentReplay` in metadata |
| `start-step`, `finish-step` | `StepStarted`, `StepFinished` | RLM iteration boundaries |
| `reasoning-start` / `-delta` / `-end` | `RLMReasoning` | Live deltas plus canonical trajectory corrections, which re-emit on a `:canonical`-suffixed stream id instead of reopening a closed part |
| `text-start` / `-delta` / `-end` | `TextDelta`, `TextCompleted` | One text stream per Run; reopened and closed if completion arrives during the finish projection |
| `data-rlm-code`, `data-rlm-output` | `RLMCode`, `RLMOutput` | Interpreter code and output with step and stream ids |
| `tool-input-available`, `tool-output-available`, `tool-output-error` | `ToolStarted`, `ToolCompleted`, `ToolFailed` | Marked `providerExecuted` and `dynamic` |
| `data-status` | `Status` | Transient progress phases |
| `data-skill`, `data-attachment`, `data-artifact` | Skill lifecycle, `AttachmentRead`, `ArtifactCreated` | Bounded allowlisted metadata only |
| `data-usage`, `data-structured-result`, `data-warning` | `Usage`, `StructuredResult`, `WarningEvent` | Usage keyed per Run |
| `error`, `abort` | `RunFailed` / `RunTimedOut`, `RunCancelled` | Terminal closings |

## Closed failure messaging

Failures before the stream's first real chunk (claim conflicts, preparation failures) no longer map to HTTP statuses. `src/fleet_rlm/api/routes/turns.py` `_open_failure_message` maps each open failure to one closed public string: `Session not found`, `A Turn is already running`, `Idempotency key input mismatch`, `Invalid Skill selection`, `Turn preparation timed out`, `Turn is unavailable`, or `Invalid request`. Each projects the same pair the in-stream `RunFailed` terminal uses: `{"type": "error", "errorText": …}` then `{"type": "finish", "finishReason": "error"}`, followed by `[DONE]`. A preparation cancellation projects a single `abort` chunk. HTTP 200 therefore never implies success; consumers determine outcomes from stream content, and the Run id appears only in the `start` chunk metadata.

## Idempotency and replay

The `Idempotency-Key` header (1–128 chars) fingerprints the request together with normalized input. Replaying a key with identical input re-streams the recorded Run; `RunCompleted` then reports `delivery: "replay"` in the `start` metadata and `idempotentReplay: true` in the `finish` metadata. The same key with different input fails with the closed `Idempotency key input mismatch` error pair. A cancelled Run's stream ends with one `abort` chunk and nothing after it; the committed history later shows a bounded tombstone (see [Idempotency and cancellation](features--idempotency-cancellation)).

## Wire compatibility

`src/fleet_rlm/api/canonical_wire.py` is the only place wire-format compatibility (snake_case and camelCase aliases, wrapper shapes, synthesized stream ids) is resolved, adapting validated live chunks into the canonical vocabulary in `src/fleet_rlm/events/canonical.py`. The TUI consumes the same contract through generated validators in `tools/fleet-tui/src/generated/fleet-ui-chunk-validation.ts` (`make api-sync`); see [SSE pipeline](applications--fleet-tui--sse-pipeline) and [Canonical events](features--canonical-events).
