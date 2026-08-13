# Fleet RLM systems
Active contributors: Zachary BENSALEM


## Purpose

The backend in `src/fleet_rlm/` is one FastAPI process split into cooperating systems. Each system owns one slice of the Turn lifecycle or durable state, and each has a page below that covers its files, key abstractions, internal flow, and where to change it. The [Turn pipeline](turn-pipeline/index.md) is the largest system and is split into four pages so each stage can be read on its own.

System pages:

- [Turn pipeline](turn-pipeline/index.md): request to cleanup for one Turn: claim, prepare, execute, settle. Sub-pages: [coordination](turn-pipeline/coordination.md), [preparation](turn-pipeline/preparation.md), [lifecycle and commit](turn-pipeline/lifecycle-and-commit.md).
- [RLM runtime](rlm-runtime/index.md): the DSPy contract: fresh native `dspy.RLM` per Turn, signatures, the runner, typed events, recursive calls.
- [Daytona runtime](daytona-runtime/index.md): sandbox provisioning, interpreter leases, the workspace volume gateway, and the DSPy sync bridge.
- [Sessions and history](systems--sessions-history): session catalog, committed turns, the history tools, and the replay source.
- [Artifacts](systems--artifacts): candidate validation, promotion, and durable UUID-unique storage.
- [Files and workspace](systems--files-workspace): attachment lifecycle, the session workspace, and the file/edit tools.
- [Workspace memory](systems--workspace-memory): the `memory/MEMORIES.md` log, memory tools, and the per-Turn digest.
- [Skills](systems--skills): the bundled catalog, exact-selection resolution, and progressive loading.
- [Persistence](systems--persistence): SQLAlchemy models, Alembic ownership, and the repository facades behind one `transition_claim()` policy.
- [Composition](systems--composition): runtime inventory wiring for the Daytona and private-test lanes.
- [Configuration](systems--configuration): `config/fleet.toml` policy and profiles.
- [Observability](systems--observability): MLflow tracing and failure diagnostics.
- [Optimization](systems--optimization): the offline GEPA signature-optimization lane.

Related feature pages: [Turn execution](features--turn-execution) and [Idempotency and cancellation](features--idempotency-cancellation) describe the operator-visible contract these systems implement.

## Directory layout

```text
src/fleet_rlm/
  chat/                # Turn pipeline: coordinator, lifecycle, execution, preparation, claims
  rlm/                 # DSPy contract, runner, events, recursive executor
  daytona/             # exclusive Daytona SDK boundary, leases, volume gateway
  sessions/            # Session/Turn domain, committed history, assistant parts
  artifacts/           # candidate validation and publication
  files/               # attachments, workspace tools, memory
  skills/              # bundled catalog and selection resolution
  persistence/         # models, repositories, Run state stores
  api/                 # routes, schemas, SSE projection
  observability/       # MLflow tracing, failure diagnostics
  composition/         # runtime wiring (daytona, testing)
  optimization/        # offline signature-optimization lane
tools/fleet-tui/       # pi-tui terminal client consuming the SSE contract
config/fleet.toml      # runtime policy and profiles
```

## Key abstractions

| System | Entry file | One-line description |
| --- | --- | --- |
| Turn pipeline | `src/fleet_rlm/chat/turn_coordinator.py` | Orchestrates claim, prepare, execute, settle, and cleanup for one Turn |
| RLM runtime | `src/fleet_rlm/rlm/runner.py` | Executes one fresh `dspy.RLM` and streams typed observations |
| Daytona runtime | `src/fleet_rlm/daytona/run_environment.py` | Acquires interpreter leases and mounts the workspace volume per Run |
| Sessions | `src/fleet_rlm/sessions/session_catalog.py` | Owns Session lifecycle and committed history |
| Artifacts | `src/fleet_rlm/artifacts/promotion.py` | Validates and promotes private Artifact Candidates |
| Files | `src/fleet_rlm/files/lifecycle.py` | Attachment upload, authorization, integrity, and Run staging |
| Workspace memory | `src/fleet_rlm/files/memory_models.py` | Durable `memory/MEMORIES.md` log and digest injection |
| Skills | `src/fleet_rlm/skills/catalog.py` | Static in-memory bundled Skill catalog and resolution |
| Persistence | `src/fleet_rlm/persistence/repositories/turns.py` | In-memory and SQL Run state stores sharing one claim policy |
| Composition | `src/fleet_rlm/composition/daytona.py` | Builds and installs the complete runtime inventory |
| Configuration | `src/fleet_rlm/config.py` | Strict TOML policy and profile resolution |
| Observability | `src/fleet_rlm/observability/turn_tracing.py` | Fail-soft Turn tracing that never changes outcomes |
| Optimization | `src/fleet_rlm/optimization/` | Offline GEPA signature optimization for the routing benchmarks |

