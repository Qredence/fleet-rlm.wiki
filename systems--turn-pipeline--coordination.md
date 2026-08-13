# Turn coordination
Active contributors: Zachary BENSALEM


## Purpose

This page covers who orchestrates a Turn after the claim and preparation succeed: the `TurnCoordinator` stream lifecycle, the `RunExecutionDriver` state machine, heartbeat and claim-loss handling, the cancellation path, and the durable claim transitions the persistence stores apply. It is the middle layer between the request route and the domain state.

The pipeline end to end is described in [index.md](systems--turn-pipeline); resource building is in [preparation.md](systems--turn-pipeline--preparation); commit and failure settlement are in [lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit).

## Directory layout

```text
src/fleet_rlm/chat/
  turn_coordinator.py      # open, _replay, _execute, _start_heartbeat, claim-loss cleanup
  run_execution.py         # RunExecutionDriver: drain, settle, cancellation, cleanup handoff
  run_claim.py             # decide_claim_transition: pure policy over ClaimState
  run_authority.py         # RunAuthority.revoke() gates commit and host tool effects
  run_ownership.py         # ClaimHeartbeat, shield_cleanup, stop_heartbeat
  run_cleanup.py           # RunCleanupSupervisor (bounded detached cleanup)
  preparation_attempt.py   # owned preparation wait/cancel/quarantine/settle
src/fleet_rlm/persistence/repositories/
  run_claim_decisions.py   # replay, active-Run rejection, SQL commit fencing
  run_liveness.py          # heartbeat touch, recovery ownership, cancellation marking, tombstones
  run_final_state.py       # commit and settlement transitions
  run_queries.py           # committed receipts, replay, session history
src/fleet_rlm/api/routes/runs.py   # PUT /api/runs/{run_id}/cancellation
```

## Key abstractions

| Type | File | One-line description |
| --- | --- | --- |
| `TurnCoordinator` | `src/fleet_rlm/chat/turn_coordinator.py` | Owns public delivery ordering while domain modules own state |
| `RunExecutionDriver` | `src/fleet_rlm/chat/run_execution.py` | Owns the complete post-preparation execution and settlement protocol |
| `ClaimHeartbeat` | `src/fleet_rlm/chat/run_ownership.py` | Heartbeat task plus a `lost` event signaling durable claim loss |
| `RunAuthority` | `src/fleet_rlm/chat/run_authority.py` | Per-Run flag revoked on claim loss; gates commit and Host-Mediated Tool effects |
| `RunCleanupSupervisor` | `src/fleet_rlm/chat/run_cleanup.py` | Process-owned bounded inventory for detached cleanup jobs |
| `PreparationAttempt` | `src/fleet_rlm/chat/preparation_attempt.py` | Owns the preparation task, cancellation, quarantine, and failure settlement |
| `decide_claim_transition` | `src/fleet_rlm/chat/run_claim.py` | Pure function returning the durable decision for any `ClaimCommand` |
| Run state stores | `src/fleet_rlm/persistence/repositories/turns.py` | Facades applying claim, liveness, and final-state helpers under one lock/transaction |

## How it works

### Claim state machine

`src/fleet_rlm/chat/run_claim.py` defines one pure policy applied identically by the in-memory and SQL stores. `ClaimStatus` is `running`, `settling`, `completed`, `failed`, `cancelled`, or `timeout`. Commands are `FailClaim`, `BeginSettlement`, `RevokeClaim`, `CompleteSettlement`, and `HeartbeatClaim`. Heartbeats are allowed only while the claim is `running` or `settling`.

```mermaid
graph LR
    A[running] -->|FailClaim| F[failed]
    A -->|FailClaim| X[cancelled]
    A -->|FailClaim| T[timeout]
    A -->|BeginSettlement| B[settling]
    A -->|RevokeClaim| B
    B -->|CompleteSettlement| F
    B -->|CompleteSettlement| X
    B -->|CompleteSettlement| T
    A -->|store.commit| C[completed]
```

`BeginSettlement` revokes commit authority while retaining the claim for cleanup; `CompleteSettlement` releases the retained claim only after owned cleanup finished. A racing commit always wins: `RevokeClaim` against a committed Run is a benign no-op logged at INFO (`_revoke_claim` in `src/fleet_rlm/chat/turn_coordinator.py`).

### Heartbeat and claim loss

`_start_heartbeat` in `src/fleet_rlm/chat/turn_coordinator.py` runs task `fleet-turn-heartbeat`. Interval is `max(0.01, lifecycle.heartbeat_seconds)` (10 seconds by default); staleness is `max(interval * 3, stale_after_seconds)` (60 seconds by default). On `RunAlreadyCompletedError` the heartbeat stops: a committed Run released its claim. On `RunLifecycleUnavailableError` or `RunStateError` it revokes `RunAuthority` and sets the `lost` event. Transient persistence errors retry until the authority deadline.

