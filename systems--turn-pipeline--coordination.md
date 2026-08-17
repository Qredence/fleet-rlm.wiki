# Coordination

Active contributors: Zachary BENSALEM, Zochory

## Purpose

`TurnCoordinator` in `src/fleet_rlm/chat/turn_coordinator.py` is the single public facade for the turn pipeline. It owns delivery ordering: when a heartbeat starts, how replay differs from live execution, how failures settle before headers vs during a stream, and exactly one terminal event per Run. Domain modules keep their own authority (lifecycle owns commit, preparation owns resources, the runner owns DSPy execution); the coordinator composes them without duplicating their state.

## Directory layout

```text
src/fleet_rlm/chat/
├── turn_coordinator.py       # TurnCoordinator, OpenedTurnStream, heartbeat loop
├── run_execution.py          # RunExecutionDriver: post-preparation stream machine
├── preparation_attempt.py    # PreparationAttempt: wait/cancel/quarantine/settle
├── run_ownership.py          # ClaimHeartbeat, shield_cleanup, stop_heartbeat
└── run_runtime_owner.py      # RunOwnership handle behind open_owned()
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `TurnCoordinator` | `src/fleet_rlm/chat/turn_coordinator.py` | Facade composing lifecycle, preparation, runner, projector, cleanup |
| `OpenedTurnStream` | `src/fleet_rlm/chat/turn_coordinator.py` | Prepared stream handle whose `aclose()` shields settlement |
| `RunOwnership` | `src/fleet_rlm/chat/run_runtime_owner.py` | P21 wrapper returned by `open_owned()`; see [Run ownership](systems--turn-pipeline--ownership) |
| `RunExecutionDriver` | `src/fleet_rlm/chat/run_execution.py` | Streams execution events and projects the durable receipt into one terminal |
| `ClaimHeartbeat` | `src/fleet_rlm/chat/run_ownership.py` | Task + `lost` event pair tracking durable claim liveness |
| `PreparationAttempt` | `src/fleet_rlm/chat/preparation_attempt.py` | Owned preparation task with claim-loss waiter and cancel/settle paths |
| `CommittedTurnEventProjector` | `src/fleet_rlm/chat/committed_turn_events.py` | Projects a `CommittedTurn` into replay or live-suffix events |

## How it works

```mermaid
sequenceDiagram
    participant R as Route
    participant C as TurnCoordinator
    participant L as RunLifecycle
    participant A as PreparationAttempt
    participant D as RunExecutionDriver
    participant H as ClaimHeartbeat

    R->>C: open(OpenTurnCommand)
    C->>C: cleanup.require_capacity()
    C->>L: begin(RunClaim) within turn deadline
    alt CommittedRunReplay
        C-->>R: replay stream (project committed turn)
    else ClaimedRun
        C->>H: start heartbeat task
        C->>A: wait() prepare task + heartbeat-loss waiter
        A-->>C: PreparedRun
        C->>D: stream(run, prepared, heartbeat)
        D-->>R: RuntimeEvents then one terminal
        C->>C: shield settlement + cleanup, release leases
    end
```

Key coordination behaviors:

- **Prepare before stream.** `_open_impl()` completes the claim and preparation before any transport sends headers, so preparation failures surface as ordinary errors or settled failures, not mid-stream surprises.
- **Heartbeat.** `_start_heartbeat()` refreshes the durable claim on `heartbeat_seconds`, revokes run authority (`src/fleet_rlm/chat/run_authority.py`) when the lifecycle reports the claim lost or when transient failures exceed `stale_after_seconds`, and stops cleanly when the commit releases the durable claim (`RunAlreadyCompletedError` is benign).
- **Failure and cancel settlement.** Preparation errors route through three `PreparationAttempt` paths: `cancel_and_settle()` for cancellation/timeout, `settle_failure()` for generic exceptions, and `_submit_claim_loss_with_cleanup()` when the durable claim was lost. Each samples claim loss both before and after cancelling so a stale claim is fenced (`claim_loss_fence`) instead of treated as a normal failure.
- **Terminal ordering.** `RunExecutionDriver` emits `artifact.created` events from promotion receipts and exactly one of `run.completed`, `run.cancelled`, `run.failed`, or timeout; `terminal()` in `src/fleet_rlm/chat/run_execution.py` maps receipt failure codes to closed public messages.
- **Committed turn events.** Replay projects the whole `CommittedTurn`; after a live commit the same projector emits only the suffix parts (artifact, usage, structured result, text) so evidence already streamed is not duplicated.

## Integration points

- Consumed by turns routes in `src/fleet_rlm/api/routes/`; the coordinator sees no FastAPI types.
- Lifecycle and receipts: [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit). Claim policy inputs: [Run and claim domain types](primitives--runs-and-claims).
- `RunCleanupSupervisor` (`src/fleet_rlm/chat/run_cleanup.py`) bounds detached cleanup; `require_capacity()` failure maps to `RunLifecycleUnavailableError` before the claim starts.
- MLflow tracing wraps preparation and execution spans via `turn_trace` / `turn_phase_span` in `src/fleet_rlm/observability/turn_tracing.py`.

## Entry points for modification

- New settlement path or cleanup ordering: `TurnCoordinator._open_impl` and `_claim_loss_cleanup` in `src/fleet_rlm/chat/turn_coordinator.py`.
- Heartbeat cadence or classification: `_start_heartbeat` plus `heartbeat_seconds` / `stale_after_seconds` on `RunLifecycleService`.
- Terminal event mapping: `terminal()` in `src/fleet_rlm/chat/run_execution.py` (messages are a closed set; new public failure text must be added there).
- Replay vs live suffix split: `CommittedTurnEventProjector.project` in `src/fleet_rlm/chat/committed_turn_events.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/turn_coordinator.py` | Facade, heartbeat, claim-loss settlement |
| `src/fleet_rlm/chat/run_execution.py` | Execution driver and terminal projection |
| `src/fleet_rlm/chat/preparation_attempt.py` | Owned preparation lifecycle |
| `src/fleet_rlm/chat/run_ownership.py` | Cancellation-shield helpers |
| `src/fleet_rlm/chat/committed_turn_events.py` | Durable turn to event projection |
