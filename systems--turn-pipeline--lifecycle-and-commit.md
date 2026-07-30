# Lifecycle and commit

`TurnLifecycleService` in `src/fleet_rlm/chat/turn_lifecycle.py` owns the caller-facing lifecycle and the successful commit policy: validation, Artifact publication, the private result snapshot, and the atomic Turn state transition. Everything it does is expressed as typed claim commands against the shared `transition_claim()` operation, so the in-memory and SQL stores behave identically.

## Purpose

`finish()` is the only path that can turn an executed Turn into durable Session history. Its contract:

- On success: validate Artifact candidates, publish them, build the `CommittedTurn`, commit atomically, then reconcile the result snapshot.
- On failure: rollback every written byte (artifacts, snapshot, staging) and settle the claim with a typed failure code.
- A failed commit advances no Session history and publishes no Artifact.

## Key abstractions

| Type | Role |
| --- | --- |
| `BeginTurn` | Intent to claim or replay (access, input, idempotency key, proposed run id) |
| `ExecuteTurn` | Claimed Run carrying history, cancellation probe, claim token, and `RunAuthority` |
| `ReplayTurn` | Idempotent replay of an existing `CommittedTurn` |
| `TurnFailure` | Terminal status + `FailureCode` + public message + usage |
| `CommittedTurnReceipt` / `FailedRunReceipt` | The only outcomes of a finalized Turn |
| `TurnLifecycle` (Protocol) | The 7-method surface (`begin`, `finish`, `request_cancel`, `heartbeat`, `settle`, `revoke_claim`, `complete_settling`) |
| `_TurnStateStore` (Protocol) | Store surface: `begin`, `commit`, `transition_claim`, `request_cancel` |

## Error taxonomy

Lifecycle errors are closed to a small set, all subclasses of `TurnLifecycleError`: `TurnNotFoundError`, `TurnInProgressError`, `TurnIdempotencyMismatchError`, `TurnValidationError`, `TurnStateError`, `TurnIntegrityError`, `TurnLifecycleUnavailableError`. Failure codes (shared with `src/fleet_rlm/chat/turn_claim.py`) are `preparation_failed`, `execution_failed`, `commit_failed`, `cancelled`, `timeout`, and `stale_claim`. `failure_code_for_terminal_status()` maps terminal statuses to codes; `execution_failed` is the default for `failed`.

## How finish() works

```mermaid
flowchart TD
    F[finish turn resolution] --> A{authority revoked?}
    A -->|yes| U[TurnLifecycleUnavailableError]
    A -->|no| R{resolution type}
    R -->|TurnFailure| FC[FailClaim]
    R -->|failed RLMOutcome| RB[rollback staged candidates] --> FC
    R -->|successful outcome| V[ArtifactPromotion.validate]
    V --> RD[read candidates concurrently + sha256/size integrity]
    RD --> PB[publish artifacts sequentially]
    PB --> BT[commit_success builds CommittedTurn]
    BT --> SN[start result snapshot write task, overlaps commit]
    SN --> CM[store.commit shielded against cancellation]
    CM -->|error| RB2[rollback snapshot + written artifacts + staging] --> FCS[FailClaim commit_failed]
    CM -->|receipt| RS[reconcile snapshot post-commit, best-effort]
    RS --> SS[settle staging removals]
    SS --> REC[CommittedTurnReceipt]
```

Detail points:

- Candidate reads run concurrently, but integrity validation (byte size plus lowercase `sha256`) is sequential and ordered, so the first bad candidate fails fast with `TurnIntegrityError`.
- Candidates without an artifact sink raise `TurnValidationError`; this is how Deno (no durable artifact sink) is protected from artifact claims.
- The result snapshot write (`src/fleet_rlm/result_snapshot.py`) starts before the database commit so the volume round-trip overlaps the transaction. The snapshot is a read cache never referenced by committed state: post-commit failures are logged and removed best-effort, and never roll back a committed Turn (`_reconcile_snapshot_after_commit`). Only Daytona provides a snapshot sink.
- All owned side effects (reads, writes, removals, commit) pass through `_settle_owned()`, which shields the awaitable and waits through repeated caller cancellation, converting cancellation requests into `asyncio.CancelledError` only after the side effect finishes.

## Failure settlement

The service translates lifecycle intent into claim commands and returns `FailedRunReceipt` for all of them:

| Method | Command | Meaning |
| --- | --- | --- |
| `finish(..., TurnFailure)` | `FailClaim` | Final terminal failure in one step |
| `settle()` | `BeginSettlement` | Revoke commit authority, retain the claim for owned cleanup |
| `revoke_claim()` | `RevokeClaim` | Idempotently classify a Run whose claim authority was lost (`stale_claim`) |
| `complete_settling()` | `CompleteSettlement` | Release the retained claim only after cleanup finished |
| `heartbeat()` | `HeartbeatClaim` | Refresh liveness; allowed only in `running`/`settling` |

Each transition is wrapped in a fail-soft `Turn.claim_transition` MLflow span. A transition that returns no receipt raises `TurnStateError`, which the coordinator's heartbeat treats as immediate claim loss.

Staging cleanup after a successful commit (`_settle_staging`) prefers the `TurnCleanupSupervisor` when available and falls back to inline removal when cleanup capacity is unavailable.

## Integration points

- Stores: `begin`, `commit`, `transition_claim`, and `request_cancel` are implemented in `src/fleet_rlm/persistence/repositories/turns.py` for both store kinds (see [Persistence](systems--persistence)); the claim policy itself lives in `src/fleet_rlm/chat/turn_claim.py`.
- Artifacts: `ArtifactPromotion` and `RunArtifactSink` come from `src/fleet_rlm/artifacts/promotion.py`; the sinks are supplied by the prepared Run environment.
- Committed shape: `commit_success()` in `src/fleet_rlm/chat/turn_detail_policy.py` pairs tool starts/terminals, appends `ArtifactPart`, `UsagePart`, optional `StructuredResultPart`, and the final `TextPart`, and stamps `schema_version=1` plus the current trace id.

## Entry points for modification

- Change commit ordering or rollback behavior: `finish()` and the `_rollback`/`_settle_owned` helpers in `src/fleet_rlm/chat/turn_lifecycle.py`.
- Change which executions are committable: `commit_success()` and its handlers in `src/fleet_rlm/chat/turn_detail_policy.py`.
- Add a lifecycle command: extend `ClaimCommand` in `src/fleet_rlm/chat/turn_claim.py` and the `_TurnStateStore` protocol plus both stores.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/turn_lifecycle.py` | Service, receipts, commit and rollback policy |
| `src/fleet_rlm/chat/turn_claim.py` | Pure transition decisions and failure codes |
| `src/fleet_rlm/chat/turn_detail_policy.py` | Outcome -> `CommittedTurn` normalization |
| `src/fleet_rlm/persistence/repositories/turns.py` | Store implementations of `transition_claim` |
| `src/fleet_rlm/result_snapshot.py` | Private commit-gated `result.json` derivative |

## Related pages

- [Turn pipeline](systems--turn-pipeline), claim state machine and package map
- [Coordination](systems--turn-pipeline--coordination), how receipts become terminal events
- [Preparation](systems--turn-pipeline--preparation), where artifact and snapshot sinks come from
- [Persistence](systems--persistence), the SQL claim store
