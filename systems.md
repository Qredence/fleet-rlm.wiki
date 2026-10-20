# Systems

Internal architectural components of Fleet RLM Lite. Each entry covers one runtime boundary: what
owns it, how it works, and where to change it.

Active contributors: Zachary Bensalem

## Purpose

The runtime is a set of cooperating systems around one execution core. Read this section when you
need to change behavior below the terminal client: routing, sandbox execution, persistence, session
ownership, Skills, optimization, or the client itself.

## Subsystem map

| System | Owns | Entry point | Depth |
| --- | --- | --- | --- |
| [Engine](engine/index.md) | Turn orchestration, routes, DSPy programs, child agents | `src/fleet_rlm/engine/turn.py` | 4 pages |
| [Sandbox](sandbox/index.md) | Daytona lifecycle, interpreter, transport | `src/fleet_rlm/sandbox/manager.py` | 3 pages |
| [Store](store/index.md) | All SQL, migrations, Turn commits | `src/fleet_rlm/store/db.py` | 2 pages |
| [Session and workspace](session-and-workspace/index.md) | Runtime registry, leases, datasets | `src/fleet_rlm/session.py` | 3 pages |
| [Skills](skills/index.md) | Skill validation, sync, selection | `src/fleet_rlm/skills.py` | 3 pages |
| [Optimization](optimization/index.md) | Datasets, scoring, GEPA, candidate artifacts | `src/fleet_rlm/optimize/` | 4 pages |
| [Terminal client](terminal-client/index.md) | CLI, launcher, TUI, slash commands | `src/fleet_rlm/cli.py` | 3 pages |

```mermaid
graph LR
    TUI[Terminal client] -->|HTTP / SSE| API[api/]
    API --> SES[Session and workspace]
    SES --> ENG[Engine]
    ENG --> SBX[Sandbox]
    ENG --> STO[Store]
    ENG --> SKL[Skills]
    ENG --> OPT[Optimization]
    SBX --> DAY[Daytona]
    STO --> PG[(PostgreSQL)]
```

## Dependency direction

The runtime is layered so that each system can be reasoned about alone:

1. `config.py`, `observability.py`, `workspace.py`, `dspy_support.py` — leaves with no runtime
   dependencies.
2. `sandbox/` — depends on config and workspace; knows nothing about Turns.
3. `store/` — depends on workspace path validation; owns SQL.
4. `skills/` — filesystem validation and sync; used by sandbox preparation.
5. `engine/` — composes sandbox, store host, Skills, and DSPy programs.
6. `session.py`, `api/` — compose the engine behind one runtime per Session.
7. `tui/`, `cli.py`, `launcher.py` — speak only HTTP.

`engine/turn.py` is the seam: everything above it is transport, everything below it is execution.

## Cross-cutting concerns

- **Budgets and deadlines** are owned by `DaytonaSandboxManager.consume_budget` and the Turn
  watchdog; see [Turn pipeline](engine/turn-pipeline.md).
- **Tracing** is created by `src/fleet_rlm/observability.py` and consumed by
  `src/fleet_rlm/optimize/scorers.py`; see [Tracing](how-to-monitor--tracing).
- **Redaction** applies anywhere model or tool text is captured: activity previews, SSE payloads,
  trace attributes, and learned notes.
- **Persistence** is always through `Store`; no system writes SQL of its own.

## Entry points for modification

- Change model-facing behavior: start in `src/fleet_rlm/engine/signatures.py`, then
  `src/fleet_rlm/engine/programs.py`.
- Change execution behavior: `src/fleet_rlm/sandbox/interpreter.py` and
  `src/fleet_rlm/sandbox/runtime/repl.py`.
- Change what persists: `src/fleet_rlm/store/db.py` plus a numbered migration.
- Change what the user sees: `src/fleet_rlm/tui/render.py` and `src/fleet_rlm/api/events.py`.

## Related

- [Features](features) — cross-cutting capabilities built from these systems
- [Primitives](primitives) — the domain objects that travel between them
- [Architecture](overview--architecture) — the whole picture
