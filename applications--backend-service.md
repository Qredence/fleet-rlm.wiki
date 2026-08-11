# Backend service
Active contributors: Zachary BENSALEM

The backend is a FastAPI application assembled by
`src/fleet_rlm/app.py`.
`src/fleet_rlm/main.py`
exports the module-level `app = create_app()` used by Uvicorn and the
`[tool.fastapi]` entrypoint in `pyproject.toml`.

## Application factory

`create_app()` performs the static part of assembly:

- rejects retired environment variables;
- resolves `Settings` and configures logging;
- creates the FastAPI instance with the configured name, package version, and
  lifespan;
- installs the closed error handlers and OpenAPI contract;
- includes routers for Turns, Sessions, Attachments, Artifacts, Skills, Runs,
  Settings, workspace files, and the Daytona Volume tree; and
- builds the in-memory bundled Skill catalog.

The factory stores settings, readiness, runtime inventory, and MLflow runtime
objects on `app.state`. It does not construct route-owned repositories,
provider clients, models, or Daytona objects.

## Lifespan and composition

The lifespan starts the MLflow runtime before provider composition and closes it
after composition cleanup. The public profile is currently Daytona. For a
Daytona lifespan, `app.py` validates the required settings, installs the
Daytona composition, yields a ready application, and disposes that composition
on exit.

Private tests may pass `_composition_installer`. That path uses
`_local_db_lifespan()` to create a configured async engine, create SQLite test
tables when appropriate, install the injected inventory, reconcile settling
Runs behind the no-provider recovery fence, and cleanly detach the inventory
and close database resources.

`src/fleet_rlm/composition/inventory.py`
publishes the typed `RuntimeInventory`. It validates all route-facing services
before setting `app.state.composition_ready = True`. Shutdown clears readiness
and detaches the inventory before stopping cleanup supervisors and disposing
resources. A route requested before readiness receives the closed 503
`turn_unavailable` response rather than accessing a partial graph.

```mermaid
sequenceDiagram
    participant U as Uvicorn
    participant A as create_app()
    participant L as FastAPI lifespan
    participant C as Daytona composition
    participant R as Router dependency
    U->>A: import fleet_rlm.main:app
    U->>L: enter lifespan
    L->>C: install complete inventory
    C-->>L: publish ready state
    U->>R: handle HTTP request
    R->>C: retrieve composed service
    U->>L: exit lifespan
    L->>C: clear and dispose resources
```

## Route and dependency boundary

Routes translate HTTP input and output. The aliases in
`src/fleet_rlm/api/dependencies.py`
retrieve services from the ready inventory:

| Dependency alias | Composed service |
| --- | --- |
| `TurnCoordinatorDep` | Turn orchestration and stream settlement |
| `RunLifecycleDep` | Run lifecycle and commit operations |
| `SessionCatalogDep` | Session and committed-history access |
| `AttachmentLifecycleDep` | Attachment staging and ownership |
| `ArtifactReaderDep` | Artifact reads |
| `ConfigPolicyDep` | Non-secret policy editing |
| `WorkspaceFileServiceDep` | Session Workspace and Project file operations |
| `WorkspaceVolumeGatewayDep` | Bounded read-only Volume tree access |
| `SkillCatalogDep` | Static bundled Skill catalog |
| `SettingsDep` | Application settings |
| `LocalScopeDep` | Deterministic local User and Workspace scope |

The route modules under
`src/fleet_rlm/api/routes/`
are HTTP translators. Their router prefixes are `/api/sessions`,
`/api/runs`, `/api/attachments`, `/api/artifacts`, `/api/files`,
`/api/settings`, and `/api/volume`; Skills use tagged routes without a shared
prefix. The settings routes additionally apply
`require_loopback_client`, which rejects forwarding headers and non-loopback
clients. The CLI bind guard is separate: it prevents unauthenticated
non-loopback binds unless the operator explicitly opts in.

## Request path

The Turn endpoint enters through
`src/fleet_rlm/api/routes/turns.py`.
It obtains the coordinator through the dependency boundary. Preparation,
native execution, event collection, settlement, and cleanup remain in the
domain modules rather than the route. Runtime Events remain transport-neutral;
`src/fleet_rlm/api/sse.py`
projects them into the public AI SDK UI stream. Durable replay uses committed
Turn data instead of replaying live wire frames.

## Key source files

| Role | Full repository-root path |
| --- | --- |
| App factory and lifespan | `src/fleet_rlm/app.py` |
| ASGI entrypoint | `src/fleet_rlm/main.py` |
| Dependency aliases and readiness gate | `src/fleet_rlm/api/dependencies.py` |
| Runtime inventory publication | `src/fleet_rlm/composition/inventory.py` |
| Daytona composition | `src/fleet_rlm/composition/daytona.py` |
| Route modules | `src/fleet_rlm/api/routes/` |
| SSE projection | `src/fleet_rlm/api/sse.py` |

See [composition](systems--composition), [API routes](api),
and [Turn execution](features--turn-execution) for the deeper contracts.