## How it works

```mermaid
graph TD
    COMP[Composition<br/>src/fleet_rlm/composition] --> API[API routes<br/>src/fleet_rlm/api/routes]
    API --> TC[TurnCoordinator<br/>src/fleet_rlm/chat/turn_coordinator.py]
    TC --> RL[RunLifecycle<br/>src/fleet_rlm/chat/run_lifecycle.py]
    TC --> PREP[DefaultRunPreparer<br/>src/fleet_rlm/chat/run_preparation.py]
    TC --> RUN[RLMRunner<br/>src/fleet_rlm/rlm/runner.py]
    RUN --> DSPY[dspy.RLM 3.3.x]
    PREP --> DAY[Daytona runtime<br/>src/fleet_rlm/daytona]
    RUN --> DAY
    RL --> PERSIST[Persistence<br/>src/fleet_rlm/persistence]
    RL --> ART[Artifacts<br/>src/fleet_rlm/artifacts]
    PREP --> SKILL[Skills<br/>src/fleet_rlm/skills]
    PREP --> FILES[Files and workspace<br/>src/fleet_rlm/files]
    TC --> SSE[SSE projection<br/>src/fleet_rlm/api/sse.py]
    OBS[Observability<br/>src/fleet_rlm/observability] --> TC
```

The composition installs one inventory at startup. Routes retrieve composed modules through aliases in `src/fleet_rlm/api/dependencies.py`. The Turn pipeline drives every other system during a Turn; the RLM runtime and Daytona runtime provide execution, persistence provides durable state, and SSE projects the result to the pi-tui client.

## Integration points

- Routes depend on `TurnCoordinator`, `RunLifecycle`, `AttachmentLifecycle`, and the rest through `src/fleet_rlm/api/dependencies.py`; they never construct stores or clients.
- `src/fleet_rlm/composition/daytona.py` wires the production inventory; `src/fleet_rlm/composition/testing.py` injects the private deterministic composition used by tests.
- The pipeline emits transport-neutral RuntimeEvents (`src/fleet_rlm/rlm/events.py`); only `src/fleet_rlm/api/sse.py` projects the public AI SDK UI v1 stream.
- Domain repository interfaces are implemented by SQL and in-memory adapters behind the same facade (`src/fleet_rlm/persistence/repositories/turns.py`).

## Entry points for modification

- Add a new system: follow the composition pattern, expose aliases in `src/fleet_rlm/api/dependencies.py`, and document it in this index.
- Change cross-system behavior: the pipeline boundaries in `src/fleet_rlm/chat/` are enforced by `scripts/check_codebase_tree.py`.
- Change the client contract: touch `src/fleet_rlm/api/sse.py` and `src/fleet_rlm/api/ui_stream.py`, then regenerate contracts with `make api-sync`.

## Key source files

| File | Purpose |
| --- | --- |
| `src/fleet_rlm/chat/turn_coordinator.py` | Stream orchestration for the whole pipeline |
| `src/fleet_rlm/api/dependencies.py` | Route-facing aliases into the installed inventory |
| `src/fleet_rlm/composition/daytona.py` | Production composition and startup recovery |
| `src/fleet_rlm/rlm/events.py` | Closed typed RuntimeEvent vocabulary |
| `src/fleet_rlm/persistence/repositories/turns.py` | The two Run state store facades |