When `lost` is set, `RunExecutionDriver._wait_for_event` races it against the next runner event, and the driver hands ownership to detached cleanup (`_handoff_cleanup_or_drain`), which revokes the claim, fences the Session via `claim_loss_fence` (Daytona's `fence_session`), drains the stream, closes the prepared run, and only then calls `complete_settling`. If the cleanup supervisor is at capacity (8 jobs), cleanup drains inline instead, preserving ownership of recursive workers.

### Execution settlement

`RunExecutionDriver.stream` drains runner events, forbids terminal events from the runner itself, then settles the outcome. Timeout and cancelled outcomes revoke the in-memory authority before durable settlement so detached recursive workers cannot acquire new child runtimes during cleanup. A successful outcome starts the `fleet-turn-finalization` task, waits for it against the claim-loss waiter and the execution deadline, and projects the committed Turn suffix (`artifact.created*`, usage, structured result, text) before the single terminal `run.completed` event.

### Cancellation path

```mermaid
sequenceDiagram
    participant C as Client
    participant R as runs route
    participant L as RunLifecycleService
    participant S as SqlAlchemyRunStateStore
    participant X as RunExecutionDriver

    C->>R: PUT /api/runs/{run_id}/cancellation
    R->>L: request_cancel(access, run_id)
    L->>S: request_cancel(access, run_id)
    S->>S: mark cancel_requested_at (or cancel_requested)
    S-->>L: requested | already_requested | already_terminal
    L-->>R: CancellationResponse(state)
    R-->>C: 200 {run_id, state}
    X->>S: cancellation probe (polls, 2 attempts)
    S-->>X: cancelled
    X->>X: settle cancelled + tombstone, cleanup handoff
```

`PUT /api/runs/{run_id}/cancellation` (`src/fleet_rlm/api/routes/runs.py`) maps `RunNotFoundError` to 404 and returns one of `requested`, `already_requested`, `already_terminal`. The SQL store marks `cancel_requested_at`; the Run's cancellation probe polls the row (2 attempts, 50 ms retry). The executing Turn observes the probe in `DefaultRunPreparer` and `RunExecutionDriver`, settles a `cancelled` failure, persists the closed cancellation tombstone (`StatusPart` + usage + `TextPart("Turn cancelled")` via `commit_cancelled_tombstone` in `src/fleet_rlm/chat/turn_detail_policy.py`), and projects an `abort` chunk.

### Startup recovery

Both stores expose `reconcile_settling(fence, deadline)`. The Daytona composition (`src/fleet_rlm/composition/daytona.py`) reconciles stale `running`/`settling` rows at startup, taking conditional `recovery:{uuid4()}` ownership, fencing each Session through the provider (`fence_session`, 15 s budget per fence, 75 s overall budget), and completing stale-claim transitions with a cancelled tombstone when warranted. Fence failures restore the original owner and record retry metadata.

## Integration points

- The route layer calls `TurnCoordinator.open()` and drains the returned `OpenedTurnStream`; see `src/fleet_rlm/api/routes/turns.py`.
- The store facades (`src/fleet_rlm/persistence/repositories/turns.py`) are the only users of `decide_claim_transition`, applying it under their own lock or transaction.
- `RunCleanupSupervisor` and `claim_loss_fence` are injected by composition and shared with `RunLifecycleService`.
- Liveness helpers write `claim_heartbeat_at` rows only through the facade-owned session (`src/fleet_rlm/persistence/repositories/run_liveness.py`), so a disallowed or foreign claim never touches rows.

## Entry points for modification

- Change heartbeat cadence or claim-loss handling: `src/fleet_rlm/chat/turn_coordinator.py` and `src/fleet_rlm/chat/run_ownership.py`.
- Change settlement or cancellation transitions: `src/fleet_rlm/chat/run_claim.py` (policy) and `src/fleet_rlm/persistence/repositories/run_final_state.py` (application).
- Change recovery or fencing: `src/fleet_rlm/persistence/repositories/run_liveness.py` and the composition's reconcile call.
- Change the cancellation API: `src/fleet_rlm/api/routes/runs.py` and `make api-sync`.

## Key source files

| File | Purpose |
| --- | --- |
| `src/fleet_rlm/chat/turn_coordinator.py` | Open, heartbeat, replay, execute, claim-loss cleanup |
| `src/fleet_rlm/chat/run_execution.py` | Execution state machine and settlement races |
| `src/fleet_rlm/chat/run_claim.py` | Pure claim transition policy |
| `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` | Replay, active-Run, and commit-fencing decisions |
| `src/fleet_rlm/persistence/repositories/run_liveness.py` | Heartbeat, recovery ownership, cancellation, tombstones |
| `src/fleet_rlm/persistence/repositories/run_final_state.py` | Commit and settlement transitions |
| `src/fleet_rlm/api/routes/runs.py` | Cancellation endpoint |
