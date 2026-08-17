# Composition

Active contributors: Zachary BENSALEM

## Purpose

`src/fleet_rlm/composition/` is the FastAPI lifespan's wiring layer. It turns
one resolved `Settings` object into a complete, validated runtime service
graph (`RuntimeInventory`), publishes it on `app.state.runtime_inventory`, and
owns startup rollback and shutdown disposal. There are exactly two
compositions: `daytona.py` (production) and `testing.py` (private,
credential-free, imported directly by tests). `common.py` factors the local
inventory shared by both, and `inventory.py` defines the provider-neutral seam
types so composition never imports provider SDK modules.

## Directory layout

```
src/fleet_rlm/composition/
├── __init__.py     # Package summary
├── common.py       # Local storage adapters, RLM options, shared inventory builder
├── daytona.py      # DaytonaRuntimeResources wiring + startup/dispose
├── inventory.py    # RuntimeInventory graph + validate_complete() gate
└── testing.py      # Deterministic private test composition
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `RuntimeInventory` | `src/fleet_rlm/composition/inventory.py` | Frozen dataclass of every route-facing service plus DB lifecycle and deferred tasks |
| `validate_complete()` | `inventory.py` | Raises `RuntimeInventoryError` if any required route field is None before readiness |
| `install_runtime_inventory()` / `clear_runtime_inventory()` | `inventory.py` | Publish/detach the graph and flip `app.state.composition_ready` atomically |
| `SettlingRunStateStore` / `RuntimeSessionManager` / `RuntimeProcessResources` protocols | `inventory.py` | Provider-neutral seams so startup recovery needs no `daytona/` import |
| `build_daytona_composition()` | `src/fleet_rlm/composition/daytona.py` | Full Daytona graph; cleans up partial init on any failure |
| `install_daytona_composition()` / `dispose_daytona_composition()` | `daytona.py` | Lifespan entry points per composition-owned `SyncBridgeDispatcher` (QRE-154) |
| `build_local_inventory()` | `src/fleet_rlm/composition/common.py` | Shared in-memory/SQL inventory for local runtimes |
| `install_testing_composition()` | `src/fleet_rlm/composition/testing.py` | Credential-free deterministic adapters over an offline host Volume |
| `CompositionError` | `common.py` | Closed public failure for assembly errors |

## How it works

`create_app()` (in `src/fleet_rlm/app.py`) builds the FastAPI shell, routers,
error handlers, and the static bundled Skill catalog on
`app.state.skill_catalog`. The lifespan then installs one inventory:

- Production: `install_daytona_composition(app, settings)`.
- Tests: `create_testing_app()` calls `create_app(..., _composition_installer=install_testing_composition)`
  so the test lifespan explicitly installs the private deterministic
  composition.

The Daytona path boots in order: validate `require_daytona_settings`
(API key env, snapshot, LLM credentials, database URL) → build the async
engine → `ensure_database_compatible` (fail closed unless at Alembic head) →
`DaytonaRuntimeResources` (one process-scoped `AsyncDaytona`, provisioning,
lifecycle, session manager bounded by `max_active_daytona_leases`) →
mounted-workspace `DaytonaWorkspaceGateway` + `DaytonaWorkspaceVolumeGateway`
→ attachment lifecycle and artifact reader → `build_run_preparation` →
SQL Run state store, session catalog, and the P23 `SqlAlchemyMemoryPromotionOutbox`
→ `_reconcile_daytona_settling` (stale-claim fencing inside a 75 s startup
budget) → outbox `reclaim_stale` + `summary` (DB-only) → publish inventory.

Two tracked background tasks are deliberately off the readiness path:
`fleet-daytona-orphan-cleanup` (ephemeral-sandbox orphan byte sweep, 60 s
timeout) and `fleet-memory-outbox-reconcile` (P23 delivery sweeps every 60 s).
`validate_complete()` is the last gate before `composition_ready` flips true;
any partial init runs disposal (resources, gateway, engine, orphan/outbox
tasks canceled) and raises `CompositionError` or the original cause.

```mermaid
graph TD
  App[create_app shell + Skill catalog] --> Settings[load_runtime_settings]
  Settings --> DB["ensure_database_compatible (Alembic head)"]
  DB --> Res[DaytonaRuntimeResources]
  Res --> Gw[Workspace gateways]
  Res --> Prep[build_run_preparation]
  Gw --> Lifecycle[RunLifecycleService + outbox]
  Prep --> Lifecycle
  Lifecycle --> Recover[reconcile_settling + fence]
  Recover --> Inventory[RuntimeInventory]
  Inventory --> Validate[validate_complete]
  Validate --> State["app.state.runtime_inventory, composition_ready=True"]
```

Testing composition substitutes deterministic doubles keyword-only:
`TestingRunEnvironmentProvider`/`TestingInterpreter`/`TestingRunSink` replace
the Daytona interpreter and sinks, `TestingCapabilityPreparer` builds file/URL
hosts over an in-memory URL store with a cache-only fetcher, `TestingRLMFactory`
returns a `_TestingRLM` that echoes the request through any selected
Signature's output fields, and `HostVolumeMirror` +
`OfflineHostVolumeGateway` emulate the Workspace Volume under the local
`data_root`.

## Entry points for modification

- New provider runtime: add a sibling to `daytona.py` that returns a complete
  `RuntimeInventory`; the shipped policy currently exposes only `daytona`, so
  extend [Configuration](systems--configuration) first.
- New required service: extend `RuntimeInventory` and `_REQUIRED_ROUTE_FIELDS`,
  then wire it in `common.py` or `daytona.py`.
- Startup budget or fencing: `daytona.py` constants
  (`_STARTUP_CLEANUP_RECOVERY_BUDGET_SECONDS`, orphan/queue timeouts).
- Test doubles: `testing.py` (`_TestingRLM`, `TestingCapabilityPreparer`).

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/composition/inventory.py` | Graph, validation gate, lifespan publish helpers |
| `src/fleet_rlm/composition/daytona.py` | Daytona wiring, startup recovery, orphan/outbox tasks, dispose |
| `src/fleet_rlm/composition/common.py` | Local storage adapters, RLM options, shared local inventory |
| `src/fleet_rlm/composition/testing.py` | Private deterministic test composition |
| `src/fleet_rlm/app.py` | Shell creation and lifespan dispatch |

See [Persistence](systems--persistence) for the stores it builds and
[api/policy-and-settings](api--policy-and-settings) for the routes that
consume the installed inventory.
