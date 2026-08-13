# Runs and claims
Active contributors: Zachary BENSALEM


A Run is the execution record behind a Turn: it carries claim ownership, liveness, and final state. A Run Claim is the idempotent acquisition of Run identity for a Turn request. Runs and Claims are separate primitives from the Turn's durable content, which is covered on [Sessions and Turns](primitives--sessions-and-turns).

## Purpose

The Run claim gives a Turn a stable, idempotently acquired identity so a retried `Idempotency-Key` either replays a completed Run or returns the already-claimed in-progress Run. A single pure transition policy in `src/fleet_rlm/chat/run_claim.py` (`decide_claim_transition()` / `transition_claim()`) is applied by both in-memory and SQL stores inside their own lock or transaction boundaries. The same policy drives heartbeats, startup recovery, provider fencing, cancellation marking, and the final commit or settlement.

## Object model

`src/fleet_rlm/chat/run_claim.py` defines the pure policy:

- **ClaimStatus**: `running`, `settling`, `completed`, `failed`, `cancelled`, or `timeout`.
- **ClaimFailure**: a terminal status, a `ClaimFailureCode` (`preparation_failed`, `execution_failed`, `commit_failed`, `cancelled`, `timeout`, `stale_claim`), and a closed `public_message`.
- **ClaimState**: current `status`, optional `failure_code`, and optional terminal `intent`.
- **ClaimCommand**: `FailClaim`, `BeginSettlement`, `RevokeClaim`, `CompleteSettlement`, or `HeartbeatClaim`.
- **ClaimDecision**: the resulting `ClaimTransition` (or `heartbeat_allowed`), decided without I/O.
- **InvalidClaimTransitionError**: raised when an action is invalid for the current durable state (for example failing a committed Run).

The persistence side maps these to ORM rows:

- `src/fleet_rlm/persistence/repositories/run_codec.py`: ORM/domain conversion plus durable JSON for inputs, committed Turns, and claims.
- `src/fleet_rlm/persistence/repositories/run_claim_decisions.py`: idempotency and active-Run fencing decisions shared by both facades.
- `src/fleet_rlm/persistence/repositories/run_liveness.py`: heartbeat, startup recovery, provider fencing, cancellation marking, and tombstone writes.
- `src/fleet_rlm/persistence/repositories/run_final_state.py`: commit and settlement shapes inside the facade-owned transaction.
- `src/fleet_rlm/persistence/repositories/run_queries.py`: replay and history projections.

The lifecycle facade lives in `src/fleet_rlm/chat/run_lifecycle.py` (`ClaimedRun`, `CommittedTurnReceipt`, `FailedRunReceipt`, `RunClaim`, `RunFailure`).

## Where it appears

| System | Appearance |
| --- | --- |
| HTTP routes | `PUT /api/runs/{run_id}/cancellation` in `src/fleet_rlm/api/routes/runs.py`; Turn open in `src/fleet_rlm/api/routes/turns.py`. |
| Turn coordination | `RunLifecycle.begin()` and `finish()` in `src/fleet_rlm/chat/run_lifecycle.py`; stream settlement in `src/fleet_rlm/chat/turn_coordinator.py`. |
| Persistence | In-memory and SQL Run state stores both apply `transition_claim()` under lock/transaction. |
| Recovery | `reconcile_settling` on startup in `src/fleet_rlm/persistence/repositories/run_liveness.py` recovers interrupted Runs. |
| Runtime Events | Claim failures map to closed `RunFailed` terminal events. |

## How the claim state machine flows

```mermaid
stateDiagram-v2
    [*] --> running: claim bound (replay or fresh)
    running --> settling: BeginSettlement
    running --> failed: FailClaim
    settling --> completed: CompleteSettlement
    settling --> failed: FailClaim
    settling --> cancelled: BeginSettlement(intent=cancelled)
    failed --> [*]
    cancelled --> [*]
    completed --> [*]
    running --> timeout: terminal timeout
```

Key invariants: a completed Run can never be failed, settled, or revoked; a fresh claim is rejected when the Session already has an active Run; and a retried idempotency key that does not match the bound input fingerprint raises `RunIdempotencyMismatchError`. Startup recovery revokes stale `running`/`settling` claims owned by a dead host.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/run_claim.py` | Pure transition policy (`transition_claim()`). |
| `src/fleet_rlm/chat/run_lifecycle.py` | Lifecycle facade: claim, commit, cancellation, replay. |
| `src/fleet_rlm/persistence/repositories/run_codec.py` | ORM/domain + durable JSON conversion. |
| `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` | Idempotency and active-Run fencing. |
| `src/fleet_rlm/persistence/repositories/run_liveness.py` | Heartbeat, recovery, cancellation, tombstone. |
| `src/fleet_rlm/persistence/repositories/run_final_state.py` | Commit and settlement transitions. |
| `src/fleet_rlm/persistence/repositories/run_queries.py` | Replay and history projections. |
| `src/fleet_rlm/api/routes/runs.py` | Durable cancellation endpoint. |

See also [Turn pipeline](systems--turn-pipeline) and [Sessions and history](systems--sessions-history) for implementation depth.
