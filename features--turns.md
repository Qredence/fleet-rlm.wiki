# Sessions and turns

Active contributors: Zachary Bensalem

## Purpose

A Session (called a *thread* in the UI) is one durable conversation. Each prompt starts a Turn: the backend admits a single root Run for that session, streams AI SDK frames while an agent works in a Daytona sandbox, commits the answer, history and artifacts before announcing success, and leaves the message parts in Postgres for replay. This page describes the user-facing behavior of a thread and the state behind it. Execution internals are in [Agent runtime](systems--agent-runtime); the wire format is in [Streaming turns and replay](api--sse-streaming); all routes are in [Endpoint reference](api--endpoints).

## Directory layout

| Path | Contents |
| --- | --- |
| `frontend/src/hooks/use-session-chat.ts` | One streaming chat per session; lazy client load, serialized sends, rollback, Stop bookkeeping |
| `frontend/src/hooks/use-sessions.ts` | Session list, remembered session in `localStorage`, create/update/remove with serialized mutations |
| `frontend/src/lib/chat-stream.ts` | `createStreamingChat` and `ChatObserver` wrapping AI SDK `Chat` + `DefaultChatTransport` |
| `frontend/src/lib/chat-fetch.ts` | `chatFetch` and `STOP_RETRY_WINDOW_MS`: 409 retry right after Stop |
| `frontend/src/lib/messages.ts` | `FleetMessage` union types: tool parts and Fleet data parts |
| `frontend/src/components/agent/SessionWorkspace.tsx` | Thread chrome: transcript paging, composer, model and effort selectors, Files panel, project views |
| `frontend/src/components/agent/ChatComposer.tsx` | Prompt input, `@skill` mentions, pins, Stop button, model selector slot |
| `frontend/src/components/agent/MessageParts.tsx` | Renders reasoning, Python, subagent, web, activity, artifacts, answer, turn details |
| `frontend/src/components/agent/TurnActivity.tsx` | Activity rows, web research rows, turn details, trace link, refine action |
| `frontend/src/components/agent/PythonToolTrace.tsx`, `frontend/src/components/agent/SubagentTrace.tsx` | Per-part collapsibles and stack traces |
| `backend/src/fleet_rlm/http/workspace.py` | Session CRUD, chat-model preview, message paging, deletion |
| `backend/src/fleet_rlm/http/chat.py` | Turn admission, SSE generator, disconnect handling, trace endpoints |
| `backend/src/fleet_rlm/http/turn.py` | `TurnExecution`: prepare, route, invoke, publish, persist, commit, finalize |
| `backend/src/fleet_rlm/http/turn_common.py` | `Turn`, `_TurnPermit`, `_finish_root`, failure messages |
| `backend/src/fleet_rlm/ui_stream.py` | `UiPartAccumulator`, `UiStream`, `ActivityStream` |
| `backend/src/fleet_rlm/activity.py` | Bounded, redacted activity recorder and public transcript filter |
| `backend/src/fleet_rlm/db/sessions.py` | Root-run admission, title derivation, `finish_run`, message paging query |

## Key abstractions

| Abstraction | Location | Role |
| --- | --- | --- |
| `Session` | `backend/src/fleet_rlm/db/models.py` | Thread row: title, `project_id`, model and reasoning overrides, sandbox binding, `history_json` |
| `Run` | `backend/src/fleet_rlm/db/models.py` | One execution node; root runs carry the session lock and store `ui_parts` and `answer` |
| `Turn`, `_TurnPermit` | `backend/src/fleet_rlm/http/turn_common.py` | Admitted turn state and its one worker semaphore permit |
| `TurnExecution` | `backend/src/fleet_rlm/http/turn.py` | Drives the turn, buffers terminal frames, commits transcript and artifacts |
| `UiStream`, `UiPartAccumulator`, `ActivityStream` | `backend/src/fleet_rlm/ui_stream.py` | Maps domain events to AI SDK frames, keeps replayable parts, delivers activity |
| `RunActivity` | `backend/src/fleet_rlm/activity.py` | Bounded, redacted activity rows and evidence per turn |
| `useSessionChat` | `frontend/src/hooks/use-session-chat.ts` | Owns `Chat`, snapshot, preparing/stop flags, send and stop |
| `createStreamingChat`, `chatFetch` | `frontend/src/lib/chat-stream.ts`, `frontend/src/lib/chat-fetch.ts` | Transport payload and the post-Stop 409 retry |
| `MessageParts` | `frontend/src/components/agent/MessageParts.tsx` | Orders and labels live and replayed parts |

