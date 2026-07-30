# SSE stream

`POST /api/sessions/{session_id}/turns` returns one `text/event-stream` carrying the AI SDK UI v1 message protocol, projected from typed Fleet `RuntimeEvent` values by `AISDKUIProjector` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/sse.py`. The stream ends with a literal `[DONE]` sentinel after the terminal chunk.

## Transport contract

- Response headers: `Content-Type: text/event-stream`, `x-vercel-ai-ui-message-stream: v1`, `X-Fleet-Run-ID` (the run UUID), plus proxy-friendly caching headers. Headers are set only after Turn preparation succeeds; preparation failures return JSON errors instead (see [REST endpoints](api--rest-endpoints)).
- Each `data:` frame contains one JSON chunk. Chunk structure is documented in OpenAPI as the `FleetUIMessageChunk` `oneOf` union via `install_openapi_contract` in `api/openapi.py`.
- The Turn is prepared before headers commit, so a client never sees a stream that fails to start.

## RuntimeEvent to chunk mapping

The projector in `api/sse.py` is exhaustive over the event vocabulary in `rlm/events.py`. `FLEET_UI_CHUNK_TYPES` lists every chunk type that can appear.

| RuntimeEvent detail | Emitted chunks | Notes |
| --- | --- | --- |
| `RunStarted` | `start` | `messageId` is the run id; `messageMetadata` carries schema version, run and session ids, timestamp, delivery, and optionally `traceId` |
| `Status` | `data-status` | Marked `transient` |
| `SkillActivated`, `SkillLoaded` | `data-skill` | Adds `phase: activated` or `loaded`; `id` is the skill id |
| `StepStarted` | `start-step` | - |
| `StepFinished` | `finish-step` | - |
| `RLMReasoning` | `reasoning-start`, `reasoning-delta`, `reasoning-end` | One trio per reasoning event; blank text emits nothing; part id is `reasoning-{run}-{step}` |
| `RLMCode` | `data-rlm-code` | Part id `code-{run}-{step}` |
| `RLMOutput` | `data-rlm-output` | Part id `output-{run}-{step}` |
| `ToolStarted` | `tool-input-available` | `dynamic` and `providerExecuted` true |
| `ToolCompleted` | `tool-output-available` | Same tool call id |
| `ToolFailed` | `tool-output-error` | `errorText` is a sanitized message |
| `AttachmentRead` | `data-attachment` | Part id is the attachment id |
| `ArtifactCreated` | `data-artifact` | Part id is the artifact id |
| `Usage` | `data-usage` | Part id `usage-{run}` |
| `StructuredResult` | `data-structured-result` | Part id `result-{run}` |
| `WarningEvent` | `data-warning` | - |
| `TextDelta` | `text-start` (first delta only), `text-delta` | Text id is stable per run: `text-{run}` |
| `TextCompleted` | `text-start` if unseen, then `text-end` | - |
| `RunCompleted` | `text-end` if needed, then `finish` with `finishReason: "stop"` | `messageMetadata` includes checkpoint version, duration, `idempotentReplay`, optionally `traceId` |
| `RunCancelled` | `abort` with `reason` | - |
| `RunFailed`, `RunTimedOut` | `error` with `errorText`, then `finish` with `finishReason: "error"` | Message is a closed public failure message |
| (end of stream) | `[DONE]` | Raw sentinel, not a JSON chunk |

## Ordering and terminal semantics

- The stream always opens with `start` and closes with exactly one terminal outcome: `finish` (stop or error), or `abort`, followed by `[DONE]`.
- Reasoning trios (`reasoning-start` / `-delta` / `-end`) are atomic per event; they cannot interleave with other reasoning parts but can interleave with other chunk kinds.
- Text lifecycle is reconciled at completion: if deltas were seen but no `TextCompleted` arrived, `RunCompleted` synthesizes the closing `text-end` so clients never hold an open text part.
- The projector is stateful per stream (`_text_ids`, `_text_started`, `_text_ended`); create one `AISDKUIProjector` per request, as `api/routes/turns.py` does.
- Event ordering upstream is owned by the Turn coordinator (stream settlement, terminal ordering, cleanup); the projector never reorders, it only translates.

## traceId metadata

When the selected TOML profile enables MLflow tracing and trace exposure, `traceId` appears as optional `messageMetadata` on the `start` and `finish` chunks only. It is never a standalone chunk type. See [Observability](systems--observability) for the exposure policy.

## Client consumption

The maintained pi-tui client parses this stream through `fleet-turn-stream.ts` and `sse.ts`, which own frame validation and strict lifecycle, and projects it into the operator timeline. See [Fleet TUI SSE pipeline](applications--fleet-tui--sse-pipeline).

## Key source files

- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/sse.py`, the projector and chunk vocabulary
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/routes/turns.py`, prepare-before-headers streaming route
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/openapi.py`: `FleetUIMessageChunk` schema union
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/rlm/events.py`, the typed `RuntimeEvent` source of truth

## See also

- [RLM runtime](systems--rlm-runtime)
- [Turn pipeline](systems--turn-pipeline)
- [Fleet TUI SSE pipeline](applications--fleet-tui--sse-pipeline)
