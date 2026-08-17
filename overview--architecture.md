# Architecture

Fleet RLM is one FastAPI backend plus one terminal client. The backend owns LLM execution,
sandbox lifecycle, streaming, and persistence; the terminal owns rendering only. Runtime policy
comes from [`config/fleet.toml`](../../config/fleet.toml); secrets come from `FLEET_*` environment
variables referenced by that policy. The only public run environment is `daytona`.

## Turn lifecycle

```mermaid
graph TD
    Client["POST /api/sessions/{id}/turns + Idempotency-Key"] --> Validation["validate scope, attachments, skills"]
    Validation --> Coordinator["TurnCoordinator.open()"]
    Coordinator --> Begin["RunLifecycle.begin(): replay or atomic Run claim"]
    Begin --> Prepare["DefaultRunPreparer.prepare(): context, tools, environment"]
    Prepare --> Runner["RLMRunner: one fresh native dspy.RLM"]
    Runner --> Interpreter["Daytona interpreter (REPL, host tools)"]
    Interpreter --> Events["RuntimeEvent stream (transport-neutral)"]
    Events --> Finish["RunLifecycle.finish()"]
    Finish --> Commit["atomic Turn/Run/Checkpoint/Artifact commit"]
    Commit --> Terminal["exactly one run.completed + cleanup"]
    Events --> SSE["api/sse.py projection"] --> Client
```

Every turn constructs a fresh `dspy.RLM` (`src/fleet_rlm/rlm/dspy_contract.py`) and a fresh caller-owned
interpreter. Within one Run the interpreter context is reused so Python state persists across RLM
iterations; the next Run gets a fresh context. `RunLifecycle.finish()`
(`src/fleet_rlm/chat/run_lifecycle.py`) owns result snapshots, Artifact promotion, and the atomic
commit; `TurnCoordinator` (`src/fleet_rlm/chat/turn_coordinator.py`) owns stream settlement, terminal
ordering, and cleanup. A failed commit advances no session history and publishes no Artifact identity.

## Composition and ownership

```mermaid
graph LR
    Factory["app.create_app()"] --> Shell["FastAPI shell + routers + static Skill catalog"]
    Shell --> Lifespan["lifespan"]
    Lifespan --> Inventory["RuntimeInventory (composition/)"]
    Inventory --> Daytona["Daytona inventory (composition/daytona.py)"]
    Inventory --> Testing["private deterministic inventory (composition/testing.py)"]
    Routes["api/routes/*"] --> Deps["api/dependencies.py aliases"] --> Inventory
    Lifespan --> Dispose["detach inventory, dispose closeables"]
```

`create_app()` (`src/fleet_rlm/app.py`) installs handlers, routers, and the immutable bundled Skill
catalog, and nothing else. The FastAPI lifespan validates settings and installs exactly one complete
inventory through `src/fleet_rlm/composition/`: Daytona for production, or an explicitly injected
deterministic composition for private tests. Routes never construct stores, engines, LMs, or provider
clients; they resolve modules through dependency aliases.

## Daytona boundary

All Daytona SDK imports are confined to `src/fleet_rlm/daytona/`. The composition owns one
process-scoped `AsyncDaytona`; most operations stay native async, and only DSPy's synchronous
`CodeInterpreter.execute()` seam receives an explicit, allowlisted async-to-sync view
(`src/fleet_rlm/daytona/dspy_sync_bridge.py`) on the DSPy worker thread. Sandbox leases
(`src/fleet_rlm/daytona/sandbox_lease.py`) own confirmed deletion; the versioned Workspace Agent
(`src/fleet_rlm/daytona/workspace_agent.py`) provides fail-closed host-mediated filesystem and memory
operations inside the sandbox.

## Events, SSE, and the terminal

```mermaid
graph LR
    Runner --> CanonicalEvents["canonical events (events/canonical.py)"]
    CanonicalEvents --> Live["live-adapters → turn-reducer → store"]
    Durable["CommittedTurn (AssistantPart union)"] --> DurableP["durable-adapters → turn-reducer → store"]
    Live --> Render["pi-tui alternate-screen ScrollView"]
    DurableP --> Render
    CanonicalEvents --> SSE2["api/sse.py → browser/HTTP clients"]
```

Live SSE chunks and durable reload parts both adapt into one canonical event vocabulary
(`src/fleet_rlm/events/canonical.py`, mirrored in `tools/fleet-tui/src/tui/canonical.ts`); the single
source-agnostic reducer `tools/fleet-tui/src/tui/turn-reducer.ts` folds them into conversation state.
The terminal renders through `@earendil-works/pi-tui` in an alternate-screen follow-end viewport.

## External dependencies

- **Daytona** — sandbox platform (interpreters, volumes, snapshots); one `AsyncDaytona` client.
- **Databricks MLflow** — optional DSPy tracing backend (`src/fleet_rlm/observability/`); fail-soft.
- **Databricks AI Gateway / LLM providers** — reached only through `dspy.LM` per selected profile.
- **PostgreSQL via asyncpg/psycopg** — durable store; SQLite supported for local/test helpers.
- **PostHog** — policy-controlled product analytics (`src/fleet_rlm/posthog_client.py`).

## Deeper dives

- [Turn pipeline](systems--turn-pipeline) — claim, preparation, execution, commit ownership
- [RLM runtime](systems--rlm-runtime) — DSPy contract, recursion, events, tools
- [Daytona runtime](systems--daytona-runtime) — leases, broker, volumes, Workspace Agent
- [Persistence](systems--persistence) — repositories, claim policy, migrations
- [Fleet TUI](applications--fleet-tui) — projection pipeline and rendering
- Language breakdown and code statistics: [By the numbers](by-the-numbers)
