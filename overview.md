# Fleet-RLM overview

Fleet-RLM is a workspace for running recursive language models over files, research, and code. A user uploads files or selects project files, sends a prompt in a thread, and watches an agent write and execute Python in an isolated Daytona sandbox, delegate bounded subtasks, and stream its activity back to the browser. The result is a saved session with a replayable reasoning trace, downloadable artifacts, and durable memories and Skills that carry forward to future turns.

## Who uses it

- **Operators of a single local install.** Run `make dev-backend` and `make dev-frontend`, or the `fleet-rlm` CLI (`init`, `sandbox`, `migrate`, `serve`). See [Getting started](overview--getting-started).
- **Developers extending the runtime.** The backend in `backend/src/fleet_rlm/` owns turn execution, recursion, sandboxes, persistence, Skills, memory, and offline optimization. The React frontend in `frontend/src/` is the browser workspace.
- **Teams sharing a project.** Projects (`backend/src/fleet_rlm/db/projects.py`, `backend/src/fleet_rlm/http/projects.py`) group sessions around versioned files, reviewed knowledge, and a Skill policy.

## What it does

- **Runs turns in recursion.** A turn creates a `dspy.RLM` program (`backend/src/fleet_rlm/rlm.py`) whose root run executes Python in Daytona, calls a sub-LM, or delegates to fresh child runs under shared budgets (`backend/src/fleet_rlm/agent.py`).
- **Streams activity.** A chat request returns AI SDK frames followed by raw `[DONE]` (`backend/src/fleet_rlm/http/chat.py`, `backend/src/fleet_rlm/ui_stream.py`), so the browser renders Python cells, subagents, reasoning, and artifacts live.
- **Keeps durable state.** Postgres owns sessions, runs, file manifests, memories, provider records, Skills, settings, and optimization jobs (`backend/src/fleet_rlm/db/models.py`). Private S3-compatible object storage keeps uploads and artifacts across sandbox replacement (`backend/src/fleet_rlm/storage.py`).
- **Selects Skills and memories.** A standalone DSPy gate picks eligible `SKILL.md` skills per turn (`backend/src/fleet_rlm/skills.py`), and a post-turn memory gate proposes facts and procedures for approval (`backend/src/fleet_rlm/memory.py`).
- **Optimizes offline.** The optimization control plane (`backend/src/fleet_rlm/opt_runner/`, `backend/src/fleet_rlm/optimize/`) qualifies RLM, Skill Selector, and MemoryGate candidates against held-out splits before promotion.

## How the pieces fit

```mermaid
graph LR
    Browser["React workspace<br/>(frontend/src)"] -->|POST /api/sessions/:id/chat| API["FastAPI app<br/>(http/chat.py)"]
    API -->|admit root run| DB["Postgres<br/>(db/)"]
    API --> Turn["TurnExecution<br/>(http/turn.py)"]
    Turn --> Agent["Workspace agent<br/>(agent.py, rlm.py)"]
    Agent -->|Python cells| Sandbox["Daytona sandbox<br/>(interpreter/)"]
    Agent -->|sub-LM, delegation| LLM["LM registry or<br/>ChatGPT plan"]
    Turn -->|uploads/artifacts| Storage["Object storage<br/>(storage.py)"]
    Turn -->|SSE frames| Browser
    Turn --> Memory["Memory consolidation<br/>(memory.py)"]
    Agent --> Activity["Activity + MLflow<br/>(activity.py, tracing.py)"]
```

## Repository layout

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/` | Python backend package: API, HTTP routers, agent runtime, database, sandboxes, Skills, memory, optimizer |
| `backend/alembic/` | 19 Postgres migrations from the initial schema through project context |
| `backend/skills/` | Bundled read-only `SKILL.md` documents that ship with the package and sandbox image |
| `backend/snapshot/` | Sandbox image Dockerfile, pinned `requirements.lock`, and inputs |
| `backend/tests/` | Pytest suite for locking, engine, HTTP API, optimization, projects, providers, Skills |
| `frontend/src/` | React 19 + Tailwind v4 workspace: chat, projects, memories, optimization, settings |
| `frontend/check-design.mjs` | Lint plugin enforcing the design policy in `pnpm lint` |
| `scripts/` | Operator and diagnostic scripts: Neon roles rehearsal, offline transfer, fleet workflow baseline |
| `docs/` | Architecture, evaluation guide, runbooks, and project PRD context |
| `.circleci/` | Path-filtered CI: backend/ruff/ty/pytest, frontend lint/type/test/build, Neon smoke |

## Where to go next

- [Architecture](overview--architecture) describes the request lifecycle, runtime boundaries, and data ownership.
- [Getting started](overview--getting-started) covers prerequisites, install, migrations, and running both servers.
- [Glossary](overview--glossary) defines Session, Workspace, Turn, Run, Skill, Memory, and other domain terms.
- [Systems](systems) documents internal subsystems; [Features](features) covers user-facing capabilities; [HTTP API](api) lists routes.
