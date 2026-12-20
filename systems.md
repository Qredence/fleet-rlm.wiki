# Systems

Active contributors: Zachary Bensalem

Fleet-RLM is a FastAPI backend plus a React workspace. Its internal subsystems divide the work of admitting a turn, running a recursive model inside a sandbox, persisting durable state, selecting Skills and memories, and optimizing programs offline. This page is the index for those subsystems; each linked page describes one in depth.

## Subsystems

| Subsystem | Purpose | Page |
| --- | --- | --- |
| Agent runtime | Admit a turn, run the recursive `dspy.RLM` program, delegate child runs, and stream frames | [Agent runtime](systems--agent-runtime) |
| Sandboxes | Manage Daytona v2 sandbox lifecycle, interpreters, and staged workspace files | [Sandboxes](systems--sandboxes) |
| Persistence | Own Postgres schema, root-run locking, file manifests, memories, and jobs | [Persistence](systems--persistence) |
| Skills | Load bundled, installed, and project `SKILL.md` Skills and select them per turn | [Skills](systems--skills) |
| Memory | Retrieve approved facts and procedures, gate candidates, and consolidate after a turn | [Memory](systems--memory) |
| Optimization | Qualify and promote RLM, Skill Selector, and MemoryGate artifacts offline | [Optimization](systems--optimization) |
| Web client | Render sessions, projects, memories, and optimization in the browser | [Web client](systems--web-client) |

## How the subsystems connect

```mermaid
graph TD
    Web["Web client<br/>(frontend/src)"] -->|"POST /api/sessions/:id/chat"| Chat["http/chat.py<br/>admission + SSE"]
    Chat --> Turn["http/turn.py<br/>TurnExecution"]
    Turn --> Persist["Persistence<br/>(db/)"]
    Turn --> Skills["Skills<br/>(skills.py)"]
    Turn --> Memory["Memory<br/>(memory.py)"]
    Turn --> Agent["Agent runtime<br/>(agent.py, rlm.py, tools.py)"]
    Agent --> Sandbox["Sandboxes<br/>(interpreter/)"]
    Turn --> Storage["Object storage<br/>(storage.py)"]
    Agent --> Models["LM providers /<br/>ChatGPT plan"]
    Turn --> Activity["Activity + MLflow<br/>(activity.py, tracing.py)"]
    Optimization["Optimization<br/>(opt_runner/, optimize/)"] -->|"promoted artifacts"| Turn
    Optimization --> Persist
    Optimization --> Sandbox
```

A turn is the junction point. `backend/src/fleet_rlm/http/chat.py` admits it under a Postgres root lock, `backend/src/fleet_rlm/http/turn.py` prepares workspace, Skills, and memories and then hands execution to the agent runtime, and the agent runtime drives the sandbox and models until it submits an answer. Persistence commits the answer, history, and artifacts before the terminal frames are released. Optimization writes promoted artifacts that later turns load through `opt_runner.resolve_active_artifacts`.

## Related pages

- [Architecture](overview--architecture) for the component map and request lifecycle.
- [HTTP API](api) and [SSE streaming](api--sse-streaming) for the wire protocol.
- [Features](features) for user-facing flows such as [Turns](features--turns) and [Project workspaces](features--project-workspaces).
- [Reference](reference) for [Data models](reference--data-models) and [Configuration](reference--configuration).
