# Streaming turns and replay

Fleet streams a turn with the Vercel AI SDK v1 UI message stream protocol and stores the same message parts in Postgres, so the browser can replay a session after a reload. Optimization jobs use a separate named-event SSE stream. This page describes both protocols and how disconnect and publication failures are handled.

## Chat stream protocol

`POST /api/sessions/{session_id}/chat` returns `text/event-stream` with the header `x-vercel-ai-ui-message-stream: v1`. `backend/src/fleet_rlm/ui_stream.py` (`UiPartAccumulator`, `UiStream`) maps each domain event to AI SDK chunks and retains a matching JSON-serializable message-part snapshot.

1. **Admission.** The handler validates prompts and pins, acquires a turn permit with a 15-second timeout, and admits the root `Run`. A disconnect during admission returns 499; a busy worker returns 503 with `Retry-After: 1`; an existing root or active upload returns 409.
2. **Stream start.** The root emits `{"type":"start","messageId": ...}`.
3. **Frames.** Frames are JSON lines sent as `ServerSentEvent(data=frame)` with incrementing `id` values prefixed by the run UUID. Wrapped child runs forward their frames through the parent tool call as preliminary output.
4. **Completion.** After the terminal frames, the handler sends `ServerSentEvent(raw_data="[DONE]")` with the raw marker.

| Domain event | Frames emitted | Message part |
| --- | --- | --- |
| Root start | `start` | — |
| Reasoning | `reasoning-start`, `reasoning-delta`, `reasoning-end` | `{type: "reasoning", text, state}` |
| Python cell start | `tool-input-start`, `tool-input-delta` (`toolName: "python_exec"`) | `tool-python_exec` part, `input-streaming` |
| Python stdout progress | `tool-output-available` with `preliminary: true` | updated tool part |
| Python completed | `tool-output-available`; optional `data-python-submission` | output part, submission marker |
| Python failed | `tool-output-error` | errorText on the tool part |
| Subagent started | `tool-input-available` (`toolName: "subagent"`, input `{task, kind}`) | `tool-subagent` part |
| Subagent completed/failed | `tool-output-available` with nested child message / `tool-output-error` | nested message or error |
| Answer | text frames and `finish` (`finishReason: "stop"`) | assistant text part |
| Error | `error` frame | — |

Named data parts are emitted through `data-*` frames: `data-skills` (selected scores and pins), `data-file-tree` (workspace manifest), `data-web-call` (web research outcome and budget), `data-turn-details` (runtime, counters, elapsed_ms, trace_url), `data-python-submission`, and `data-run-activity` (live activity rows). Data parts are deduplicated by part ID in the snapshot; live activity rows are keyed `activity:<row id>`.

```mermaid
sequenceDiagram
    participant UI as Browser
    participant Chat as POST /chat
    participant Stream as ui_stream.py
    participant DB as Postgres
    UI->>Chat: POST messages + pins
    Chat->>DB: admit root run
    Chat-->>UI: SSE start frame
    loop run events
        Stream-->>Chat: frames
        Chat-->>UI: data / tool / text frames
    end
    Chat->>DB: commit answer, history, artifact manifest
    Chat-->>UI: finish frame then raw [DONE]
```

### Disconnect and cancellation

`backend/src/fleet_rlm/http/chat.py` reads the request's disconnect channel in parallel with acquiring the semaphore and stops yielding when the client disconnects. In the generator loop, the worker task is cancelled if it has not finalized and the root is finished as `cancelled` when needed. `TurnExecution` buffers terminal frames and awaits worker completion. A worker that loses ownership withholds buffered frames and leaves the winner's workspace binding intact.

### Finalization and rejected publication

`backend/src/fleet_rlm/http/turn.py` (`TurnExecution`) stages artifacts and reads the terminal answer before persisting. Frames that announce the final answer, artifacts, and turn details are held in `terminal_frames` until the database commit confirms publication. `commit` returns `_TurnCommit(owns_outcome, committed)`. On a rejected publication the interrupted or failed transcript is persisted without the uncommitted answer, and the error frame indicates the outcome could not be confirmed. Memory consolidation is scheduled as a background task after a successful commit.

## Transcript replay and paging

`GET /api/sessions/{session_id}/messages` returns the persisted chronological message array built from the root runs' `ui_parts`. When `limit` is supplied (1–50 root turns), older turns are reachable with the `Link: <...>; rel="prev"` header and `before=<root run id>`. Supplying `before` alone requests up to 25 turns. An unpaged request returns the whole transcript. The frontend prefetches and pages through the same endpoint (`frontend/src/hooks/use-sessions.ts`).

Activity rows are replayed from the stored `data-run-activity` parts. `GET /api/sessions/{session_id}/runs/{run_id}/trace` pages the historical MLflow span evidence with `offset`, returning `{spans, next_offset}` when more remain. It validates the trace's `fleet.run_id`, `fleet.trace.kind == "turn"`, and `mlflow.trace.session` metadata before returning spans, and redacts secrets with the shared evidence policy.

## Optimization job stream

`GET /api/optimizations/jobs/{job_id}/events` returns `text/event-stream` with named events rather than AI SDK frames:

- `event: snapshot` — initial `OptimizationJobDetail`.
- `event: update` — when status, stage, cancel flag, progress JSON, or log tail changes (polled every 0.5 s).
- `event: done` — terminal state and final detail, then the stream closes.
- `: ping` comment every ~15 seconds while unchanged.

The browser also polls job state, so a dropped SSE connection does not lose progress. Cancellation is requested with `POST /api/optimizations/jobs/{job_id}/cancel`; the HTTP handler signals a cancel event and the supervisor monitor sends one SIGTERM (see [Optimization](systems--optimization)).

## Related pages

- [HTTP API](api)
- [Endpoint reference](api--endpoints)
- [Sessions and turns](features--turns)
- [Agent runtime](systems--agent-runtime)
- [Browser client](systems--web-client)
- [Optimization](systems--optimization)
