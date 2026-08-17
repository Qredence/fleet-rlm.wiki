# Lifecycle and commit

Active contributors: Zachary BENSALEM, Zochory

## Purpose

`src/fleet_rlm/chat/run_lifecycle.py` owns the two durable edges of a Run: `begin()` (idempotent replay or atomic claim) and `finish()` (result snapshot, Artifact promotion, atomic Turn commit, or failure settlement). Nothing else commits a Turn. `src/fleet_rlm/chat/turn_detail_policy.py` normalizes a successful outcome into the durable `CommittedTurn`, `src/fleet_rlm/chat/committed_turn_events.py` projects it back into events, and `src/fleet_rlm/chat/post_commit_memory.py` keeps post-commit Memory promotion owned until Run resources release.

## Directory layout

```text
src/fleet_rlm/chat/
├── run_lifecycle.py          # RunLifecycleService, ClaimedRun, receipts, finish policy
├── turn_detail_policy.py     # commit_success() and cancelled tombstone
├── committed_turn_events.py  # CommittedTurnEventProjector (replay / live_suffix)
├── post_commit_memory.py     # OwnedPostCommitMemoryPromotion
└── run_claim.py              # ClaimCommand vocabulary consumed by finish paths
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `RunLifecycleService` | `src/fleet_rlm/chat/run_lifecycle.py` | Coordinates validation, Artifact publication, and atomic Turn state |
| `RunClaim` / `ClaimedRun` | `src/fleet_rlm/chat/run_lifecycle.py` | Claim request and the claimed Run carrying history, deadline, authority |
| `CommittedRunReplay` | `src/fleet_rlm/chat/run_lifecycle.py` | `begin()` result for an idempotent retry of a committed Turn |
| `RunFailure` / `FailedRunReceipt` | `src/fleet_rlm/chat/run_lifecycle.py` | Typed failure input and durable settlement proof |
| `RunSettlement` | `src/fleet_rlm/chat/run_lifecycle.py` | `CommittedTurnReceipt \| FailedRunReceipt` union returned by `finish()` |
| `commit_success` | `src/fleet_rlm/chat/turn_detail_policy.py` | Normalizes `RLMOutcome.execution_details` into ordered `CommittedPart`s |
| `OwnedPostCommitMemoryPromotion` | `src/fleet_rlm/chat/post_commit_memory.py` | Starts promotion once, waits a bounded deadline, stays owned until lease closes |
| `CommittedTurnEventProjector` | `src/fleet_rlm/chat/committed_turn_events.py` | Exhaustive part-to-event projection; raises on semantic loss |

## How it works

`begin()` is a thin pass-through to the state store: the store decides replay vs claim using the `Idempotency-Key`, and a claim returns a `ClaimedRun` whose `checkpoint_version` freezes the history basis for the Turn.

`finish()` handles three cases, in order:

1. **Explicit failure.** A `RunFailure` input goes straight to `transition_claim(FailClaim)` and returns a `FailedRunReceipt`. No artifacts or snapshot are touched.
2. **Failed outcome.** A non-succeeded `RLMOutcome` rolls back candidate staging paths and settles with the matching failure code (`cancelled`, `timeout`, `execution_failed`).
3. **Success.** The staged happy path:

```mermaid
graph TD
    O[RLMOutcome succeeded] --> V["ArtifactPromotion.validate<br/>(access, session, run identity)"]
    V --> R["_read_candidates<br/>concurrent reads, sequential sha256 check"]
    R --> P["_publish to durable paths<br/>reverse-order rollback list kept"]
    P --> C["commit_success -> CommittedTurn"]
    C --> S["encode result snapshot<br/>write overlaps commit as task"]
    C --> M["pin MemoryPromotionIntents<br/>(same durable transaction, P23)"]
    M --> TX["_settle_owned store.commit:<br/>atomic Turn/Run/Checkpoint/Artifact"]
    TX --> REC["_reconcile_snapshot_after_commit"]
    TX --> MEM["_promote_memory_candidates_after_commit<br/>bounded 2 s wait"]
    TX --> ST["_settle_staging: remove candidate paths"]
