# Run ownership

Active contributors: Zachary BENSALEM, Zochory

## Purpose

P21 (commit series ending at `feat(chat)` #460) centralized ownership and settlement of a claimed Run so that exactly one place in the process retains, settles, and releases Run resources. Before P21, open/close logic was spread across the coordinator, the driver, and ad hoc cleanup callbacks. Today five modules form the ownership stack: `src/fleet_rlm/chat/run_runtime_owner.py` owns the lifetime state machine and receipts, `src/fleet_rlm/chat/run_cleanup.py` owns bounded detached cleanup, `src/fleet_rlm/chat/run_ownership.py` owns shared heartbeat and cancellation-shield helpers, `src/fleet_rlm/chat/run_authority.py` owns the local revoke flag that gates commit and host-mediated tool effects, and `src/fleet_rlm/chat/run_claim.py` owns the pure durable claim policy both persistence adapters share.

## Directory layout

```text
src/fleet_rlm/chat/
├── run_runtime_owner.py  # RunOwnership, RunOwnershipState, RunLifetimeReceipt
├── run_cleanup.py        # RunCleanupSupervisor (bounded detached jobs)
├── run_ownership.py      # ClaimHeartbeat, shield_cleanup, stop_heartbeat
├── run_authority.py      # RunAuthority revoke flag
└── run_claim.py          # Pure claim transition policy (I/O free)
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `RunOwnership` | `src/fleet_rlm/chat/run_runtime_owner.py` | Lifetime handle owning open task, prepared stream, one idempotent close |
| `RunOwnershipState` | `src/fleet_rlm/chat/run_runtime_owner.py` | Local states: claimed, preparing, prepared, executing, finalizing, settling, quarantined, released |
| `RunLifetimeReceipt` | `src/fleet_rlm/chat/run_runtime_owner.py` | Internal aggregate terminal proof (never serialized to SSE) |
| `RunCleanupSupervisor` | `src/fleet_rlm/chat/run_cleanup.py` | Retains strong task refs for detached cleanup up to `max_jobs` (default 8) |
| `shield_cleanup` | `src/fleet_rlm/chat/run_ownership.py` | Completes an owned awaitable even under repeated caller cancellation |
| `RunAuthority` | `src/fleet_rlm/chat/run_authority.py` | One-way revoke flag checked by finish and tool effects |
| `decide_claim_transition` | `src/fleet_rlm/chat/run_claim.py` | Pure policy: state + `ClaimCommand` -> `ClaimDecision`, raising on invalid moves |

## How it works

`TurnCoordinator.open_owned()` wraps its existing `_open_impl` factory in `RunOwnership(...).start()`. The owner deliberately contains no FastAPI or DSPy imports: durable SQL authority stays in `src/fleet_rlm/chat/run_lifecycle.py`, execution stays in `src/fleet_rlm/chat/run_execution.py`, and the owner only guarantees each runtime operation is retained and settled exactly once through settlement and cleanup callbacks the factory invokes.

```mermaid
graph LR
    C[CLAIMED] --> P1[PREPARING]
    P1 --> P2[PREPARED]
    P2 --> E[EXECUTING]
    E --> F[FINALIZING]
    C --> S[SETTLING]
    P1 --> S
    P2 --> S
    E --> S
    F --> S
    S --> Q[QUARANTINED]
    S --> R[RELEASED]
    Q --> R
```

Ownership rules enforced by `transition()`:

- Duplicate or off-graph transitions raise `RunOwnershipTransitionError`; there is no silent idempotent transition.
- `aclose()` runs once through a single cancellation-resistant close task (`shield_cleanup`), so concurrent close callers share one receipt.
- An opened-but-never-iterated async generator is primed before close, because an un-primed generator would skip its body and `finally` and leak coordinator cleanup.
- A clean close yields `RELEASED`; any cleanup error yields `QUARANTINED` with the bounded error captured in the receipt. `RunLifetimeReceipt.clean` is the aggregate proof that the durable outcome plus root worker, recursive workers, provider, post-commit effect, and quarantine status all settled cleanly.

`RunCleanupSupervisor` bounds background settlement: `submit()` rejects work when 8 jobs are active or shutdown began, `shutdown()` stops acceptance and drains up to 30 seconds, and every retained task logs (never raises) cleanup failure. Callers that cannot submit fall back to shielded inline cleanup (`_submit_claim_loss_cleanup_or_drain` in `src/fleet_rlm/chat/turn_coordinator.py`).

Claim loss settlement is layered. The heartbeat in `src/fleet_rlm/chat/turn_coordinator.py` revokes `RunAuthority` when refresh fails past the staleness deadline, which fails closed any later commit attempt and host tool effects. The coordinator then revokes the durable claim (`RevokeClaim` in `src/fleet_rlm/chat/run_claim.py`): a running Run moves to `settling` with a `stale_claim` intent so owned cleanup still completes, and `complete_settling()` later writes the terminal row. Revocation against an already-committed Run is a benign no-op because a racing commit always wins.

Startup recovery is the other half of centralization, implemented in `src/fleet_rlm/persistence/repositories/turns.py`. On boot the SQL store loads bounded batches of non-terminal Runs, takes recovery ownership per row in one transaction, fences against provider state, and completes recovery into durable terminal rows, returning a `ReconciliationSummary` (candidates, recovered, deadline behavior). This means a host crash mid-Turn cannot leave a permanently running claim: the same `transition_claim()` policy that settles live failures also settles recovered ones. Recovery and the pure policy are detailed in [SQL repositories and claim policy](systems--persistence); heartbeat/liveness helpers live in `src/fleet_rlm/persistence/repositories/run_liveness.py`.

## Integration points

- Facade usage: `TurnCoordinator.open_owned()` in `src/fleet_rlm/chat/turn_coordinator.py`; see [Coordination](systems--turn-pipeline--coordination).
- Claim commands and receipts: [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit) and [Run and claim domain types](primitives--runs-and-claims).
- Cancellation flow: [Idempotency claims and cancellation](features--idempotency-cancellation).
- Sandbox and interpreter lease release underneath ownership: [Daytona runtime](systems--daytona-runtime).

## Entry points for modification

- New lifetime state or receipt field: `RunOwnershipState`, `_ALLOWED`, and `_close_owned` in `src/fleet_rlm/chat/run_runtime_owner.py` (keep receipts internal; they are never serialized).
- Cleanup capacity or drain behavior: `RunCleanupSupervisor` in `src/fleet_rlm/chat/run_cleanup.py`.
- New durable claim command: add the command and policy branch in `src/fleet_rlm/chat/run_claim.py`, then wire it through `RunLifecycleService` and both state stores.
- Recovery batching or fencing: `_RECOVERY_BATCH_SIZE`, `_load_recovery_candidates`, `_claim_recovery_owner` in `src/fleet_rlm/persistence/repositories/turns.py` and `run_liveness.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/run_runtime_owner.py` | Lifetime state machine and receipts |
| `src/fleet_rlm/chat/run_cleanup.py` | Bounded detached cleanup supervisor |
| `src/fleet_rlm/chat/run_ownership.py` | Heartbeat handle and shield helpers |
| `src/fleet_rlm/chat/run_authority.py` | Local revoke flag |
| `src/fleet_rlm/chat/run_claim.py` | Pure durable claim policy |
| `src/fleet_rlm/persistence/repositories/turns.py` | SQL claim authority and startup recovery |
