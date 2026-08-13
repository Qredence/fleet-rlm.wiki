# Architecture
Active contributors: Zachary BENSALEM

Fleet RLM is a single FastAPI backend with one maintained terminal client. The backend executes one fresh native `dspy.RLM` per Turn inside a Daytona sandbox, exposes the run as an SSE stream, and commits results atomically to a SQLAlchemy-backed store.

## System components

```mermaid
graph TD
    TUI[pi-tui client<br/>tools/fleet-tui] -->|HTTP + SSE| API[FastAPI app<br/>src/fleet_rlm/api]
    API --> DEP[api/dependencies.py<br/>runtime module aliases]
    DEP --> INV[RuntimeInventory<br/>composition/]
    INV --> TC[TurnCoordinator<br/>chat/]
    TC --> RL[RunLifecycle + RLMRunner<br/>chat/, rlm/]
    RL --> DSPY[dspy.RLM 3.3.x]
    DSPY --> INTERP[Daytona interpreter<br/>daytona/]
    DSPY --> TOOLS[Host tools<br/>files/, skills/, sessions/]
    RL --> PERSIST[Repositories<br/>persistence/]
    PERSIST --> DB[(SQLAlchemy + Alembic)]
    INV --> DAY[AsyncDaytona<br/>daytona/]
    DAY --> SBX[Daytona sandboxes + volumes]
```

The FastAPI app itself stays thin. `create_app()` in `src/fleet_rlm/app.py` installs routers, error handlers, and the static in-memory bundled Skill catalog. The FastAPI lifespan then installs exactly one complete runtime inventory: `composition/daytona.py` for production, `composition/testing.py` for the private deterministic test composition. Routes never construct stores, engines, LMs, or provider clients; they retrieve composed modules through aliases in `src/fleet_rlm/api/dependencies.py`.

## The Turn flow

```mermaid
sequenceDiagram
    participant C as TUI client
    participant A as FastAPI routes
    participant T as TurnCoordinator
    participant R as RLMRunner
    participant D as Daytona
    participant P as Persistence

    C->>A: POST /api/sessions/{id}/turns + Idempotency-Key
    A->>A: validate local scope, attachments, skill selections
    A->>T: open()
    T->>T: RunLifecycle.begin(): replay or atomic Run claim
    T->>T: DefaultRunPreparer.prepare(): context, tools, leases
    T->>R: execute fresh dspy.RLM
    R->>D: acquire interpreter lease, mount workspace volume
    R->>R: iterate: reason, code, tools, outputs
    R-->>C: RuntimeEvents over SSE (stream)
    R->>T: finish()
    T->>T: snapshot result, promote artifacts, atomic commit
    T-->>C: artifact.created* then exactly one run.completed
    T->>T: cleanup, release lease
```

Malformed request bodies fail as ordinary HTTP errors before the stream opens. Claim, ownership, and preparation failures after the stream opens emit closed `error` + `finish` chunks instead of late HTTP responses. A failed commit advances no Session history, publishes no Artifact identity, and still releases owned resources.

## Ownership boundaries

The codebase enforces hard ownership boundaries, checked mechanically by `scripts/check_codebase_tree.py`:

- **Daytona SDK imports** are confined to `src/fleet_rlm/daytona/`. No other module imports the SDK.
- **`RLMRunner`** executes the RLM but owns no commit or resource release. `RunLifecycle.finish()` in `src/fleet_rlm/chat/run_lifecycle.py` owns result snapshots, Artifact publication, and the atomic Turn commit; `TurnCoordinator` in `src/fleet_rlm/chat/turn_coordinator.py` owns stream orchestration, terminal ordering, and final cleanup.
- **Runtime Events are transport-neutral.** Only `src/fleet_rlm/api/sse.py` projects the public AI SDK UI v1 stream; `src/fleet_rlm/api/ui_stream.py` owns the typed live chunk union.
- **Persistence** implements domain repository interfaces; Alembic owns live schema evolution. `create_tables` exists only for explicit SQLite test/local helpers.
- **Bundled Skills** (in `src/fleet_rlm/skills/bundled/`) are model-facing product workflows; they never register host tools.

## The delegation ladder

The Root RLM follows a bounded delegation ladder, measured by the routing evaluation benchmarks:

1. Python for deterministic work
2. Native `llm_query` / `llm_query_batched` for semantic work
3. `rlm_query` for one iterative isolated subproblem
4. Root-only `rlm_query_batched` for ordered independent child RLMs

Recursive children remain one native level deep, receive copied DSPy Root/Sub runtimes, and return evidence for Root verification and synthesis. The shared recursive budget is reserved atomically, and sibling concurrency is capped by `recursion_max_parallel_children`.

## Persistence and durability

- Session history is committed only at Turn Commit; `CommittedTurn` is the only replay source.
- Attachments are written to Workspace Volume Scope before metadata; Artifact Candidates are private Run outputs until verified bytes reach UUID-unique durable paths.
- Workspace Memory is a separate workspace-wide `memory/MEMORIES.md` log that survives failed Runs and sandbox replacement.
- Live schema is owned by Alembic through one canonical baseline; startup never applies migrations automatically.

## The terminal client

The pi-tui client owns no model, provider key, or sandbox. It consumes the HTTP/SSE contract: `src/fleet-tui/src/fleet-turn-stream.ts` owns strict stream lifecycle, `src/fleet-tui/src/sse.ts` owns frame validation, `src/fleet-tui/src/tui/live-projection.ts` and `durable-projection.ts` project SSE chunks and reloaded turns into `src/fleet-tui/src/tui/store.ts` (atomic hydration). Rendering is a follow-end `ScrollView` in native terminal scrollback with no mouse capture and no application transcript viewport.

## Language and size

- Python ~173 source files under `src/fleet_rlm/`, TypeScript ~30 files under `tools/fleet-tui/src/`
- Tests: ~157 unit files, 34 contract files, 2 e2e, 15 live (opt-in)
- See [By the numbers](by-the-numbers) for the full snapshot.
