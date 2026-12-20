# Architecture

Fleet-RLM is a FastAPI backend plus a React single-page workspace that streams recursive agent turns. The backend owns all credentials (database, object storage, Daytona, model providers) on the host; the browser and sandboxes never receive them. This page describes the main components, the turn lifecycle, and the data ownership boundaries.

## Component map

```mermaid
graph TD
    subgraph Browser["Browser (frontend/src)"]
        Chat["SessionWorkspace<br/>use-session-chat"]
        Proj["ProjectPage"]
        Mem["MemoriesPage"]
        Opt["OptimizationPage"]
        Set["SettingsDialog"]
    end

    subgraph Host["Backend (backend/src/fleet_rlm)"]
        App["api.py<br/>FastAPI lifespan"]
        Routers["http/: chat, workspace, projects,<br/>settings, providers, optimizations"]
        Turn["http/turn.py<br/>TurnExecution"]
        Agent["agent.py / rlm.py<br/>dspy.RLM"]
        Tools["tools.py<br/>host tools, web, delegation"]
        Skills["skills.py<br/>registry + selectors"]
        Memory["memory.py<br/>gates + consolidation"]
        DB["db/: SQLAlchemy + Alembic"]
        Storage["storage.py<br/>boto3 S3 adapter"]
        Interp["interpreter/<br/>Daytona client"]
        Opt["opt_runner/ + optimize/<br/>supervisor + offline CLI"]
    end

    subgraph External["External services"]
        PG["Neon Postgres 18"]
        S3["Private Object Storage"]
        Daytona["Daytona sandboxes"]
        Models["LLM providers / ChatGPT plan"]
        MLflow["MLflow tracking"]
    end

    Chat -->|AI SDK chat + SSE| Routers
    Proj --> Routers
    Mem --> Routers
    Opt --> Routers
    Set --> Routers
    Routers --> Turn
    Routers --> DB
    Turn --> Agent
    Agent --> Tools
    Turn --> Memory
    Turn --> Skills
    Agent --> Interp
    Routers --> Storage
    DB --> PG
    Storage --> S3
    Interp --> Daytona
    Agent --> Models
    Turn --> MLflow
    Opt --> PG
    Opt --> Daytona
```

## Request lifecycle of a turn

A chat turn is admitted once per session and runs on a dedicated worker while the HTTP response streams AI SDK frames.

1. **Admission.** `backend/src/fleet_rlm/http/chat.py` validates pinned Skills and the latest prompt, waits for a turn semaphore slot (`_acquire_turn_permit`), and calls `db.acquire_root_run` to insert a root `Run` under the session's single-writer lock. A partial unique index (`uq_runs_one_running_root_per_session`) fences concurrent roots. Stale runs can be reaped first.
2. **Preparation.** `backend/src/fleet_rlm/http/turn.py` (`TurnExecution.prepare`) hydrates workspace files from object storage, reconstructs prior history, selects Skills through `backend/src/fleet_rlm/skills.py`, retrieves approved memories, and resolves primary and sub models through `backend/src/fleet_rlm/llm_registry.py` or a local ChatGPT plan.
3. **Execution.** `backend/src/fleet_rlm/agent.py` builds one `dspy.RLM` from `backend/src/fleet_rlm/rlm.py` and runs it on a worker thread with a fresh Daytona code interpreter. The root can execute Python cells, call the sub-LM in batches, and delegate child runs. Each child gets a fresh interpreter and empty history within the same workspace and depth limit.
4. **Streaming.** `backend/src/fleet_rlm/ui_stream.py` records message parts and emits AI SDK chunks. `backend/src/fleet_rlm/activity.py` produces bounded, redacted structured evidence exposed over the trace endpoint.
5. **Finalization.** Artifacts are staged and scanned, then committed with the answer and history in Postgres before the terminal frames are released. On rejection, buffered terminal frames are withheld and the answer is discarded. Memory consolidation runs afterward as a background task.

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as http/chat.py
    participant D as Postgres
    participant T as TurnExecution
    participant A as agent.py
    participant S as Daytona
    participant O as Object storage

    B->>C: POST /api/sessions/:id/chat
    C->>D: acquire_root_run (single-writer lock)
    C-->>B: 200 text/event-stream
    C->>T: start worker task
    T->>O: hydrate inputs
    T->>S: ensure sandbox + reconcile workspace
    T->>A: invoke Workspace RLM
    loop actions
        A->>S: run Python cell
        A->>D: persist child runs
        A-->>T: domain events
        T-->>B: AI SDK frame
    end
    T->>O: publish staged artifacts
    T->>D: commit answer, history, manifest
    T-->>B: finish frame + [DONE]
    T->>D: schedule memory consolidation
```

## Module dependency boundaries

Import Linter enforces the layering in `backend/pyproject.toml`:

- The six HTTP router modules (`chat`, `workspace`, `projects`, `settings`, `providers`, `optimizations`) are mutually independent.
- `fleet_rlm.api` sits below `cli` and above `http`; `optimize` never imports HTTP or the UI stream.
- Only `fleet_rlm.interpreter` imports `daytona`; only `fleet_rlm.storage` imports `boto3`/`botocore`; FastAPI stays in the HTTP layer; only `http.chat` and `http.turn` import `ui_stream`.
- `db`, `interpreter`, `skills`, and `storage` are independent siblings.

`scripts/check_hygiene.py` adds repository checks against the merge base: module ownership, complexity ratchets, and tracked-file rules.

## Data ownership

| Concern | Owner | Where |
| --- | --- | --- |
| Durable state, root locks, job admission | Postgres 18 | `backend/src/fleet_rlm/db/models.py`, `backend/src/fleet_rlm/db/core.py` |
| Session file bytes and published artifacts | Private S3-compatible storage | `backend/src/fleet_rlm/storage.py` |
| Ephemeral Python execution | Daytona sandbox with prebuilt snapshot image | `backend/src/fleet_rlm/interpreter/`, `backend/snapshot/Dockerfile` |
| Sandbox inputs/outputs on disk | Workspace staging + manifest reconciliation | `backend/src/fleet_rlm/workspace_files.py` |
| Provider credentials | Encrypted in Postgres (`FLEET_CREDENTIALS_ENCRYPTION_KEY`) or local ChatGPT plan files | `backend/src/fleet_rlm/llm_registry.py`, `backend/src/fleet_rlm/chatgpt_plan.py` |
| Trace capture | MLflow with a custom policy in `backend/src/fleet_rlm/tracing.py` | `backend/src/fleet_rlm/tracing.py` |

## Language and size snapshot

The codebase spans roughly 39,000 lines of non-test Python in `backend/src` and `scripts`, 36,000 lines of TypeScript/TSX in `frontend/src`, and 13,000 lines of SQL/YAML/shell/Markdown configuration and docs. See [By the numbers](by-the-numbers) for the full breakdown.

## Related pages

- [HTTP API](api) for the route surface and SSE protocol.
- [Systems](systems) for per-subsystem architecture: [Agent runtime](systems--agent-runtime), [Sandboxes](systems--sandboxes), [Persistence](systems--persistence), [Skills](systems--skills), [Optimization](systems--optimization).
- [Features](features) for user-facing flows such as [Turns](features--turns) and [Project workspaces](features--project-workspaces).
- [Security](security) for trust boundaries and credential handling.
