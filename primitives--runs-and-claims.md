# Runs and claims

A Run is one execution authority for a Turn: it owns the sandbox work, the streamed evidence, and the right to commit. A durable Claim state machine keeps that authority exclusive, recoverable after crashes, and cancellable from the API.

## Run

`RunRow` (table `fleet_runs`) in `src/fleet_rlm/persistence/models.py` is the durable record. It binds a Session, an idempotency key, the SHA-256 `input_fingerprint` of the exact [TurnInput](primitives--sessions-and-turns), the base and commit checkpoint versions, claim ownership fields (`claim_owner`, `claim_heartbeat_at`), and terminal metadata (`failure_code`, a sanitized public message, and `terminal_intent`). Database constraints do real work here: a partial unique index allows at most one live idempotency key per Session, another guarantees at most one running or settling Run per Session, and a check constraint enforces the shape of each status (for example, `completed` carries a commit checkpoint and no claim owner).

## Claim state machine

The pure transition policy lives in `decide_claim_transition` in `src/fleet_rlm/chat/turn_claim.py`. Statuses are `running`, `settling`, `completed`, `failed`, `cancelled`, and `timeout`; the last three are terminal. Commands are `FailClaim`, `BeginSettlement`, `RevokeClaim`, `CompleteSettlement`, and `HeartbeatClaim`. The policy performs no I/O; the in-memory and SQL stores (SQLite and Postgres) share one `transition_claim` operation, and `TurnLifecycleService` translates execution outcomes into commands.

```mermaid
stateDiagram-v2
    [*] --> running : BeginTurn / ExecuteTurn
    running --> settling : BeginSettlement (records terminal intent)
    running --> failed : FailClaim
    running --> cancelled : FailClaim
    running --> timeout : FailClaim
    settling --> settling : heartbeat / repeated settlement
    settling --> failed : CompleteSettlement applies recorded intent
    settling --> cancelled : CompleteSettlement applies recorded intent
    settling --> timeout : CompleteSettlement applies recorded intent
    completed --> completed : terminal
```

The settlement band is the key design point. `BeginSettlement` from `running` stores the terminal intent (for example `cancelled` or `timeout` derived from a client cancellation or wall-clock bound) without finalizing; `CompleteSettlement` later applies that recorded intent exactly once. A `RevokeClaim` used after a host crash treats a running claim as `stale_claim`: it moves through settling and completes to `failed` with code `stale_claim`, so a restarted process can wipe out an orphaned execution. Heartbeats are accepted only in `running` and `settling`, which keeps liveness checks honest. A committed Run is immutable: `FailClaim`, `BeginSettlement`, and `RevokeClaim` on `completed` all raise `InvalidClaimTransitionError`.

## Authority, receipts, and cancellation

`RunAuthority` in `src/fleet_rlm/chat/run_authority.py` is the in-process gate: commit and Host-Mediated Tool effects check it, and losing the durable claim revokes it immediately so the stale worker cannot publish anything after the fact. Successful settlement produces a committed receipt and failure settlement produces a failure receipt; clients observe outcomes through SSE terminal frames. Operators cancel a live Turn with `PUT /api/runs/{run_id}/cancellation`, which feeds `cancel_requested_at` and drives the settlement path above.

Idempotent replay is fingerprint-bound: resubmitting the same key with the same input fingerprint replays the stored outcome instead of executing again. See the [Turn pipeline](systems--turn-pipeline) for execution internals and [Persistence](systems--persistence) for the shared store transition.
