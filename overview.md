# Fleet RLM overview

Fleet RLM is a Daytona-backed recursive language-model workbench. The Python
backend in `src/fleet_rlm/` runs one native `dspy.RLM` per Turn, persists
Sessions and committed history, and streams typed Runtime Events through FastAPI
SSE. The maintained operator client is the pi-tui terminal in
`tools/fleet-tui/`; it does not contain a model, provider credentials, or
Sandbox runtime.

## What the repository contains

| Area | Purpose |
| --- | --- |
| `src/fleet_rlm/` | Canonical Python package and FastAPI service |
| `tools/fleet-tui/` | TypeScript terminal client using pi-tui |
| `config/fleet.toml` | Required, non-secret runtime policy |
| `migrations/` | Alembic-owned live database schema |
| `scripts/` | Validation, live-proof, benchmark, evaluation, and release tools |
| `tests/` | Unit, contract, end-to-end, database, live, and benchmark tests |
| `docs/` | Maintained engineering guides and reference material |

## Core flow

One Turn starts at `POST /api/sessions/{session_id}/turns`. The API validates
the deterministic local User and Workspace scope, idempotency key, Attachments,
and Skill selections. `src/fleet_rlm/chat/turn_coordinator.py` opens or
replays a Run, `src/fleet_rlm/chat/run_preparation.py` builds its bounded
execution context, and `src/fleet_rlm/rlm/runner.py` invokes a fresh native
DSPy RLM. `src/fleet_rlm/chat/run_lifecycle.py` validates the outcome and owns
Artifact promotion and atomic Turn Commit.

Live progress is transport-neutral until
`src/fleet_rlm/api/sse.py` projects it into the AI SDK UI v1 stream. The TUI
validates the same contract before rendering reasoning, code, interpreter
output, Tool activity, results, and Artifacts in native terminal scrollback.
Committed Turns use a separate durable `AssistantPart` contract and can be
projected back into the same display model without re-running the RLM.

## Start here

- [Architecture](overview--architecture) traces the application, runtime, persistence,
  SSE, and terminal boundaries.
- [Getting started](overview--getting-started) covers local setup and validation.
- [Glossary](overview--glossary) defines the vocabulary used in source and docs.
- [Turn execution](features--turn-execution) follows a request through
  preparation, native execution, commit, and replay.
- [HTTP API](api) groups public routes and their failure contracts.
- [Testing](how-to-contribute--testing) explains the repository's quality
  lanes.

## Runtime vocabulary

Fleet distinguishes several kinds of state:

- A **Session** owns ordered committed **Turns**.
- A **Run** is one execution attempt for a Turn. It owns claims, heartbeats,
  cancellation, and cleanup.
- A **Sandbox** is Daytona compute. A **Workspace** is the process-local
  application namespace and is not a Sandbox checkout.
- **Session Workspace** files and **Workspace Memory** are immediate durable
  Volume state. They are not Session History.
- An **Artifact Candidate** is private until `RunLifecycle.finish()` promotes it
  during Turn Commit.

See [Sessions and Turns](primitives--sessions-and-turns), [Runs and
claims](primitives--runs-and-claims), and [Artifacts and
Attachments](primitives--artifacts-and-attachments) for the domain
contracts.
