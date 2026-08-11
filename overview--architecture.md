# System architecture

Fleet RLM separates HTTP translation, Turn coordination, native DSPy
execution, Daytona resources, durable persistence, and terminal rendering.
The separation keeps live evidence, durable replay, and provider state on
different contracts.

## Component map

```mermaid
graph LR
    TUI["tools/fleet-tui<br/>pi-tui"] -->|HTTP + SSE UI v1| API["src/fleet_rlm/api"]
    API -->|dependency aliases| APP["create_app + lifespan"]
    APP -->|RuntimeInventory| COMP["src/fleet_rlm/composition"]
    API -->|Turn command| COORD["TurnCoordinator"]
    COORD --> PREP["Run preparation"]
    PREP --> RLM["RLMRunner<br/>fresh dspy.RLM"]
    RLM --> DAYTONA["Daytona Sandbox<br/>Interpreter Lease"]
    COORD --> LIFE["RunLifecycle.finish"]
    LIFE --> DB["SQLAlchemy + Alembic"]
    LIFE --> VOL["Workspace Volume<br/>Artifacts + files + memory"]
    RLM --> EVENTS["Runtime Events"]
    EVENTS --> API
    API --> TUI
```

The application shell in `src/fleet_rlm/app.py` installs routers, error
handlers, OpenAPI generation, the immutable bundled Skill catalog, and the
FastAPI lifespan. The lifespan, not module import or route construction, owns
runtime repositories, database engines, model resources, MLflow lifecycle, and
Daytona composition. `src/fleet_rlm/api/dependencies.py` exposes those modules
to route handlers through dependency aliases.

`src/fleet_rlm/composition/inventory.py` defines the route-facing
`RuntimeInventory`. `src/fleet_rlm/composition/daytona.py` installs the
production inventory, while `src/fleet_rlm/composition/testing.py` provides
deterministic private-test wiring. The application has no public fallback
runtime profile.

## Turn lifecycle

```mermaid
sequenceDiagram
    participant Client as pi-tui or HTTP client
    participant API as turns route + SSE
    participant C as TurnCoordinator
    participant P as RunPreparer
    participant R as RLMRunner
    participant L as RunLifecycle
    participant Store as Run state + Volume

    Client->>API: POST turn + Idempotency-Key
    API-->>Client: preparation heartbeat
    API->>C: open Turn
    C->>Store: claim or replay
    alt replay
        Store-->>C: committed Turn
        C-->>API: replay Runtime Events
    else new Run
        C->>P: validate and prepare
        P->>R: execution spec + interpreter
        R-->>API: Runtime Events
        R->>L: immutable outcome
        L->>Store: promote and commit
        Store-->>L: committed Turn
        L-->>C: terminal settlement
        C-->>API: terminal event
    end
    API-->>Client: typed UI chunks + [DONE]
```

`src/fleet_rlm/chat/turn_coordinator.py` owns stream orchestration, heartbeat
coordination, terminal ordering, and final cleanup. It does not own artifact
publication or the atomic database commit. `src/fleet_rlm/chat/run_lifecycle.py`
owns result validation, Artifact Candidate promotion, optional private
`result.json` snapshots, durable Turn creation, and success or failure
settlement. `src/fleet_rlm/chat/run_execution.py` drains execution events and
maps cancellation, timeout, and claim-loss outcomes into lifecycle commands.

## Runtime and durable boundaries

`src/fleet_rlm/rlm/events.py` defines the closed Runtime Event vocabulary.
`src/fleet_rlm/rlm/runner.py` combines callback reasoning, interpreter-bound
code/output, host Tool views, and the final DSPy trajectory. The runner
reconciles corrections so the live stream does not duplicate an observation.

`src/fleet_rlm/api/ui_stream.py` defines the typed public UI chunk union.
`src/fleet_rlm/api/sse.py` validates projected chunks before serialization.
`src/fleet_rlm/sessions/assistant_parts.py` defines the separate durable
Pydantic union used by `src/fleet_rlm/sessions/committed_turn.py`. Durable replay
never treats an SSE frame as the storage schema.

Daytona SDK imports are confined to `src/fleet_rlm/daytona/`. The Daytona
composition creates one process-scoped client and a resource graph. Each Run
gets a fresh Interpreter Lease, while the Workspace Volume preserves files,
Attachments, Artifacts, and Memory across Sandbox replacement. The
`src/fleet_rlm/daytona/workspace_gateway.py` mounts only a validated Workspace
subpath for grouped file operations.

## Source layout

| Path | Ownership |
| --- | --- |
| `src/fleet_rlm/api/` | HTTP routes, local scope, OpenAPI, SSE, UI reload projection |
| `src/fleet_rlm/chat/` | Turn and Run coordination, preparation, execution, commit |
| `src/fleet_rlm/rlm/` | DSPy contract, signatures, runner, events, recursion |
| `src/fleet_rlm/daytona/` | Daytona SDK boundary, Sandboxes, interpreters, Volume gateways |
| `src/fleet_rlm/files/` | Workspace files, Memory values/tools, safe paths |
| `src/fleet_rlm/artifacts/` | Attachment/Artifact lifecycle and readers |
| `src/fleet_rlm/persistence/` | SQLAlchemy models, repositories, claim/liveness helpers |
| `src/fleet_rlm/skills/` | Bundled manifest catalog and progressive loading |
| `src/fleet_rlm/observability/` | MLflow lifecycle, Turn tracing, sanitized diagnostics |
| `tools/fleet-tui/src/` | API client, stream parser, reducer, projection, rendering |

For the developer-facing ownership rules, see [patterns and
conventions](how-to-contribute--patterns-and-conventions). The
[Turn pipeline](systems--turn-pipeline) and [RLM
runtime](systems--rlm-runtime) pages follow the two central backend
paths in more detail.
