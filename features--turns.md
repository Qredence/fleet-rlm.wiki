# Sessions and Turns

**Active contributors:** Zachary BENSALEM

A Session is a durable conversation with its own [Workspace files](features--workspace-files) and optional model override. A Turn starts when you send a prompt. Its Root Run can execute Python and delegate work; child Runs appear in the same transcript rather than opening separate Sessions.

## Create, reopen, or manage a Session

- Choose **New** in the sidebar to create a Session and navigate to `#/sessions/<id>`. The default title is **New session**. Creating a Session does not start a Daytona sandbox.
- At `#/`, Fleet reopens the remembered Session if it still exists, otherwise it opens the most recently updated Session or shows the **New session** action. A direct Session URL takes precedence; the client looks up the ID even if it isn't in the sidebar list.
- Use the sidebar search to filter loaded Sessions by title. Open a Session's **More options** menu to **Rename** it or **Delete** it after confirmation. Deletion returns you to the root route if that Session was open. The API refuses deletion while its Root Run is running; on success it removes the Session and its file records and attempts to delete its bound sandbox. See [Persistence](systems--persistence) and [Sandboxes](systems--sandboxes) for the storage boundaries.

## Choose a Session model

Open **Model** in the composer and search the gateway catalog. A selection saves `model_override` on the Session; selecting **Workspace default** clears it. The override affects the root model on subsequent Turns, not the subagent or decision models. The composer disables model changes during an active Turn and waits for a model save before scheduling another send. A configured override remains selectable even if it is absent from the catalog. For manual entry and how the catalog is populated, see [Deployment Settings](features--deployment-settings).

## Send, stop, and reload

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as FastAPI
    participant P as Postgres
    B->>A: POST chat with latest prompt
    A->>P: Acquire Root Run
    A-->>B: Stream AI SDK v1 parts
    A->>P: Save terminal Run and UI parts
    A-->>B: Finish stream
    Note over B: Reload or reopen Session
    B->>A: GET messages
    A->>P: Read terminal Root Runs
    A-->>B: Saved transcript
```

1. Enter a prompt and click **Send** or press Enter; Shift+Enter adds a newline. Select a Skill with `@` autocomplete or the **Add to chat** menu. The API also recognizes known `@skill` mentions in the prompt. Attachments are [uploaded separately](features--workspace-files), and Send waits for the transcript, any model save, and pending uploads. Retry or dismiss failed upload chips before sending.
2. AI SDK `DefaultChatTransport` posts the latest user message and `pinned_skills` to `/api/sessions/{id}/chat`. The server reads bounded prior Turns, the file manifest, and eligible memories from durable state; the client does not resend the transcript. A Postgres constraint allows only one running Root Run per Session, so a competing send can get HTTP `409`.
3. FastAPI streams [AI SDK v1 SSE](api--sse-streaming). The transcript renders activated Skills, reasoning notes, Python input and output, nested child traces, the final answer, and available Artifacts. After a successful stream the client refreshes the Session and file lists.
4. **Stop** cancels a send still loading the SDK or aborts the active HTTP request; there is no separate Stop endpoint. A send within 10 seconds of a client-side Stop can retry `409` up to four times while the previous Run finalizes. Other `409` responses are shown as errors. Opening Memories, Capabilities, or Optimization keeps the existing Session's stream mounted; switching Sessions unmounts that chat and aborts its pending send.
5. Reloading fetches `/api/sessions/{id}/messages`. It shows stored prompts and any saved assistant parts from terminal Root Runs, including partial parts if a failed or cancelled Run saved them. It does not reconnect to an in-flight stream or restore an unsent draft.

**Key source files:** `frontend/src/hooks/use-sessions.ts`, `frontend/src/components/agent/SessionWorkspace.tsx`, `frontend/src/components/agent/ChatComposer.tsx`, `frontend/src/components/agent/ModelPicker.tsx`, `frontend/src/hooks/use-session-chat.ts`, `frontend/src/lib/chat-stream.ts`, `frontend/src/lib/chat-fetch.ts`, `backend/src/fleet_rlm/api.py`, `backend/src/fleet_rlm/db.py`, and `backend/src/fleet_rlm/ui_stream.py`.

See [Agent runtime](systems--agent-runtime) for execution and delegation, or the [HTTP API](api) for endpoint details.
