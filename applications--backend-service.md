# Backend service
Active contributors: Zachary BENSALEM


The backend is the FastAPI service that makes the RLM runtime available over HTTP and SSE. It owns process lifetime through a lifespan-managed composition layer, exposes routes that translate HTTP calls into runtime-module operations, and derives the OpenAPI contract from the same models the SSE stream uses.

## Purpose

The backend is the single deployment unit for Fleet RLM. It binds to `src/fleet_rlm/` and, on startup, installs exactly one complete runtime inventory: settings, database engine, Session/Turn lifecycle services, the Skill catalog, and the Daytona sandbox gateway. Every Turn is executed by a fresh native `dspy.RLM` inside a Daytona sandbox, and the backend projects live reasoning and tool activity to the client over SSE. It has no caller authentication: it uses one deterministic process-local User and Workspace scope, binds loopback by default, and is meant to be reached through the [pi-tui client](fleet-tui/index.md) on the same machine.

## Directory layout

```
src/fleet_rlm/
├── app.py                 # create_app() factory and lifespan
├── main.py                # ASGI entrypoint: app = create_app()
├── config.py              # strict runtime settings resolution from config/fleet.toml
├── config_policy.py       # non-secret policy editing for restart
├── api/
│   ├── dependencies.py    # FastAPI dependency aliases into the runtime inventory
│   ├── openapi.py         # OpenAPI contract generation
│   ├── sse.py             # public AI SDK UI v1 SSE projection
│   ├── ui_stream.py       # typed live transport chunk union
│   ├── errors.py          # error handlers
│   └── routes/            # turns, sessions, attachments, artifacts, runs, skills, settings, volume, workspace_files
├── composition/           # installs/disposes one runtime inventory
└── ...
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| Application factory | `src/fleet_rlm/app.py` | `create_app()` installs routers, handlers, OpenAPI contract, and the bundled Skill catalog. |
| ASGI entrypoint | `src/fleet_rlm/main.py` | Exposes `app = create_app()` for uvicorn and cloud deploy. |
| Runtime settings | `src/fleet_rlm/config.py` | Resolves the required TOML profile and referenced environment variables; rejects retired ones. |
| Composition installer | `src/fleet_rlm/composition/daytona.py` | `install_daytona_composition()` builds the complete runtime inventory and owns startup/shutdown rollback. |
| Runtime inventory | `src/fleet_rlm/composition/inventory.py` | Holds the composed modules and sets `app.state.composition_ready`. |
| Dependency aliases | `src/fleet_rlm/api/dependencies.py` | Routes pull composed modules through typed `Depends` aliases; never construct stores or engines. |
| SSE projection | `src/fleet_rlm/api/sse.py` | Projects the public AI SDK UI v1 stream from typed chunks. |
| Transport union | `src/fleet_rlm/api/ui_stream.py` | Typed live chunk union shared by SSE and OpenAPI. |
| OpenAPI contract | `src/fleet_rlm/api/openapi.py` | Generates the root OpenAPI from the same route and model surface. |

## How it works

`create_app()` builds the FastAPI app synchronously, then the lifespan owns all runtime state. Routers and the Skill catalog are wired at build time; engines, stores, providers, and the Daytona gateway appear only after lifespan composition succeeds.

```mermaid
flowchart TD
    A[main.py app = create_app] --> B[app.py create_app]
    B --> C[install_error_handlers]
    B --> D[install_openapi_contract]
    B --> E[include 9 routers]
    B --> F[build_bundled_skill_catalog]
    B --> G[lifespan]
    G --> H[MLflowRuntime.start]
    H --> I{run_environment}
    I -->|daytona| J[require_daytona_settings]
    I -->|injected installer| K[local_db_lifespan]
    J --> L[install_daytona_composition]
    L --> M[inventory: engine, stores, coordinator, gateway]
    M --> N[app.state.composition_ready = True]
    N --> O[yield: routes serve]
    O --> P[dispose_daytona_composition]
    P --> Q[MLflowRuntime.close]
    K --> R[create engine + tables for sqlite]
    R --> M
