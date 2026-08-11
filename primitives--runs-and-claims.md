# Runs and claims
Active contributors: Zachary BENSALEM

## Purpose

A **Run** is one execution attempt for a Turn. Its claim is the fencing
authority that prevents duplicate workers from committing the same Turn. Run
state covers preparation, execution, cancellation, settlement, and cleanup;
it is not conversation history.

## Key abstractions

| Abstraction | Responsibility |
| --- | --- |
| `RunClaim` | Binds Session, `TurnAccess`, canonical `TurnInput`, idempotency key, and proposed Run identity. |
| `ClaimedRun` | Run-scoped execution lease with bounded history, checkpoint, cancellation probe, and claim authority. |
| `ClaimState` / `ClaimCommand` | Closed pure state machine for running, settling, terminal failure, heartbeat, and completion decisions. |
| `RunLifecycleService` | Coordinates claim begin, candidate validation, commit, failure settlement, cancellation, and cleanup handoff. |
| `CommittedRunReplay` | Idempotent replay of an already committed Run without re-executing the model. |

## Invariants

- A claim is scoped to the deterministic User and Workspace and a specific
  Session; ownership failures are not alternate identities.
- The canonical Turn input fingerprint binds an idempotency key to the exact
  ordered request. A matching committed claim replays; a conflicting active or
  completed claim does not execute again.
- Only `running` or `settling` claims accept heartbeats. A completed Run cannot
  be failed, settled, or revoked.
- Settlement is two-phase when cleanup must retain ownership: the claim first
  becomes `settling`, then reaches its terminal failure state after cleanup.
  Cancellation and timeout are terminal outcomes, not successful answers.
- `RunLifecycle.finish()` validates the successful outcome, promotes private
  Artifact Candidates, and atomically commits the Turn and checkpoint. Any
  commit failure records a closed public failure and publishes no Artifact
  identity.
- The interpreter lease and provider resources remain owned through
  finalization; `TurnCoordinator` releases them only during final cleanup.
  Optional result snapshots and post-commit memory promotion never become the
  replay source.

## Related pages

- [Domain primitives](primitives)
- [Sessions and Turns](primitives--sessions-and-turns)
- [Artifacts and Attachments](primitives--artifacts-and-attachments)
- [Turn pipeline](systems--turn-pipeline)
- [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit)
- [Turn execution](features--turn-execution)
- [Idempotency and cancellation](features--idempotency-cancellation)

## Key source files

| Source | Role |
| --- | --- |
| `src/fleet_rlm/chat/run_lifecycle.py` | Public lifecycle facade, claim ownership, settlement, Artifact promotion, and Turn Commit boundary. |
| `src/fleet_rlm/chat/run_claim.py` | Pure claim transition policy and closed command/status vocabulary. |
| `src/fleet_rlm/chat/turn_coordinator.py` | Stream orchestration, replay, terminal ordering, heartbeat coordination, and cleanup. |
| `src/fleet_rlm/chat/run_preparation.py` | Ordered preparation and rollback before execution. |
| `src/fleet_rlm/persistence/repositories/turns.py` | SQL-backed Run state facade applying atomic claim and final-state operations. |
| `tests/unit/backend/chat/test_run_execution.py` | Run execution, failure, and settlement behavior coverage. |
