# Backend service
Active contributors: Zachary BENSALEM, Zochory


## Purpose

The backend service is the only Fleet RLM HTTP application. `src/fleet_rlm/app.py` `create_app()` builds the FastAPI shell: routers, error handlers, the OpenAPI contract, and a static in-memory bundled Skill catalog. It deliberately does not build runtime services. The FastAPI lifespan installs one complete runtime inventory through `src/fleet_rlm/composition/` (Daytona production, or an explicitly injected private-test composition) and owns rollback, settling recovery, and shutdown. `src/fleet_rlm/main.py` is the ASGI module that uvicorn imports: it instantiates one module-level `app = create_app()` using the `[config] default_profile` from `config/fleet.toml`.

## Directory layout

```text
src/fleet_rlm/
├── app.py              # FastAPI factory and lifespan dispatch
├── main.py             # ASGI entrypoint
├── api/                # routes, dependencies, errors, SSE, and OpenAPI
├── chat/               # TurnRuntime, lifecycle, preparation, and claim policy
├── composition/        # live/testing inventories and readiness validation
├── config/             # TOML loader, typed settings, policy editor
├── daytona/            # exclusive Daytona SDK boundary
├── observability/      # MLflow, tracing, PostHog, diagnostics
├── persistence/        # SQLAlchemy models, database, repositories
├── rlm/                # native RLM program and execution
├── sessions/           # Session and committed Turn domain models
├── skills/             # bundled Skill catalog and resolution
└── workspace/          # file, project, URL, and Memory domain ports
```

## Key abstractions

| Type/function | File | Description |
| --- | --- | --- |
| `create_app()` | `src/fleet_rlm/app.py` | Builds the FastAPI shell, routers, catalog, and lifespan closure |
| `_local_db_lifespan()` | `src/fleet_rlm/app.py` | DB-backed local/test lifespan used with an injected installer |
| `_reject_retired_environment_variables()` | `src/fleet_rlm/app.py` | Fails startup on removed environment variables, including `.env` files |
| `app` | `src/fleet_rlm/main.py` | Module-level ASGI application imported by uvicorn |
| `RuntimeInventory` | `src/fleet_rlm/composition/inventory.py` | One complete dynamic service graph per lifespan |
| `install_runtime_inventory()` | `src/fleet_rlm/composition/inventory.py` | Validates completeness, publishes, then marks composition ready |
| `install_daytona_composition()` | `src/fleet_rlm/composition/live.py` | Builds the production Daytona service graph |
| `build_bundled_skill_catalog()` | `src/fleet_rlm/skills/catalog.py` | Immutable in-memory skill catalog stored on `app.state` |

## How it works

`create_app()` first rejects retired environment variables, then resolves `Settings` (or takes an injected instance), configures logging, and defines the lifespan. On startup the lifespan attaches an `MLflowRuntime`, initializes PostHog, starts tracing, then either runs the injected `_local_db_lifespan` (engine creation, SQLite `create_tables` for test/offline only, inventory install, `reconcile_settling` recovery) or, for `run_environment == "daytona"`, validates Daytona settings and installs/disposes the Daytona composition. Any other run environment raises. On shutdown the inventory is cleared, the run cleanup supervisor drains for 30 seconds, the database engine disposes, MLflow closes, and PostHog shuts down.

Routes stay thin: they retrieve runtime modules through aliases in `src/fleet_rlm/api/dependencies.py` and never construct stores, LMs, or provider clients themselves. The skill catalog is built once at factory time and stored on `app.state.skill_catalog`.

```mermaid
graph TD
    uvicorn["uvicorn fleet_rlm.main:app :8000"] --> factory["create_app() src/fleet_rlm/app.py"]
    factory --> routers["api/routes/* routers"]
    factory --> catalog["bundled Skill catalog app.state"]
    factory --> settings["Settings from config/fleet.toml"]
    factory --> lifespan["FastAPI lifespan"]
    lifespan --> mlflow["MLflowRuntime + PostHog"]
    lifespan --> compose["composition/ install"]
    compose --> inventory["RuntimeInventory (TurnRuntime, RunLifecycle, stores, gateways)"]
    routers --> deps["api/dependencies.py aliases"] --> inventory
```

## Integration points

- [Runtime composition](systems--composition) owns what `install_daytona_composition()` actually wires.
- [TOML policy and settings](systems--configuration) owns `Settings` resolution and the loopback settings API.
- [HTTP + SSE API](api) documents the route contract; `make api-sync` regenerates `openapi.yaml` and the TUI client types.
- The [Fleet CLI](applications--fleet-cli) is how operators start this service locally.

## Entry points for modification

- Add or change an HTTP surface in `src/fleet_rlm/api/routes/`, register the router in `create_app()`, then run `make api-check`.
- Change composition wiring in `src/fleet_rlm/composition/`; inventory completeness is enforced by `RuntimeInventory.validate_complete()`.
- Change policy or settings resolution in `src/fleet_rlm/config/loader.py`; do not add ambient environment aliases or expose secret values.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/app.py` | Application factory, lifespan, router and catalog wiring |
| `src/fleet_rlm/main.py` | ASGI entrypoint |
| `src/fleet_rlm/config/loader.py` | TOML-profile Settings resolution |
| `src/fleet_rlm/api/dependencies.py` | Route-facing inventory aliases |
| `src/fleet_rlm/api/errors.py` | Sanitized error handlers |
| `src/fleet_rlm/composition/inventory.py` | Runtime inventory publish/clear/validate |
| `src/fleet_rlm/composition/live.py` | Production Daytona composition |
| `src/fleet_rlm/skills/catalog.py` | Bundled Skill catalog construction |
