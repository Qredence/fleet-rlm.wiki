# Architecture

Fleet RLM Lite is a client-server system with a DSPy execution core. The terminal client speaks
HTTP and Server-Sent Events to a FastAPI server; the server owns Sessions, runs Turns on worker
threads, executes generated Python in Daytona sandboxes, persists durable state in PostgreSQL, and
traces everything to MLflow.

## Component map

```mermaid
graph TD
    subgraph Client
        CLI[cli.py entry point]
        TUI[tui/: prompt loop, commands, render]
    end
    subgraph Server
        APP[api/app.py FastAPI app]
        SESS[session.py Session registry]
        TURN[engine/turn.py Turn runner]
        PROG[engine/programs.py AdaptiveFleetEngine]
    end
    subgraph Execution
        SBOX[sandbox/manager.py Daytona]
        INT[sandbox/interpreter.py DSPy interpreter]
    end
    subgraph State
        PG[(PostgreSQL Store)]
        VOL[(Daytona Volume)]
    end
    MLF[MLflow / Unity Catalog]

    CLI --> TUI
    TUI -->|HTTP / SSE| APP
    APP --> SESS
    SESS --> TURN
    TURN --> PROG
    PROG --> INT
    INT --> SBOX
    SBOX --> VOL
    TURN --> PG
    PROG --> MLF
```

Source of truth for each box:

| Layer | Code |
| --- | --- |
| CLI entry | `src/fleet_rlm/cli.py` |
| Terminal client | `src/fleet_rlm/tui/app.py`, `src/fleet_rlm/tui/commands.py`, `src/fleet_rlm/tui/render.py` |
| API app | `src/fleet_rlm/api/app.py`, `src/fleet_rlm/api/events.py` |
| Routes | `src/fleet_rlm/api/routes/sessions.py`, `turns.py`, `workspace.py` |
| Session runtime | `src/fleet_rlm/session.py` |
| Turn orchestration | `src/fleet_rlm/engine/turn.py` |
| DSPy programs | `src/fleet_rlm/engine/programs.py`, `src/fleet_rlm/engine/signatures.py` |
| Child agents | `src/fleet_rlm/engine/children.py` |
| Sandbox lifecycle | `src/fleet_rlm/sandbox/manager.py` |
| DSPy interpreter | `src/fleet_rlm/sandbox/interpreter.py` |
| Sandbox transport | `src/fleet_rlm/sandbox/repl.py`, `src/fleet_rlm/sandbox/runtime/repl.py` |
| Persistence | `src/fleet_rlm/store/db.py` |
| Optimization | `src/fleet_rlm/optimize/` |
| Tracing | `src/fleet_rlm/observability.py` |

## Request path in detail

```mermaid
sequenceDiagram
    participant TUI as tui/app.py
    participant API as api/routes/turns.py
    participant Sess as SessionRuntime
    participant Turn as engine/turn.py
    participant Eng as AdaptiveFleetEngine
    participant Box as Daytona sandbox
    participant DB as PostgreSQL

    TUI->>API: POST /sessions/{id}/turn
    API->>Sess: claim lease + lock
    Sess->>Turn: run on worker thread
    Turn->>DB: persist turn intent
    Turn->>Eng: prepare + forward
    Eng->>Box: execute generated Python
    Box-->>Eng: results via FLEET_RESULT
    Eng-->>Turn: answer, route, artifacts
    Turn->>DB: commit history, files, outcome
    Turn-->>API: SSE events streamed
    API-->>TUI: turn_complete + trace_id
```

The API route is async only for the Turn stream; the FastAPI routes are otherwise synchronous `def`
functions running in FastAPI's threadpool. `engine/turn.py` runs one Turn end to end: claim, prepare,
run, persist, report. See [Turn pipeline](systems--engine--turn-pipeline) for the state machine.

## Execution boundary