## How it works

### Creating a thread and choosing a model

`POST /api/sessions` creates a session, optionally with a `project_id` and title (default `New session`). `frontend/src/App.tsx` calls `useSessions.create`, which also sends an optional project id, then navigates to `/sessions/{id}`. The title is set in three places: the first root admitted to a session whose title is still `New session` derives it from the prompt (whitespace collapsed, truncated to 80 characters with an ellipsis, `backend/src/fleet_rlm/db/sessions.py`); migration `backend/alembic/versions/0010_session_titles.py` performs the same backfill once for older rows; and `PATCH /api/sessions/{id}` accepts a 1–200 character title from the rename dialog.

Model choice lives on the Session. `GET /api/sessions/{id}/chat-model` resolves the effective chat model, its declared reasoning efforts, and the applied override without exposing secrets (`backend/src/fleet_rlm/http/models.py`). The composer renders a thinking-effort selector only when `efforts` is non-empty. Changing the effort sends `PATCH /api/sessions/{id}` with `reasoning_override: { model, effort }`; the server rejects it with 409 if the active model changed concurrently and with 422 if the effort is unsupported. Setting a different `model_override` clears the stored `reasoning_override`. A `chatgpt/...` override is accepted only on a local install with a registered plan profile. Model and effort controls are disabled while a turn is active or a model change is saving.

### Sending a turn

The client builds the request body from the last user message parts plus `pinned_skills` and `selected_project_file_ids` (`frontend/src/lib/chat-stream.ts`). The server validates the latest user text and explicit pins (`@name`, picker choices and API pins), acquires a turn permit (`_acquire_turn_permit`) with a 15-second timeout, checks selected project versions, and admits the root run under the session's single-writer lock. The partial unique index `uq_runs_one_running_root_per_session` fences concurrent roots; a stale root is reaped and admission retried once; a busy worker returns 503 with `Retry-After: 1`.

`backend/src/fleet_rlm/http/turn.py` then runs four phases:

1. **prepare** — resolves pinned or current workspace settings, reads prior turns and `history_json`, stages large inline prompts as workspace files, reuses or allocates the Daytona sandbox, and hydrates the file manifest.
2. **stage_and_route** — stages verified project versions when the turn belongs to a project, routes Skills through standalone DSPy predictors, retrieves approved memories and procedures.
3. **invoke** — resolves the primary model (session override or ChatGPT plan), submodel and reasoning effort, then runs `agent.run_workspace_task`.
4. **publish and persist** — scans and stages artifacts, closes activity, then commits the answer, `history_json`, file manifest and child snapshots in Postgres. Once artifacts are staged, `failure_parts` is set and later frames (the updated file manifest, turn details, the answer) collect in `terminal_frames` instead of the live queue until publication is resolved. On a rejected commit the answer is withheld and a failed transcript is persisted instead.

```mermaid
sequenceDiagram
    participant B as Browser (useSessionChat)
    participant C as Chat POST handler
    participant D as Postgres
    participant T as TurnExecution
    participant A as Agent + Daytona
    participant O as Object storage

    B->>C: POST /api/sessions/:id/chat
    C->>C: validate pins/text, acquire turn permit
    C->>D: acquire_root_run (single-writer lock)
    C-->>B: 200 text/event-stream
    C->>T: create worker task
    T->>T: prepare sandbox, hydrate files
    T->>T: route skills, retrieve memories
    T->>A: invoke Workspace RLM
    loop events
        A-->>T: domain events
        T-->>B: AI SDK frames (tool, reasoning, data-*)
    end
    T->>O: publish staged artifacts
    T->>D: finish_run: answer, history, files
    T-->>B: finish frame, turn details, [DONE]
    Note over T,D: memory consolidation is registered as a background task after commit
```

### What streams back

Reasoning deltas become a collapsible reasoning block. Python cells become `tool-python_exec` parts with a streamed code preview and preliminary stdout; a terminal result may be marked as the submission. Delegated work becomes `tool-subagent` parts whose output is a nested message, so subagent tracks appear inline. Named data parts arrive alongside: `data-skills` for Skill scores and pins, `data-file-tree` for the manifest, `data-web-call` for web budgets, `data-run-activity` for structured activity rows, `data-turn-details` for counters and the trace URL, and `data-python-submission`. `MessageParts` collapses these into an Activity section, an artifact list filtered to submitted paths while live, and the answer. Activity evidence is redacted and capped at 16 KiB per row and 128 KiB per turn. Counted kinds (`predict`, `model`, `output_parse`, `skill_tool`, the project tool kinds, and any row flagged `reused`) stop at 100 diagnostics and report the rest as one omitted row. Turn details expose runtime, root actions, child RLMs, sub-LM queries, elapsed time and completion (`submit`, `iteration_limit`, `unknown`, or a failure state), plus a verified MLflow link that resolves through `/api/traces/{trace_id}/link`. When the runtime is `dspy.RLM` and completion is `submit`, `iteration_limit` or `unknown`, the details offer "Refine this turn", which posts to `/api/sessions/{id}/runs/{run_id}/refine` and drafts one procedure memory for review.

