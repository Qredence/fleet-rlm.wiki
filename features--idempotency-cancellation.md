# Idempotency and cancellation

Active contributors: Zachary BENSALEM, Zochory

## Purpose

Turns are long-running and streamed, so clients must be able to retry safely
and stop work durably. Fleet RLM gives every turn creation an idempotency
contract and every run a durable cancellation resource. The state-machine
detail lives in [systems/turn-pipeline](../systems/turn-pipeline/) and
[primitives/runs-and-claims](primitives--runs-and-claims).

## How it works

### Idempotent turn creation

`POST /api/sessions/{session_id}/turns` requires an `Idempotency-Key` header
(1–128 characters; missing keys are rejected with 422) in
`src/fleet_rlm/api/routes/turns.py`. The key travels on the
`OpenTurnCommand` into `RunLifecycle.begin()`, where the Run store decides:

- **Replay.** A run claimed with the same key on the same session returns
  the existing claim instead of starting a second run.
- **Mismatch.** Same key but different input fails closed with
  `RunIdempotencyMismatchError`, projected as the closed message
  "Idempotency key input mismatch".
- **Atomic claim.** A new key claims exactly one Run row. The in-memory and
  SQL stores share one pure transition policy, `transition_claim` /
  `decide_claim_transition` in `src/fleet_rlm/chat/run_claim.py`, covering
  fail, settle, revoke, complete, and heartbeat decisions. Both stores
  therefore agree on legal transitions such as "a committed Run cannot be
  failed".

### Heartbeats and stale detection

A claimed run is rented, not owned forever. While a run is `running` or
`settling`, the owner heartbeats the claim (`HeartbeatClaim`); the runtime
heartbeat cadence comes from `run_heartbeat_seconds` (default 10) in
`src/fleet_rlm/config.py`. If a host dies holding a claim, startup ownership
recovery in `src/fleet_rlm/persistence/repositories/run_liveness.py` loads
bounded batches of nonterminal claims with a live owner and revokes them.
Revocation maps to the `stale_claim` failure code through `RevokeClaim` in
`src/fleet_rlm/chat/run_claim.py`, settling the run as failed with the
public message "Turn failed" rather than leaving it stuck.

### Durable cancellation

Clients cancel with `PUT /api/runs/{run_id}/cancellation`
(`src/fleet_rlm/api/routes/runs.py`). The call is durable, recorded as a
`cancel_requested_at` timestamp on the Run row under a `FOR UPDATE` lock in
`_mark_cancel_requested` (`run_liveness.py`), and scoped to the caller's
user and workspace. The response is one of three states:

| State | Meaning |
| --- | --- |
| `requested` | The run was `running`; the cancel mark is now persisted. |
| `already_requested` | Cancellation was already marked; the call is idempotent. |
| `already_terminal` | The run finished, failed, or timed out; nothing to cancel. |

Unknown run ids return 404 (`run_not_found`) without revealing whether the
run exists in another workspace.

### Settlement semantics

Side effects are shielded through repeated caller cancellation:
`_settle_owned` in `src/fleet_rlm/chat/run_lifecycle.py` waits for owned
tasks (snapshot writes, artifact byte writes, commit) even when the HTTP
connection is cancelled. A commit cancelled after it landed leaves the turn
committed and logs a warning; writes interrupted mid-flight roll back in
reverse order. Client disconnects never strand a claim because the
`RunOwnership` handle in `src/fleet_rlm/chat/run_runtime_owner.py` adopts
and settles the pending open task.

## Integration points

- [Turn execution](features--turn-execution) for the full turn narrative and the
  SSE prelude/abort frames.
- [systems/persistence](systems--persistence) for the Run, claim, and
  liveness repositories.
- `docs/reference/http-api.md` and `openapi.yaml` for the wire contract.

## Key source files

| Path | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/turns.py` | `Idempotency-Key` requirement and closed error projection |
| `src/fleet_rlm/api/routes/runs.py` | `PUT /api/runs/{run_id}/cancellation` |
| `src/fleet_rlm/chat/run_claim.py` | Pure claim transition policy shared by both Run stores |
| `src/fleet_rlm/chat/run_lifecycle.py` | Begin, shielded settlement, rollback on interruption |
| `src/fleet_rlm/persistence/repositories/run_liveness.py` | Cancel marking, fencing, startup stale-claim recovery |
