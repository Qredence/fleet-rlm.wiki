# Composition
Active contributors: Zachary BENSALEM


Composition is the FastAPI lifespan wiring that assembles one complete runtime inventory per application run. It owns the database engine, Run/Session lifecycle services, the Daytona sandbox gateway, the model bundle, and the Skill catalog, and it disposes those resources in reverse order at shutdown. A public Daytona composition and a private deterministic testing composition share the same inventory shape.

## Purpose

The backend routes never construct stores, engines, LMs, or provider clients. Instead the FastAPI lifespan installs exactly one `RuntimeInventory`, and routes pull composed modules through dependency aliases in `src/fleet_rlm/api/dependencies.py`. Composition exists so that startup can build and validate the full dynamic service graph before readiness, run startup recovery against interrupted Runs, and tear everything down cleanly. It is also the seam where the private deterministic test composition substitutes credential-free adapters for every provider-backed participant.

## Directory layout

```
src/fleet_rlm/composition/
├── __init__.py
├── common.py      # shared inventory helpers, local storage adapters, build_local_inventory
├── inventory.py   # RuntimeInventory dataclass, install/clear/get helpers, Protocols
├── daytona.py     # build_daytona_composition, install_daytona_composition, dispose_daytona_composition
└── testing.py     # install_testing_composition, create_testing_app (private, deterministic)
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| Inventory | `src/fleet_rlm/composition/inventory.py` | `RuntimeInventory` holds the composed graph; `install_runtime_inventory` validates completeness and sets `composition_ready`. |
| Provider-neutral Protocols | `src/fleet_rlm/composition/inventory.py` | `SettlingRunStateStore`, `RuntimeSessionManager`, `RuntimeProcessResources`, `AsyncCloseable` let recovery name surfaces without importing `daytona/`. |
| Daytona composition | `src/fleet_rlm/composition/daytona.py` | Builds the production inventory, owns startup recovery, orphan cleanup, and dispose. |
| Common builders | `src/fleet_rlm/composition/common.py` | `build_local_inventory`, `build_local_storage_adapters`, `rlm_options`, `no_provider_recovery_fence`. |
| Testing composition | `src/fleet_rlm/composition/testing.py` | `install_testing_composition` installs deterministic, credential-free adapters for private tests. |

## How it works

```mermaid
flowchart TD
    APP[create_app in src/fleet_rlm/app.py] -->|lifespan| START[MLflowRuntime.start]
    START --> CHOICE{run_environment / installer}
    CHOICE -->|daytona| DAY[install_daytona_composition]
    CHOICE -->|injected private test| TEST[install_testing_composition]
    DAY --> ENGINE[create_async_engine_from_url]
    DAY --> CHECK[ensure_database_compatible]
    DAY --> RES[DaytonaRuntimeResources]
    DAY --> RECOVERY[reconcile_settling with bounded fence]
    DAY --> ORPHAN[deferred orphan cleanup task]
    DAY --> INV[build RuntimeInventory]
    INV --> READY[install_runtime_inventory -> composition_ready=True]
    TEST --> LOCAL[build_local_inventory]
    TEST --> OVERLAY[overlay host volume adapters]
    OVERLAY --> READY
    READY --> YIELD[FastAPI yields: routes serve]
    YIELD --> DISPOSE[dispose_daytona_composition]
    DISPOSE --> ML[MLflowRuntime.close]
```

For the public runtime, `build_daytona_composition` validates settings with `require_daytona_settings`, builds the async engine, fails closed if the database is not at the Alembic head, constructs the Daytona runtime resources, then runs startup recovery (`_reconcile_daytona_settling`) with a bounded per-session fence under a 75-second budget. It defers a non-critical orphan sweep to a background task so cold-provisioned ephemeral sandboxes never block readiness. On failure, partial init is disposed inside a `try/except`. `install_daytona_composition` sets the DSPy sync bridge loop, installs the inventory, and replaces only the restart-facing `ConfigPolicyService`.

The private testing composition in `src/fleet_rlm/composition/testing.py` reuses `build_local_inventory` from `common.py` and overlays host volume and workspace-file adapters. It supplies a `TestingRLMFactory` that never calls a provider and a `TestingRunEnvironmentProvider` that yields an in-memory interpreter and sink. `create_testing_app` wires it into the app lifespan as an injected installer.

## Integration points

- FastAPI lifespan in `src/fleet_rlm/app.py` starts and closes the MLflow runtime and installs exactly one composition. The daytona path yields and disposes in a `finally`.
- Routes depend on the inventory through `get_runtime_inventory(request.app)` and gate on `composition_ready`; see `src/fleet_rlm/api/dependencies.py`.
- Startup recovery is exercised against the run-state store's `reconcile_settling`, wired through the `SettlingRunStateStore` Protocol. The Daytona composition supplies a bounded provider fence; `common.py` supplies `no_provider_recovery_fence` for deterministic compositions.
- Shutdown drains the cleanup supervisor (30 seconds), cancels the orphan sweep, disposes resources, then releases the DSPy sync bridge loop.

## Entry points for modification

- Add a composed service field to `RuntimeInventory` in `src/fleet_rlm/composition/inventory.py` and update `_REQUIRED_ROUTE_FIELDS` if routes depend on it.
- Change how the production graph is assembled or disposed in `src/fleet_rlm/composition/daytona.py`.
- Add a local/profile variant through the shared builders in `src/fleet_rlm/composition/common.py`.
- Change the deterministic test adapters in `src/fleet_rlm/composition/testing.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/composition/inventory.py` | `RuntimeInventory` and install/clear/get helpers. |
| `src/fleet_rlm/composition/daytona.py` | Daytona composition build, install, dispose, startup recovery. |
| `src/fleet_rlm/composition/common.py` | Shared local inventory and storage adapter builders. |
| `src/fleet_rlm/composition/testing.py` | Private deterministic composition for tests. |
| `src/fleet_rlm/api/dependencies.py` | Dependency aliases into the runtime inventory. |

See [Persistence](systems--persistence) for the run-state store surfaces recovery uses, and the [Backend service](applications--backend-service) page for how the lifespan drives composition.