### Stop, retry and disconnect

Stop is client-driven: `chat.stop()` aborts the streaming request, and `useSessionChat` records the stop time in a per-session map. The server notices the disconnect either during admission (returns 499 without admitting a root) or in the SSE generator. When the generator exits, the dependency's `finally` calls `_close_turn`: it cancels the worker if it has not started finalizing, awaits it, and finishes the root as `cancelled` if nothing else persisted it. A worker cancelled mid-turn persists an interrupted transcript with the root `ui_parts` snapshot, any pending child snapshots, and a `data-turn-details` part with completion `cancelled`; web calls still marked running are converted to `interrupted`. Artifacts that were not committed are not announced.

```mermaid
stateDiagram-v2
    [*] --> ready
    ready --> preparing: send while chat client lazy-loads
    preparing --> ready: Stop before client loaded (draft kept)
    preparing --> submitted: POST accepted
    submitted --> streaming: first frame arrives
    streaming --> ready: finish frame and [DONE]
    streaming --> stopping: Stop clicked or request aborted
    stopping --> ready: server cancels turn, transcript persists as cancelled
    stopping --> waitingForLock: next send gets 409
    waitingForLock --> streaming: chatFetch retry succeeds within 10 s
    waitingForLock --> ready: retries exhausted or error
    submitted --> ready: 503 busy or 4xx error
    streaming --> ready: worker failure with error frame
```

The hook exposes `preparing` and `waitingForStop` flags plus the AI SDK `status` (`ready`, `submitted`, `streaming`, `error`). The composer status line picks its wording from those: "Loading chat client…", "Stopping previous run…", "Starting run…", "Request accepted. Waiting for first activity…" or "Run in progress…".

The `409` retry matters because the stopped root may still hold the session lock for a moment. `chatFetch` retries only a `POST` while a stop was recorded within `STOP_RETRY_WINDOW_MS` (10 seconds), waiting 300, 600, 1000 and 1500 ms, and the UI shows "Stopping previous run…" meanwhile. A send is ignored while another is pending, a model is still resolving, or an upload is in progress; an unaccepted send restores the previous message list and keeps the draft. After a billing failure the error message offers "Retry last request with selected model", which resends the last accepted prompt and pin set. A stop older than the retry window, an exhausted retry, an existing running root not reaped, or an active upload all surface as errors from `responseError`.

Closing or switching threads unmounts `SessionWorkspace`, and `useSessionChat`'s unmount cleanup stops the pending chat with the same recent-stop record, so the next send in that thread can still retry through the window.

### Message paging and replay

`GET /api/sessions/{id}/messages` returns root runs whose status is not `running`, oldest first, as paired user and assistant messages. Assistant parts come from stored `ui_parts`; `public_transcript` drops reasoning parts from replay and filters legacy parts. Paging uses `limit` (1–50 newest root turns) and an exclusive `before=<root run id>`; supplying `before` alone pages 25 turns; an unpaged request returns the full transcript. When older turns exist the response carries `Link: <...?limit=N&before=...>; rel="prev"`.

`SessionWorkspace` loads the newest 25 root turns on open and renders a "Load older messages" button while a `before` cursor remains. `?run=<run id>` deep links from project search and conversation links scroll to and focus the corresponding exchange, loading older pages as needed. Reloading a thread always renders from the server transcript: live reasoning deltas are not replayed, and another tab cannot attach to an in-flight turn. The thread list instead reads `last_run_status` from the latest root run so project lists can show "working", "Last turn failed", "Last turn stopped" or "Last turn completed".

### Deleting a thread

