# Architecture

Fleet-RLM separates request handling, durable state, and execution. A React app streams Turns from FastAPI. Postgres records Sessions, Runs, and metadata; Daytona keeps Workspace files and executes agent-authored Python.

```mermaid
graph LR
    UI[React workspace] -->|REST and chat POST| API[FastAPI]
    API -->|records and Root Run lock| PG[(Neon Postgres)]
    API -->|Turn inputs| Agent[DSPy RLM]
    Agent -->|model calls| LM[Model providers]
    Agent -->|Python execution| Box[Daytona Sandbox]
    Box -->|Workspace files| Vol[(Daytona Volume)]
    Agent -->|domain events| Stream[UI stream mapper]
    Stream -->|AI SDK v1 SSE through FastAPI| UI
    API -->|optional traces| Track[External MLflow]
```

## A Turn from browser to Workspace

1. `frontend/src/hooks/use-session-chat.ts` connects AI SDK `useChat` to the Session chat endpoint. The browser sends UI messages, not Python commands.
2. `backend/src/fleet_rlm/api.py` prepares the Turn, applies Deployment Settings and the Session model override, and obtains the Root Run lock via `backend/src/fleet_rlm/db.py`.
3. `backend/src/fleet_rlm/agent.py` runs `dspy.RLM` with bounded history, selected Skills, approved Memory, and Workspace metadata. `backend/src/fleet_rlm/interpreter.py` owns the Daytona adapter and file operations.
4. `backend/src/fleet_rlm/ui_stream.py` maps execution events into AI SDK parts. The API persists the result so a later request can load the transcript without re-running the Turn.

## Where state lives

The API process owns shared clients, model handles, and a worker-wide concurrency semaphore, not a runtime map keyed by Session. The Root Run lock is a partial unique index, so concurrency protection works across workers. The Daytona Sandbox binding is persisted, while each Run gets a fresh Python Execution Context. See [Persistence](systems--persistence) and [Sandboxes](systems--sandboxes).

The tracked implementation and tooling contain 11,682 Python lines and 10,714 TypeScript lines, including TSX, plus 320 lines of CSS, HTML, and shell. These are physical line counts including tests and scripts, not statements or runtime complexity. See [By the numbers](by-the-numbers) for the snapshot and exclusions.
