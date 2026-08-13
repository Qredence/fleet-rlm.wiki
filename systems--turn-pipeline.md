# Turn pipeline
Active contributors: Zachary BENSALEM


## Purpose

The Turn pipeline executes one user request end to end: claim the Run, prepare a complete execution context, run one fresh native `dspy.RLM` inside a Daytona sandbox, settle the outcome, and commit or fail atomically. The HTTP entry point is `POST /api/sessions/{session_id}/turns` with a required `Idempotency-Key` header (1 to 128 printable, non-whitespace characters, enforced by `OpenTurnCommand` in `src/fleet_rlm/chat/commands.py`). Results stream to the client as AI SDK UI v1 SSE chunks while the backend keeps durable state in SQLAlchemy.

Ownership is split across four objects:

- `TurnCoordinator` owns stream orchestration, terminal ordering, heartbeat coordination, and final cleanup.
- `RunLifecycle` (implemented by `RunLifecycleService`) owns result snapshots, Artifact publication, and the atomic Turn commit or failure settlement.
- `RLMRunner` executes the RLM and owns nothing beyond execution; it never commits or releases resources.
- The Run state stores (`src/fleet_rlm/persistence/repositories/turns.py`) apply pure claim policy through one `transition_claim()` operation and own locks, sessions, and transactions.

A failed commit advances no Session history, publishes no Artifact identity, and still releases every owned resource. See [coordination](systems--turn-pipeline--coordination), [preparation](systems--turn-pipeline--preparation), and [lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit) for the detail.

## Directory layout

```text
src/fleet_rlm/chat/
  turn_coordinator.py       # open/execute/replay, heartbeat, cleanup handoff
  run_lifecycle.py          # RunLifecycle protocol + RunLifecycleService
  run_execution.py          # RunExecutionDriver post-preparation state machine
  run_preparation.py        # DefaultRunPreparer and preparation protocol
  run_claim.py              # pure claim transition policy
  run_authority.py          # per-Run commit/tool authority flag
  run_ownership.py          # heartbeat + owned-cleanup helpers
  run_cleanup.py            # bounded detached cleanup supervisor
  preparation_attempt.py    # owned preparation wait/cancel/settle
  capability_preparation.py # host capability + skill resolution
  session_context.py        # bounded Session manifest
  turn_detail_policy.py     # successful outcome -> CommittedTurn
  post_commit_memory.py     # owned post-commit Memory promotion
src/fleet_rlm/rlm/runner.py          # RLMRunner (execution only)
src/fleet_rlm/api/routes/turns.py    # create_turn HTTP translator
src/fleet_rlm/api/sse.py             # RuntimeEvent -> AI SDK UI v1 chunks
src/fleet_rlm/persistence/repositories/
  turns.py                  # InMemoryRunStateStore / SqlAlchemyRunStateStore
  run_claim_decisions.py    # replay/active-Run/fencing decisions
  run_liveness.py           # heartbeat, recovery, cancellation, tombstones
  run_final_state.py        # commit/settlement transitions
  run_queries.py            # replay/history projections
```

## Key abstractions

| Type | File | One-line description |
| --- | --- | --- |
| `TurnCoordinator` | `src/fleet_rlm/chat/turn_coordinator.py` | Opens claim and preparation before the stream, then drives execution and cleanup |
| `OpenedTurnStream` | `src/fleet_rlm/chat/turn_coordinator.py` | Stream handle whose `aclose()` shields settlement and cleanup |
| `RunLifecycle` | `src/fleet_rlm/chat/run_lifecycle.py` | Protocol for begin, finish, heartbeat, settle, revoke, complete_settling |
| `RunLifecycleService` | `src/fleet_rlm/chat/run_lifecycle.py` | Coordinates validation, Artifact publication, atomic commit, failure settlement |
| `RunExecutionDriver` | `src/fleet_rlm/chat/run_execution.py` | Owns post-preparation execution and settlement protocol |
| `DefaultRunPreparer` | `src/fleet_rlm/chat/run_preparation.py` | Builds exactly one immutable execution context before delivery |
| `RLMRunner` | `src/fleet_rlm/rlm/runner.py` | Executes one fresh `dspy.RLM` and streams observations |
| `AISDKUIProjector` | `src/fleet_rlm/api/sse.py` | Projects RuntimeEvents into validated UI v1 chunks |
| `RunClaim` / `ClaimedRun` | `src/fleet_rlm/chat/run_lifecycle.py` | Request and claimed-run value objects carrying `RunAuthority` |
| `CommittedTurnReceipt` / `FailedRunReceipt` | `src/fleet_rlm/chat/run_lifecycle.py` | Durable settlement outcomes projected as terminal events |

