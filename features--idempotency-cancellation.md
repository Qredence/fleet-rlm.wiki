# Idempotency and cancellation
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Fleet makes streamed Turn creation retryable and Run cancellation durable.
`RunLifecycle` and the persistence stores share a pure claim-transition
policy, while `TurnRuntime` owns heartbeat, claim-loss fencing, and cleanup.

## Idempotent Turn creation

`POST /api/sessions/{session_id}/turns` requires an `Idempotency-Key` in
`src/fleet_rlm/api/routes/turns.py`. `RunLifecycle.begin()` passes the key to
the selected state store:

- a matching committed request returns `CommittedRunReplay`;
- the same key with different input raises
  `RunIdempotencyMismatchError`;
- a new key creates one claimed Run;
- a concurrent live claim for the Session is rejected by the store.

`src/fleet_rlm/chat/run_claim.py` owns the pure `ClaimCommand` transition
policy. The SQL and in-memory stores apply the same decisions, so neither can
fail a committed Run or skip required settlement states.

## Heartbeats and claim loss

`ClaimHeartbeat` in `src/fleet_rlm/chat/run_ownership.py` refreshes a claimed
Run on the runtime policy's ten-second interval. `stale_after_seconds` is
sixty. If the heartbeat loses the durable claim, `TurnRuntime` revokes the
Run-local `RunAuthority`. Later commit and host-mediated tools fail closed.
Startup recovery in `src/fleet_rlm/persistence/repositories/run_liveness.py`
fences and settles non-terminal claims left by a previous process.

## Durable cancellation

Clients call `PUT /api/runs/{run_id}/cancellation` through
`src/fleet_rlm/api/routes/runs.py`. The store records a cancellation request
under the caller's access scope. Repeating the request returns an idempotent
state:

| State | Meaning |
| --- | --- |
| `requested` | Cancellation was persisted for a live Run. |
| `already_requested` | The cancellation mark already existed. |
| `already_terminal` | The Run already settled. |

Unknown Runs return a scoped not-found result.

## Settlement

`shield_cleanup()` and `OwnedEffect` keep commit, provider release, snapshot
writes, and retained cleanup owned when the caller disconnects or is
cancelled. A successful commit wins even if the waiting request is cancelled.
An interrupted pre-commit path rolls back staged artifacts and settles the
claim. `OpenedTurnStream` keeps pending open and close work owned; there is no
separate ownership handle or second execution protocol.

## Integration points

- [Turn execution](features--turn-execution) shows the full request flow.
- [Persistence](systems--persistence) documents stores and recovery.
- [Run ownership and cleanup](systems--turn-pipeline--ownership) documents
  local effects and detached work.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/turns.py` | Idempotency-key validation |
| `src/fleet_rlm/api/routes/runs.py` | Durable cancellation route |
| `src/fleet_rlm/chat/run_claim.py` | Shared pure transition policy |
| `src/fleet_rlm/chat/run_lifecycle.py` | Begin, finish, and settlement |
| `src/fleet_rlm/chat/turn_runtime.py` | Heartbeat, claim-loss, and stream cleanup |
| `src/fleet_rlm/persistence/repositories/run_liveness.py` | Cancel and startup recovery operations |
