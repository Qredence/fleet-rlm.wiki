# Runs and claims
Active contributors: Zachary BENSALEM, Zochory


## Purpose

A Run is one execution attempt for a Turn; a Claim is the durable, fenced
ownership of that Run. This page catalogs the claim vocabulary: the pure
transition policy in `src/fleet_rlm/chat/run_claim.py`, the in-process
authority and cleanup primitives in `src/fleet_rlm/chat/run_authority.py`,
`src/fleet_rlm/chat/run_ownership.py`, and `src/fleet_rlm/runtime/cleanup.py`,
and the persistence-side claim/liveness/final-state helpers under
`src/fleet_rlm/persistence/repositories/`. Runtime flows are documented in
[turn pipeline ownership](systems--turn-pipeline--ownership) and
[idempotency and cancellation](features--idempotency-cancellation).

## Key abstractions

| Type / function | File | Description |
|-----------------|------|-------------|
| `ClaimStatus` | `src/fleet_rlm/chat/run_claim.py` | Closed state space: `running`, `settling`, `completed`, `failed`, `cancelled`, `timeout`. |
| `ClaimFailureCode` | `src/fleet_rlm/chat/run_claim.py` | `preparation_failed`, `execution_failed`, `commit_failed`, `cancelled`, `timeout`, `stale_claim`. |
| `ClaimFailure` / `ClaimState` / `ClaimTransition` | `src/fleet_rlm/chat/run_claim.py` | Immutable failure intent, current durable state, and one decided transition (with optional `next_state` and `finalized` flag). |
| `ClaimCommand` union | `src/fleet_rlm/chat/run_claim.py` | `FailClaim`, `BeginSettlement` (record terminal intent while still running), `RevokeClaim` (recovery steals a stale claim), `CompleteSettlement` (finalize the recorded intent), `HeartbeatClaim`. Each carries adapter-only `usage` metadata the policy ignores. |
| `decide_claim_transition` | `src/fleet_rlm/chat/run_claim.py` | Pure function `ClaimState × ClaimCommand → ClaimDecision`. No I/O. A `completed` Run rejects fail/settle/revoke with `InvalidClaimTransitionError`; heartbeats are allowed only in `running`/`settling`. |
| `RunAuthority` | `src/fleet_rlm/chat/run_authority.py` | Run-local gate with a single `revoke()` flip. Commit and host-mediated tool effects check it; losing the durable claim revokes authority. |
| `ClaimHeartbeat` | `src/fleet_rlm/chat/run_ownership.py` | Owned `asyncio.Task` plus a `lost` event signalling claim loss. |
| `shield_cleanup` / `stop_heartbeat` / `consume_task_exception` | `src/fleet_rlm/chat/run_ownership.py` | Complete owned cleanup even under repeated cancellation; cancel and drain heartbeats; swallow stray task exceptions. |
| `RunCleanupSupervisor` | `src/fleet_rlm/runtime/cleanup.py` | Bounded detached-cleanup inventory (`max_jobs = 8` default) that holds strong task ownership until cleanup really finishes; `RunCleanupUnavailableError` fails closed when full. |

## Vocabulary of the claim protocol

Four concepts recur across the layers and are worth fixing as domain words:

- **Idempotency key.** The `Idempotency-Key` header from
  `POST /api/sessions/{id}/turns` binds to `TurnInput.fingerprint`
  (and its legacy v1 sibling via `acceptable_fingerprints`). A replay of the
  same key with a different fingerprint raises `RunIdempotencyMismatchError`; a
  completed prior run replays instead of re-executing. This decision is grouped
  in `_prior_run_needs_replay` in
  `src/fleet_rlm/persistence/repositories/run_claim_decisions.py`.
- **Heartbeat.** The claim owner refreshes `claim_heartbeat_at` on the SQL row
  only when the policy allows it and the row is provably fenced to this claim
  (`_touch_claim_heartbeat` and `_heartbeat_unavailable` in
  `src/fleet_rlm/persistence/repositories/run_liveness.py`).
- **Recovery ownership.** At startup, nonterminal rows with an owner and a
  heartbeat are claimed by a fresh `recovery:<uuid>` owner inside one
  conditional update (`_claim_recovery_owner`), fenced against the provider, then
  driven to `stale_claim` settlement (`_complete_recovery`).
- **Provider fence.** Before recovery can revoke a claim the reconciler must
  prove the provider sandbox is gone; failure restores the original owner and
  records `provider_fence_failed` in `recovery_metadata_json`
  (`_restore_after_fence_failure`).

## Persistence-side helpers

| Helper | File | Description |
|--------|------|-------------|
| `_validate_sql_claim` | `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` | Complete commit fencing: status is `running`, `claim_owner` matches the claim token, row base checkpoint and session checkpoint equal the claim snapshot. |
| `_claim_recovery_owner` / `_complete_recovery` / `_restore_after_fence_failure` | `src/fleet_rlm/persistence/repositories/run_liveness.py` | Startup recovery ownership and stale-claim settlement with bounded deadlines and batch sizes. |
| `_persist_cancel_tombstone` / `_mark_cancel_requested` | `src/fleet_rlm/persistence/repositories/run_liveness.py` | Cancellation mark state machine and cancelled terminal tombstone rows. |
| Final-state transitions | `src/fleet_rlm/persistence/repositories/run_final_state.py` | Apply `FailClaim` / `BeginSettlement` / `RevokeClaim` / `CompleteSettlement` / `HeartbeatClaim` against facade-owned rows and in-memory slots, committing turns, checkpoints, and artifact refs atomically. |

Both the in-memory and SQL facades share exactly one pure policy through
`transition_claim()`; successful commit and cancellation remain separate paths.

## Integration points

- Commands are produced by `RunLifecycleService` translation (see
  [turn pipeline lifecycle](systems--turn-pipeline--lifecycle-and-commit)).
- Terminal outcomes project into [runtime events](primitives--runtime-events) as
  `run.completed` / `run.failed` / `run.cancelled` / `run.timed_out`.
- SQL row shapes live in `src/fleet_rlm/persistence/models.py` (`RunRow.claim_owner`,
  `claim_heartbeat_at`, `base_checkpoint_version`, `recovery_metadata_json`).

## Entry points for modification

- New claim state or command: extend the Literals in
  `src/fleet_rlm/chat/run_claim.py` first; both facades follow automatically
  because the policy is shared.
- Recovery behavior (batch size, deadlines, fence retry): the helpers in
  `src/fleet_rlm/persistence/repositories/run_liveness.py`.
- Detached-cleanup capacity: `RunCleanupSupervisor(max_jobs=…)` construction.

## Key source files

| File | Role |
|------|------|
| `src/fleet_rlm/chat/run_claim.py` | Pure claim transition policy |
| `src/fleet_rlm/chat/run_authority.py` | Run-local revocable authority |
| `src/fleet_rlm/chat/run_ownership.py` | Heartbeat ownership + shielded cleanup |
| `src/fleet_rlm/runtime/cleanup.py` | Bounded detached cleanup supervisor |
| `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` | Replay/conflict/fencing decisions |
| `src/fleet_rlm/persistence/repositories/run_liveness.py` | Heartbeat, cancel-mark, recovery ownership |
| `src/fleet_rlm/persistence/repositories/run_final_state.py` | Commit/settlement transitions |
