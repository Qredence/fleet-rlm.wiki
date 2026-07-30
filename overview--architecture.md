# Architecture

Fleet RLM is one repository with two deployable pieces: a Python FastAPI backend (`src/fleet_rlm/`) and a TypeScript terminal client (`tools/fleet-tui/`). The backend owns all models, provider keys, Sandboxes, and durable state; the terminal owns only presentation and consumes the HTTP/SSE contract.

## Turn flow

Every execution is a Turn on a Session. One Turn flows through preparation, native RLM execution, event projection, and atomic settlement:

```mermaid
sequenceDiagram
    participant Client as pi-tui client
    participant API as FastAPI routes (api/)
    participant Coord as TurnCoordinator (chat/)
    participant Prep as DefaultTurnPreparer (chat/)
    participant RLM as RLMRunner (rlm/)
    participant Life as TurnLifecycle (chat/)
    participant DB as persistence/

    Client->>API: POST /api/sessions/{id}/turns + Idempotency-Key
    API->>Coord: open turn stream (SSE)
    Coord->>Life: begin(), replay or atomic Run claim
    Life-->>Coord: claimed Run
    Coord->>Prep: prepare(): context, tools, environment
    Prep-->>Coord: PreparedTurn (RLMExecutionSpec)
    Coord->>RLM: execute one fresh native dspy.RLM
    RLM-->>Client: RuntimeEvents projected as SSE chunks
    RLM-->>Coord: RLMOutcome (no terminal event)
    Coord->>Life: finish()
    Life->>DB: validate result, promote Artifacts (Daytona), atomic commit
    Coord-->>Client: artifact.created* then exactly one run.completed
    Coord->>Coord: cleanup, release Interpreter Lease
```

Preparation failures are ordinary HTTP errors. Failures after SSE headers emit exactly one sanitized terminal event. A failed commit advances no Session history and publishes no Artifact. The detailed contract lives in `docs/architecture.md`.

## Component ownership

```mermaid
graph LR
    subgraph Client process
        TUI[tools/fleet-tui]
    end
    subgraph Backend process
        APP[app.py create_app] --> API[api/ routers + SSE]
        APP --> COMP[composition/ lifespan runtime]
        API --> CHAT[chat/ turn pipeline]
        CHAT --> RLM[rlm/ dspy.RLM contract]
        CHAT --> DAY[daytona/ sandbox boundary]
        CHAT --> SESS[sessions/ artifacts/ files/ skills/]
        CHAT --> PERS[persistence/ SQLAlchemy + Alembic]
        OBS[observability/ MLflow tracing] -.fail-soft.-> CHAT
    end
    TUI -->|HTTP/SSE| API
```

Module rules enforced by `scripts/check_codebase_tree.py`:

- Daytona SDK imports are confined to `src/fleet_rlm/daytona/`.
- DSPy private-protocol knowledge is confined to `src/fleet_rlm/rlm/dspy_contract.py` and `src/fleet_rlm/rlm/dspy_interpreter_contract.py`.
- Routes stay thin HTTP translators; they retrieve composed runtime modules through `src/fleet_rlm/api/dependencies.py`.
- `src/fleet_rlm/sessions/committed_turn.py` is the sole serialization for Turn replay.

## Runtime environments

The FastAPI lifespan installs exactly one complete runtime inventory, selected by the active profile in `config/fleet.toml`:

| | Deno | Daytona |
| --- | --- | --- |
| Interpreter | DSPy default Deno/Pyodide | Fresh interpreter per Turn on a Daytona Sandbox |
| Durable files | Attachments only | Workspace Volume Scope: Attachments, Artifacts, Session Workspace, Workspace Memory, result snapshots |
| Artifact promotion | No | Yes, gated by Turn Commit |
| Composition | `src/fleet_rlm/composition/deno.py` | `src/fleet_rlm/composition/daytona.py` |

Within one Run, interpreter calls reuse one context so Python state persists across RLM iterations; every later Run gets a fresh context. Replacing a Sandbox remounts the Workspace Volume but does not preserve Python globals.

## Language breakdown

The backend is Python (managed by `uv`, pinned `dspy==3.3.0b1`, FastAPI, SQLAlchemy async, Alembic). The terminal client is TypeScript ESM (Node 22.19+, pnpm, pi-tui renderer). See [By the numbers](by-the-numbers) for measured counts.

## Related pages

- [Turn pipeline](systems--turn-pipeline), coordination, lifecycle, and the claim state machine
- [RLM runtime](systems--rlm-runtime), the DSPy contract and event emission
- [Daytona runtime](systems--daytona-runtime), sandboxes, volumes, and the interpreter lease
- [SSE stream contract](api--sse-stream), the public chunk protocol
