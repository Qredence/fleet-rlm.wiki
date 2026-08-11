# Runtime composition and lifespan
Active contributors: Zachary BENSALEM

Composition turns static application wiring into one complete, typed runtime
graph. Routes never construct engines, model clients, repositories, or Daytona
objects; they retrieve services from the `RuntimeInventory` published by the
FastAPI lifespan.

## Inventory publication

```mermaid
sequenceDiagram
    participant A as FastAPI lifespan
    participant M as MLflowRuntime
    participant C as Composition installer
    participant R as RuntimeInventory
    participant H as HTTP route
    A->>M: start (fail-soft)
    A->>C: build Daytona or injected test graph
    C->>C: validate DB, provider, resources, recovery
    C->>R: install complete inventory
    R-->>H: composition_ready = true
    H->>R: dependency alias lookup
    A->>R: clear readiness
    A->>C: dispose resources and database
    A->>M: flush and close
```

`install_runtime_inventory()` validates all required route-facing services
before setting `app.state.composition_ready = True`. Shutdown first detaches
the inventory and marks the app not ready, then drains cleanup and disposes
provider, Volume, and database resources. A request arriving before readiness
gets the closed `turn_unavailable` response rather than a partial graph.

## Production and private compositions

### Product path: Daytona

`build_daytona_composition()` validates the selected policy, DSPy version,
Daytona credentials and immutable Snapshot, model credentials, database URL,
and managed provider endpoint requirements. It creates one process-scoped
`AsyncDaytona`, SQL repositories, model bundle, Session manager, Volume
gateway, attachment/artifact adapters, and Turn services. Startup also:

- verifies the database is at the Alembic head;
- reconciles stale `running`/`settling` Runs behind bounded provider fencing;
- publishes readiness after the complete graph exists; and
- starts deferred orphan cleanup only after readiness, so a cold cleanup
  Sandbox cannot delay the first request.

### Private test path: deterministic composition

`install_testing_composition()` is not a public runtime profile. It installs
credential-free in-memory or explicit SQLite adapters, a deterministic
`TestingRLMFactory`, cache-only URL behavior, a host Volume mirror, and the
no-provider recovery fence. Tests inject this graph through the app factory;
they do not imply that production can run without Daytona or provider
configuration.

## Inventory contents

| Inventory field | Owned service or resource |
| --- | --- |
| `turn_coordinator` | Turn stream orchestration, heartbeats, terminal ordering, cleanup |
| `run_lifecycle` | Claim transitions, result validation, Artifact promotion, Turn commit |
| `run_preparation` | Attachment staging, bounded context, host capabilities, runtime setup |
| `run_state_store` | SQL or in-memory Run claims, replay, cancellation, recovery |
| `session_catalog` | Owned Session CRUD and committed history |
| `attachment_lifecycle` / `artifact_reader` | Metadata catalogs plus private byte gateways |
| `workspace_volume_gateway` / `workspace_file_service` | Daytona or host-backed workspace operations |
| `run_environment_resources` | Process-scoped Daytona client and Session manager |
| `model_bundle` | Root/Sub DSPy model roles |
| `database` | Async engine/session factory and disposal policy |
| `config_policy` | Loopback-editable non-secret TOML policy |
| `orphan_cleanup_task` | Tracked post-readiness artifact-byte sweep |

The inventory also exposes provider-neutral Protocols for startup recovery:
`SettlingRunStateStore`, `RuntimeSessionManager`, and
`RuntimeProcessResources`. Keeping those seams provider-neutral prevents
`composition/inventory.py` from importing the Daytona SDK and lets tests
substitute deterministic resources.

## Failure and cleanup rules

Partial Daytona initialization is disposed in the exception path. Shutdown
cancels the orphan task, drains `RunCleanupSupervisor` for up to 30 seconds,
disposes process resources, closes the Volume gateway and database, and only
then clears the Daytona interpreter bridge loop. Disposal failures are logged
or propagated according to whether startup is already failing or shutdown is
being finalized.

The MLflow lifecycle is separate: it starts before provider composition and
flushes after composition cleanup. MLflow failure cannot prevent a valid
deterministic or Daytona graph from serving unless the policy has an explicit
trace-location configuration error.

## Source map

| Concern | Full path |
| --- | --- |
| Inventory type, readiness publication | `src/fleet_rlm/composition/inventory.py` |
| Shared local adapters and option projection | `src/fleet_rlm/composition/common.py` |
| Daytona graph and lifecycle | `src/fleet_rlm/composition/daytona.py` |
| Deterministic private graph | `src/fleet_rlm/composition/testing.py` |
| App factory and lifespan caller | `src/fleet_rlm/app.py` |
| Route dependency aliases | `src/fleet_rlm/api/dependencies.py` |
| Composition contracts | `tests/unit/backend/test_live_composition.py` |

See [Backend service](applications--backend-service),
[Persistence](systems--persistence), and [Daytona runtime](daytona-runtime/index.md).
