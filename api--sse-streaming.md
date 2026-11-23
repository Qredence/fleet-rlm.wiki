# Streaming turns and replay

`POST /api/sessions/{session_id}/chat` returns FastAPI's native `EventSourceResponse` with `Content-Type: text/event-stream` and `x-vercel-ai-ui-message-stream: v1`. Despite the SSE wire format, this is a POST consumed by AI SDK `DefaultChatTransport`, not a browser `EventSource` GET.

## Request and admission

The browser sends only the most recent user message, as `{"messages":[{"role":"user","parts":[{"type":"text","text":"Summarize the workspace files."}]}],"pinned_skills":[]}`. It does not round-trip the transcript. The backend searches backward for the last user message and joins its nonempty text parts with newlines; no usable text returns `422`. It merges explicit pins and known `@skill` mentions, deduplicates them, and rejects unknown explicit pins. The server reads prior history from Postgres and supplies it separately to the [Agent runtime](systems--agent-runtime).

Before sending SSE headers, the API checks access, resolves the Session, and acquires a running Root Run in Postgres. A missing Session returns `404`; an existing active root can return `409`, with a stale-run cleanup attempt before the conflict is returned. The browser's fetch wrapper handles these HTTP errors without parsing the stream.

## Frames

Each normal SSE `data:` record is a JSON object, and its SSE `id:` is `<root-run-id>:<zero-based-sequence>`. The ID orders frames in this response; it is not a resume cursor. The encoder uses the root Run ID as the assistant message ID.

- `start` carries `messageId`. `reasoning-start`, `reasoning-delta`, and `reasoning-end` represent one reasoning part; `text-start`, `text-delta`, and `text-end` carry the final answer. Each group uses a part ID; delta frames carry `delta`. These are emitted from agent events, not a promise of token-by-token progress.
- `data-skills` carries `{skills: [{name, score}]}`. `data-file-tree` carries `{files: [{path, kind, sha256, size_bytes}]}`. These data parts have stable IDs within a message, so the final file manifest replaces the earlier one.
- Python uses `tool-input-start` and `tool-input-delta` for `python_exec`, followed by `tool-output-available` or `tool-output-error`. Subagents use `tool-input-available` for `subagent` with `{task, kind}` and the same output frame types. A live child update is a nested assistant-message snapshot in `tool-output-available` with `preliminary: true`; successful child completion replaces it with a final snapshot (`preliminary: false`).
- A successful stream emits `{"type":"finish","finishReason":"stop"}` after the Run and any newly advertised artifacts have been persisted. Here `stop` means normal completion, not the UI Stop action. An application failure after opening the stream can instead send `{"type":"error","errorText":"Turn failed"}` or a persistence-error frame. An orderly response ends with literal `data: [DONE]`, not a JSON chunk. A lost connection may receive neither a terminal frame nor `[DONE]`.

If deploying behind a reverse proxy, pass through the stream header and disable response buffering so frames reach the browser as they are produced. FastAPI's native response advertises `X-Accel-Buffering: no`; proxy behavior still needs to honor streaming.

## Stop, disconnect, and reopening a Session

**Stop** calls the SDK's `chat.stop()` to abort the POST; if the chat is still preparing locally, Stop can prevent the request from being sent at all. The backend cannot distinguish an intentional client abort from another disconnect. When it detects the disconnect, it cancels work that is not already finalizing and attempts to mark the Run and still-running children as `cancelled`. A disconnect can race with successful finalization, and cancellation does not roll back changes to workspace files. If the worker disappears before cleanup, a later startup or conflicting request can reap stale Runs. Stop is not an independent cancellation API or a guarantee that every provider operation stops immediately.

A send within 10 seconds of a recorded local Stop can retry a `409` after 300, 600, 1000, and 1500 milliseconds while server cleanup releases the root lock. This is a narrow retry for a new POST, not an automatic retry of ordinary conflicts, a resume of the old stream, or an idempotency guarantee.

On reopening or refreshing a Session, the client seeds chat from `GET /api/sessions/{session_id}/messages`. That endpoint reads terminal Root Runs in order, returning each user prompt and an assistant message when UI parts were saved. Failed or cancelled Runs can therefore appear with partial output or only the prompt. Running roots are excluded. There is no `Last-Event-ID` replay endpoint or reattachment to a live Turn. The transcript is a persisted UI snapshot, distinct from the bounded successful-turn history used by the model.

See [Turns](features--turns), [Workspace files](features--workspace-files), [Persistence](systems--persistence), and [Web client](systems--web-client).

**Source:** `backend/src/fleet_rlm/api.py`, `backend/src/fleet_rlm/ui_stream.py`, `backend/src/fleet_rlm/db.py`, `frontend/src/lib/chat-stream.ts`, `frontend/src/lib/chat-fetch.ts`, `frontend/src/hooks/use-session-chat.ts`, and `frontend/src/components/agent/SessionWorkspace.tsx`.
