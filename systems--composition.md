# Composition
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/composition/` is the FastAPI lifespan wiring layer. It turns one
resolved `Settings` object into a complete `RuntimeInventory`, publishes it
on `app.state`, and owns startup rollback and shutdown disposal. Production
Daytona wiring is in `live.py`; credential-free deterministic wiring is in
`testing.py`; `inventory.py` defines the provider-neutral graph.

## Directory layout

```text
src/fleet_rlm/composition/
├── inventory.py # RuntimeInventory and readiness validation
├── live.py      # Daytona production composition and disposal
└── testing.py  # deterministic private test composition
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `RuntimeInventory` | `src/fleet_rlm/composition/inventory.py` | Route-facing services, stores, database lifecycle, and background resources. |
| `RuntimeDatabaseLifecycle` | `src/fleet_rlm/composition/inventory.py` | Database compatibility and close hooks. |
| `validate_complete()` | `src/fleet_rlm/composition/inventory.py` | Readiness gate that rejects missing required services. |
| `install_runtime_inventory()` / `clear_runtime_inventory()` | `src/fleet_rlm/composition/inventory.py` | Atomic app-state publish and detach helpers. |
| `build_daytona_composition()` | `src/fleet_rlm/composition/live.py` | Builds the live Daytona graph with rollback. |
| `install_daytona_composition()` / `dispose_daytona_composition()` | `src/fleet_rlm/composition/live.py` | FastAPI lifespan entry and disposal. |
| `build_local_inventory()` | `src/fleet_rlm/composition/testing.py` | Builds deterministic local adapters. |
| `install_testing_composition()` | `src/fleet_rlm/composition/testing.py` | Installs the private test composition. |

## How it works

`create_app()` in `src/fleet_rlm/app.py` creates the FastAPI shell, routers,
error handlers, and bundled Skill catalog. Its lifespan loads settings and
installs the selected composition.

The live path validates Daytona, model, database, and Snapshot settings,
creates the async database engine and Daytona client, builds provisioning,
Session management, workspace gateways, Attachments, Artifacts, capabilities,
Run lifecycle, and observability, then reconciles settling Runs and publishes
the inventory. Partial startup is disposed in reverse order.

Two maintenance tasks are composition-owned: deferred Daytona orphan cleanup
and deferred Memory promotion-outbox reconciliation. They are started only
after the inventory passes `validate_complete()`. Shutdown cancels or drains
them before closing provider and database resources.

```mermaid
graph TD
    App["create_app"] --> Settings["load_runtime_settings"]
    Settings --> Live["build_daytona_composition"]
    Live --> DB["database compatibility"]
    Live --> Daytona["Daytona client and Session manager"]
    Live --> Workspace["workspace and volume gateways"]
    Live --> Prep["Run preparation"]
    Live --> Life["Run lifecycle and stores"]
    Life --> Recover["settling-run reconciliation"]
    Recover --> Inventory["RuntimeInventory"]
    Inventory --> Gate["validate_complete"]
    Gate --> Ready["app.state.composition_ready"]
```

The testing composition intentionally avoids Daytona and provider credentials.
It uses deterministic LM/interpreter doubles, local storage mirrors, cache-only
URL fetching, and the same provider-neutral route interfaces.

## Integration points

- [Configuration](systems--configuration) supplies typed settings.
- [Turn pipeline](turn-pipeline/index.md) consumes lifecycle, preparation, and
  runner services from the inventory.
- [Daytona runtime](daytona-runtime/index.md) implements live provider seams.
- [Persistence](systems--persistence) owns the database stores and startup recovery.

## Entry points for modification

- Add a route dependency by extending `RuntimeInventory`, its required-field
  validation, and both live/testing builders.
- Change live resource order in `build_daytona_composition()` and its disposal
  path.
- Change deterministic behavior only in `testing.py`; do not weaken live
  provider boundaries for tests.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/composition/inventory.py` | Runtime graph and readiness gate |
| `src/fleet_rlm/composition/live.py` | Live Daytona wiring and lifecycle |
| `src/fleet_rlm/composition/testing.py` | Credential-free test graph |
| `src/fleet_rlm/app.py` | App shell and lifespan dispatch |