`DELETE /api/sessions/{id}` locks the session, rejects a running turn or active upload with 409, and marks the row `deleting`. It then removes the Daytona sandbox and any pending sandbox name, reclaims discarded objects, deletes the session's stored objects, and finally deletes the row, all with idempotent steps outside a transaction. A provider failure returns 503 and leaves the session marked `deleting`. The UI hides the thread and shows a retry action ("Deletion is pending. Retry to finish clearing this workspace."), and an operator can finish marked sessions with `fleet-rlm resume-session-deletes` (`backend/src/fleet_rlm/cli.py`, `backend/src/fleet_rlm/maintenance.py`). Project files, knowledge and project Skills survive deletion. `useSessions.remove` clears the remembered session key only if it was that thread.

## Integration points

- Project context in a turn: `project_id`, `project_revision`, `project_policy` and `selected_project_files` on `Turn`; see [Project workspaces](features--project-workspaces).
- Uploads and artifacts: [Workspace files](features--workspace-files) and `backend/src/fleet_rlm/workspace_files.py`.
- Model overrides and provider records: [Providers and models](features--providers-and-models).
- Skill pins and routing: [Skills](systems--skills) and [Skill installation](features--skill-installation).
- Memory retrieval and consolidation: [Memory](systems--memory).
- Trace capture and the verified MLflow link: [Tracing](how-to-monitor--tracing).

## Key source files

| File | Responsibility |
| --- | --- |
| `backend/src/fleet_rlm/http/chat.py` | Admission, permit, SSE loop, disconnect exit, trace endpoints |
| `backend/src/fleet_rlm/http/turn.py` | Prepare, route, invoke, publish, persist, commit, finalize |
| `backend/src/fleet_rlm/http/turn_common.py` | `Turn`, `_TurnPermit`, `_finish_root`, failure messages |
| `backend/src/fleet_rlm/http/turn_workspace.py` | Sandbox acquisition, hydration, artifact staging, workspace tools |
| `backend/src/fleet_rlm/http/turn_context.py` | Skill routing, memory retrieval, consolidation |
| `backend/src/fleet_rlm/http/workspace.py` | Session CRUD, chat-model preview, message page, deletion |
| `backend/src/fleet_rlm/ui_stream.py` | Frame mapping, part snapshot, activity delivery |
| `backend/src/fleet_rlm/activity.py` | Bounded redacted activity, public transcript filter |
| `backend/src/fleet_rlm/db/sessions.py` | Root admission and titling, `finish_run`, transcript query |
| `frontend/src/hooks/use-session-chat.ts` | Send/stop lifecycle and rollback |
| `frontend/src/components/agent/SessionWorkspace.tsx` | Transcript, paging, composer wiring, selector controls |
| `frontend/src/components/agent/MessageParts.tsx` | Live and replayed parts, activity grouping |
| `frontend/src/components/agent/TurnActivity.tsx` | Activity rows, turn details, trace link, refine |

## Entry points for modification

| To change | Start at |
| --- | --- |
| Request payload or transport | `frontend/src/lib/chat-stream.ts` and `backend/src/fleet_rlm/http/chat.py` (`ChatPayload`) |
| A new streamed part or frame | `backend/src/fleet_rlm/ui_stream.py`, then types in `frontend/src/lib/messages.ts` and rendering in `frontend/src/components/agent/MessageParts.tsx` |
| Turn phases, commit, or failure text | `backend/src/fleet_rlm/http/turn.py` and `backend/src/fleet_rlm/http/turn_common.py` |
| Admission errors, retry window, or Stop behavior | `backend/src/fleet_rlm/http/chat.py`, `frontend/src/lib/chat-fetch.ts`, `frontend/src/hooks/use-session-chat.ts` |
| Transcript paging or replay filtering | `backend/src/fleet_rlm/db/sessions.py` (`get_session_ui_message_page`), `backend/src/fleet_rlm/activity.py` (`public_transcript`), `frontend/src/components/agent/SessionWorkspace.tsx` |
| Session fields, title, override rules | `backend/src/fleet_rlm/http/workspace.py` (`SessionEdit`, `_session_edit_changes`) and `backend/src/fleet_rlm/db/sessions.py` (`acquire_root_run`) |
| Activity bounds or redaction | `backend/src/fleet_rlm/activity.py` (`TURN_BYTES`, `ROW_BYTES`, `_safe`, `redact_evidence`) |

## Related pages

- [Features](features)
- [Project workspaces](features--project-workspaces), [Workspace files](features--workspace-files), [Providers and models](features--providers-and-models), [Deployment settings](features--deployment-settings)
- [Architecture](overview--architecture), [Agent runtime](systems--agent-runtime), [Web client](systems--web-client)
- [Streaming turns and replay](api--sse-streaming), [Endpoint reference](api--endpoints)
