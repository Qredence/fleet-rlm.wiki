# Architecture

Fleet RLM has a transport layer, application lifecycle, provider-neutral domain services, and provider/persistence adapters. [The contribution patterns](how-to-contribute--patterns-and-conventions) describe the rules that keep those layers separate.

## System shape

```mermaid
graph LR
    Client["pi-tui or HTTP client"] --> API["FastAPI routes + SSE"]
    API --> Turn["TurnRuntime"]
    Turn --> Prep["Run preparation"]
    Turn --> RLM["native dspy.RLM"]
    RLM --> Daytona["Daytona interpreter + Sandbox"]
    Turn --> Events["Runtime Events"]
    Events --> API
    Turn --> Commit["RunLifecycle settlement"]
    Commit --> DB["SQLAlchemy / repositories"]
    Commit --> Volume["Workspace Volume"]
    API --> TUI["TUI reducer and presenters"]
```

`src/fleet_rlm/app.py` creates the FastAPI application, installs error/OpenAPI handlers, registers routes, and owns the lifespan. `src/fleet_rlm/composition/live.py` assembles the Daytona runtime graph. `src/fleet_rlm/composition/testing.py` provides a deterministic composition for tests; it is not a public fallback.

## Dependency direction

```text
API transport
    ↓
chat lifecycle and application orchestration
    ↓
provider-neutral domains and runtime contracts
    ↓
Daytona and persistence adapters
```

Routes in `src/fleet_rlm/api/routes/` obtain services through `src/fleet_rlm/api/dependencies.py` and the installed runtime inventory. They do not construct database stores, model clients, Sandboxes, or provider SDK objects. Daytona SDK imports remain inside `src/fleet_rlm/daytona/`.

## Turn lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant T as TurnRuntime
    participant P as RunPreparer
    participant R as RLMRunner
    participant L as RunLifecycle
    participant D as Durable stores

    C->>A: POST Turn + Idempotency-Key
    A-->>C: stream start + preparation status
    A->>T: open(session, input)
    T->>P: claim and acquire resources
    P-->>T: PreparedTurn
    T->>R: execute native RLM
    R-->>A: Runtime Events
    T->>L: finish(result or failure)
    L->>D: validate, promote, commit
    L-->>T: terminal outcome
    T-->>C: finish/abort + [DONE]
```

The stream can start before preparation finishes. Prelude `data-status` chunks keep clients informed but do not become durable history. Once a Run is open, terminal ordering and cleanup belong to `src/fleet_rlm/chat/turn_runtime.py`; the RLM runner does not commit state or emit terminal events.

## State and tenancy

The deterministic User and Workspace scope flows through `TurnAccess` in `src/fleet_rlm/sessions/models.py`. A Session owns ordered committed Turns and a checkpoint version. A Run is an execution attempt with an idempotency key, input fingerprint, claim heartbeat, cancellation state, and terminal outcome. `src/fleet_rlm/persistence/models.py` maps these objects to `fleet_users`, `fleet_workspaces`, `fleet_sessions`, `fleet_turns`, and `fleet_runs`.

State has four intentionally separate homes:

| State | Owner | Durability |
| --- | --- | --- |
| Committed conversation | `src/fleet_rlm/sessions/` | Database and replay |
| Native DSPy `REPLHistory` | `src/fleet_rlm/rlm/` | Fresh per Turn, never persisted by Fleet |
| Resident Session RLM/interpreter state | `src/fleet_rlm/rlm/session_runtime.py` and Daytona | Process/provider lifetime, rotated when incompatible or tainted |
| Workspace files and Memory | `src/fleet_rlm/workspace/` and mounted Volume | Volume-backed, independent from Turn Commit |

Attachments are durable inputs and Artifacts are committed outputs. Their metadata is database-backed while bytes stay behind private storage references and bounded readers.

## RLM and recursion

`src/fleet_rlm/rlm/program.py` constructs the native DSPy program. `src/fleet_rlm/rlm/runtime.py` binds a fresh Turn execution context and event observer. `src/fleet_rlm/rlm/recursion.py` admits bounded child calls. Root execution starts at Fleet depth zero; one native child level runs at depth one. Deeper delegation falls back to the configured Sub LM rather than creating another Sandbox.

DSPy owns native `REPLHistory` and trajectory semantics. Fleet supplies a Turn-local history and bindings, then projects bounded reasoning, code, output, tool, status, and result evidence into `src/fleet_rlm/rlm/events.py`.

## Runtime policy and safety

`config/fleet.toml` is the policy authority. `src/fleet_rlm/config/loader.py` deep-merges defaults with the selected profile and validates the complete result before composition. `src/fleet_rlm/cli/bind_safety.py` rejects non-loopback binds unless the operator explicitly opts in. The settings API exposes non-secret policy metadata only.

The [configuration reference](reference--configuration) covers policy fields. The [security page](security) covers trust boundaries and public-data filtering.