DSpy is the reasoning engine. All model-generated Python executes in Daytona, never in the server
process. Each Fleet namespace is one Daytona `code_interpreter` context (its own worker process)
prepared with Skill and workspace helpers plus `src/fleet_rlm/sandbox/runtime/repl.py`. An execution
is one `run_code` call bounded by the remaining Turn deadline. Host tools are bridged as
`FLEET_CALL` marker lines; results return in single `FLEET_RESULT` lines because Daytona drops
websocket connections on bursts of stdout writes.

The interpreter guard rejects a `SUBMIT` whose figures appear as literals in the submitting code but
were never produced by an execution or input. After two rejections per namespace the output is
accepted and flagged `ungrounded_submit`. See
[Interpreter and bridge](systems--sandbox--interpreter-and-bridge).

## State model

- **PostgreSQL** holds Sessions, Turns, memories, replay snapshots, and reviewed evidence. Every SQL
  statement in the runtime lives in `src/fleet_rlm/store/db.py`, over one connection pool. Schema
  bootstrap and Turn commits use explicit transactions; pooled connections are autocommit. Numbered
  additive migrations are recorded in a migration ledger.
- **Daytona Volume** holds workspace files under per-session subpaths (`files`, `artifacts`,
  `memory`, `skills`, `buffers`, `sessions`) plus a shared `/learned` notes mount. Workspace bytes do
  not live in Postgres in the current runtime.
- **Interpreter variables are not durable.** Session state survives restarts; kernel state does not.

A PostgreSQL advisory lock gives exactly one worker ownership of a Session runtime. Eviction fences
the runtime before releasing the Turn lock, and lease renewal cannot publish a connection after
closure begins. See [Session lifecycle](systems--session-and-workspace--session-lifecycle).

## Trust boundaries

```mermaid
graph LR
    subgraph Trusted["Trusted host (loopback)"]
        API[FastAPI server]
        PG[(PostgreSQL)]
    end
    subgraph External["External services"]
        DAY[Daytona API]
        GW[Databricks Gateway]
        ML[MLflow tracking]
    end
    API -->|credentials| DAY
    API -->|DATABRICKS_TOKEN| GW
    API -->|traces| ML
    API --> PG
```

- The HTTP API has **no caller authentication**. It binds to `127.0.0.1` by default; a non-loopback
  listener requires `FLEET_ALLOW_NON_LOOPBACK_BIND=true`, which is not authentication. Expose it only
  behind a separately secured boundary.
- Credentials (`DATABRICKS_TOKEN`, `FLEET_DAYTONA_API_KEY`, `FLEET_TYPESAFE_API_KEY`,
  `FLEET_DATABASE_URL`) stay on the server and are never returned by `/config`.
- Redaction of activity previews and traces is best-effort. Traces and artifacts may contain
  sensitive data. See [Security](security).

## Module layout and size

| Area | Files | Python lines |
| --- | --- | --- |
| `src/fleet_rlm/tui/` | 4 | 2,759 |
| `src/fleet_rlm/sandbox/` | 6 | 2,106 |
| `src/fleet_rlm/optimize/` | 8 | 2,672 |
| `src/fleet_rlm/engine/` | 5 | 1,055 |
| `src/fleet_rlm/store/` | 2 | 881 |
| `src/fleet_rlm/api/` | 9 | 1,130 |
| `src/fleet_rlm` (root modules) | 12 | 3,635 |

The largest files are `src/fleet_rlm/tui/app.py` (1,281 lines),
`src/fleet_rlm/sandbox/manager.py` (1,126), and `src/fleet_rlm/store/db.py` (876). Python is the only
implementation language: 46 source files, 14,238 lines, all under `src/fleet_rlm/`.

## Related

- [Systems](systems) — one section per internal subsystem
- [Session and turn](primitives--session-and-turn) — the domain primitives behind the flow
- [Design decisions](background--design-decisions) — why the runtime is shaped this way