## How it works

```mermaid
sequenceDiagram
    participant C as pi-tui client
    participant R as create_turn route
    participant T as TurnCoordinator
    participant L as RunLifecycle
    participant P as DefaultRunPreparer
    participant X as RLMRunner
    participant S as SSE projector

    C->>R: POST /api/sessions/{id}/turns + Idempotency-Key
    R-->>C: transient data-status prelude (preparation)
    R->>T: open(OpenTurnCommand)
    T->>T: cleanup capacity check, deadline
    T->>L: begin(RunClaim)
    L-->>T: ClaimedRun or CommittedRunReplay
    Note over T: replay path projects committed Turn and stops
    T->>T: start claim heartbeat
    T->>P: prepare(run, deadline)
    P-->>T: PreparedRun
    T->>X: stream(execution)
    X-->>S: RuntimeEvents (reasoning, code, tools, output)
    S-->>C: SSE chunks
    X-->>T: RLMOutcome
    T->>L: finish(outcome, sinks)
    L-->>T: CommittedTurnReceipt
    T-->>C: artifact.created* then exactly one run.completed
    T->>T: cleanup, release lease, complete_settling
```

The route yields a transient `data-status` prelude with `phase=preparation` before `coordinator.open()` resolves, repeating it on each heartbeat so a slow claim or prepare does not look like a dead stream. Malformed request bodies fail as HTTP errors before the stream opens. Claim, ownership, and preparation failures after the stream opens project closed `error` + `finish` chunks instead of late HTTP responses; cancellation projects an `abort` chunk.

Idempotency is decided inside `begin()`: a prior Run bound to the same key replays when it is `completed`, raises `RunInProgressError` while it is `running` or `settling`, and raises `RunIdempotencyMismatchError` when the input fingerprint differs. One active Run per Session is enforced by `_reject_active_run` in `src/fleet_rlm/persistence/repositories/run_claim_decisions.py`.

## Integration points

- Route wiring: `create_turn` in `src/fleet_rlm/api/routes/turns.py` resolves `TurnCoordinator` through `TurnCoordinatorDep` (`src/fleet_rlm/api/dependencies.py`).
- Composition: `src/fleet_rlm/composition/daytona.py` builds `TurnCoordinator` with the production `RunLifecycleService`, `DefaultRunPreparer`, and `RLMRunner`; `src/fleet_rlm/composition/testing.py` injects the private deterministic lane.
- Artifacts and snapshots: `RunLifecycle.finish()` publishes through `RunArtifactSink` and `ResultSnapshotSink` supplied by the prepared environment.
- Persistence: `RunLifecycleService` delegates to the Run state store facade, which applies the claim policy from `src/fleet_rlm/chat/run_claim.py`.
- The public contract is the SSE stream; `src/fleet_rlm/api/sse.py` owns the only projection of RuntimeEvents.

## Entry points for modification

- Change delivery ordering: `src/fleet_rlm/chat/turn_coordinator.py`.
- Change settlement semantics: `src/fleet_rlm/chat/run_lifecycle.py` and the store facades in `src/fleet_rlm/persistence/repositories/turns.py`.
- Change the execution state machine: `src/fleet_rlm/chat/run_execution.py`.
- Change preparation: `src/fleet_rlm/chat/run_preparation.py` and the environment providers.
- Change the HTTP surface: `src/fleet_rlm/api/routes/turns.py`, then regenerate contracts with `make api-sync`.

## Key source files

| File | Purpose |
| --- | --- |
| `src/fleet_rlm/chat/turn_coordinator.py` | Open, replay, execute, and cleanup orchestration |
| `src/fleet_rlm/chat/run_lifecycle.py` | Lifecycle protocol, service, receipts, and failure types |
| `src/fleet_rlm/chat/run_execution.py` | Post-preparation execution and settlement driver |
| `src/fleet_rlm/chat/run_claim.py` | Pure claim transition policy shared by both stores |
| `src/fleet_rlm/api/routes/turns.py` | HTTP/SSE entry point for Turn creation |
| `src/fleet_rlm/persistence/repositories/turns.py` | In-memory and SQL Run state store facades |