```

The commit is shielded by `_settle_owned`, which keeps awaiting the store operation even under repeated caller cancellation so a committed Turn can never be half-written from the caller's view. Any exception before the commit reverse-rolls the durable artifact writes, then staging paths, then the snapshot path, and finally settles as `commit_failed`.

Details worth knowing:

- **Result snapshot** is a read cache, never part of committed state; its write starts before the commit to overlap the volume round trip and is reconciled after. Post-commit snapshot failure never rolls back the Turn.
- **Memory promotion intents** (P23) ride the same durable transaction as the Turn commit, making promotion crash-recoverable through the outbox reconciler in `src/fleet_rlm/daytona/memory_outbox_reconcile.py`. Intent-build failure degrades softly: the Turn commits without intents.
- **Outbound promotion** runs after the durable commit with a 2 s bounded wait (`_POST_COMMIT_MEMORY_PROMOTION_TIMEOUT_S`). Deadline, interruption, or failure marks the outbox best-effort and never changes the committed receipt. `PreparedRun.aclose()` waits on `wait_owned()` so a still-running promotion settles before the Run lease releases.
- **Durable failure settlement.** `settle()`, `revoke_claim()`, and `complete_settling()` map to `BeginSettlement`, `RevokeClaim`, and `CompleteSettlement` commands. A stale claim first keeps the Run in `settling` so owned cleanup can finish, then `complete_settling` records the terminal row; see the pure policy in [Run and claim domain types](primitives--runs-and-claims).
- **Cancelled tombstone.** `commit_cancelled_tombstone` in `src/fleet_rlm/chat/turn_detail_policy.py` builds the closed three-part durable record for cancelled Runs (status, usage, constant text) with no evidence parts.

## Integration points

- Store protocol: `_RunStateStore` implemented by SQL in `src/fleet_rlm/persistence/repositories/turns.py` and the private in-memory store; see [SQL repositories and claim policy](systems--persistence).
- Terminal projection of the receipt: `terminal()` in `src/fleet_rlm/chat/run_execution.py`; see [Coordination](systems--turn-pipeline--coordination).
- Artifact promotion models: `src/fleet_rlm/artifacts/promotion.py`; public behavior in [Artifacts publication](features--artifacts-publication).
- Memory candidates feature narrative: [Post-commit memory promotion](features--memory-candidates).

## Entry points for modification

- Changing commit atomicity or ordering inside `finish()`: `_commit path` in `src/fleet_rlm/chat/run_lifecycle.py` (keep the staged stage labels; the failure log uses them).
- Changing durable turn shape: `commit_success` in `src/fleet_rlm/chat/turn_detail_policy.py`; the projector in `src/fleet_rlm/chat/committed_turn_events.py` must accept any new part type or raises `CommittedTurnProjectionError`.
- Changing post-commit memory timing: `_POST_COMMIT_MEMORY_PROMOTION_TIMEOUT_S` in `src/fleet_rlm/chat/run_lifecycle.py` and `promote()` in `src/fleet_rlm/chat/post_commit_memory.py`.
- New claim transition: add a `ClaimCommand` in `src/fleet_rlm/chat/run_claim.py`, a facade method on `RunLifecycleService`, and handling in both state stores.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/run_lifecycle.py` | begin/finish, receipts, promotion, commit rollback |
| `src/fleet_rlm/chat/turn_detail_policy.py` | Outcome to `CommittedTurn` normalization |
| `src/fleet_rlm/chat/post_commit_memory.py` | Owned post-commit promotion effect |
| `src/fleet_rlm/chat/committed_turn_events.py` | Durable to live event projection |
| `src/fleet_rlm/persistence/repositories/turns.py` | SQL claim, commit, and startup recovery |