```

Lifespan details:

- It validates settings, starts and later closes the fail-soft MLflow tracing runtime.
- For the public runtime it calls `require_daytona_settings()`, installs the Daytona composition, yields, then disposes it in a `finally`. For injected private tests it runs a local database-backed lifespan that creates SQLite tables directly (`create_tables` is restricted to test/offline use).
- On startup it calls `reconcile_settling` on the run-state store so interrupted Runs recover; on shutdown it detaches the inventory, drains the cleanup supervisor (30 seconds), and closes the database engine.

Routes stay thin. Each route declares a dependency alias such as `TurnCoordinatorDep` from `src/fleet_rlm/api/dependencies.py`; the dependency reads `get_runtime_inventory(request.app)` and returns the composed module, or raises a closed-contract 503 (`turn_unavailable`) when lifespan composition is incomplete. `get_ready_runtime_inventory()` also gates on `app.state.composition_ready`.

The transport contract is shared: `src/fleet_rlm/api/ui_stream.py` defines the typed live chunk union, `src/fleet_rlm/api/sse.py` projects it onto the public AI SDK UI v1 SSE stream, and `src/fleet_rlm/api/openapi.py` derives the root OpenAPI from the same models. The generated `openapi.yaml` and `tools/fleet-tui/src/generated/openapi.ts` are synced by `make api-sync` and checked by `make api-check`.

## Integration points

- **Routes**: `src/fleet_rlm/api/routes/` (turns, sessions, attachments, artifacts, runs, skills, settings, volume, workspace_files). The settings routes are loopback-only and edit non-secret TOML policy via `require_loopback_client` in `src/fleet_rlm/api/dependencies.py`.
- **Runtime composition**: `src/fleet_rlm/composition/` installs one complete Daytona inventory and owns the process-scoped `AsyncDaytona`.
- **Persistence**: `src/fleet_rlm/persistence/database.py` and Alembic. Startup never applies migrations; the CLI verifies the configured database is at the canonical Alembic head.
- **Observability**: `src/fleet_rlm/observability/mlflow_runtime.py` runs fail-soft tracing controlled by the selected TOML profile.
- **Client**: the [pi-tui client](fleet-tui/index.md) is the only maintained consumer of the SSE and HTTP surface.

## Entry points for modification

- Add or change an HTTP route in `src/fleet_rlm/api/routes/`, then update `app.include_router(...)` in `src/fleet_rlm/app.py`.
- Change lifespan composition or inventory wiring in `src/fleet_rlm/composition/`.
- Change settings resolution or policy in `src/fleet_rlm/config.py` and `src/fleet_rlm/config_policy.py`.
- Change the transport contract in `src/fleet_rlm/api/ui_stream.py` and `src/fleet_rlm/api/sse.py`, then run `make api-sync` and `make api-check`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/main.py` | ASGI entrypoint (`app = create_app()`). |
| `src/fleet_rlm/app.py` | `create_app()` factory and lifespan. |
| `src/fleet_rlm/composition/daytona.py` | Daytona composition install/dispose. |
| `src/fleet_rlm/composition/inventory.py` | Runtime inventory container and `composition_ready` flag. |
| `src/fleet_rlm/api/dependencies.py` | Dependency aliases into the runtime inventory. |
| `src/fleet_rlm/api/sse.py` | Public SSE projection. |
| `src/fleet_rlm/api/ui_stream.py` | Typed live chunk union. |
| `src/fleet_rlm/api/openapi.py` | OpenAPI contract generation. |
| `src/fleet_rlm/config.py` | Runtime settings resolution. |
| `.github/workflows/fastapi-cloud-deploy.yml` | Deploys via `uv run fastapi deploy` on push to main. |

## Run modes and cloud deploy

- `uv run fleet web` and `uv run fleet-rlm serve-api --port 8000` start the backend only; both use the profile selected by `[config] default_profile`.
- `uv run fleet cli` supervises the backend plus the pi-tui client; see the [fleet CLI](applications--fleet-cli) page.
- `make cloud-preflight` checks the locked `fastapi` CLI is available. Cloud deployment is handled by `.github/workflows/fastapi-cloud-deploy.yml`, which runs `uv run fastapi deploy` on push to `main`.
