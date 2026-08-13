# Lifecycle and commit
Active contributors: Zachary BENSALEM


## Purpose

`RunLifecycle.finish()` turns an execution outcome into durable state. For a successful Run it validates Artifact Candidates, publishes verified bytes, builds the `CommittedTurn`, writes the private result snapshot, and commits the Turn, Run, Checkpoint, and Artifact rows in one atomic transaction. For a failure it settles the claim to a terminal state without advancing Session history. It also runs the bounded post-commit Workspace Memory promotion and hands detached staging cleanup to the cleanup supervisor.

`RunLifecycleService` is the only implementation of the `RunLifecycle` protocol that `TurnCoordinator` and `RunExecutionDriver` call. It translates lifecycle outcomes into typed claim commands and delegates them to the Run state store, which applies the pure policy from `src/fleet_rlm/chat/run_claim.py` under its own lock or transaction. Coordination and the claim transitions are in [coordination.md](systems--turn-pipeline--coordination).

## Directory layout

```text
src/fleet_rlm/chat/
  run_lifecycle.py       # RunLifecycleService: finish(), rollback, promotion, settlement
  turn_detail_policy.py  # commit_success: outcome -> CommittedTurn; cancelled tombstone
  post_commit_memory.py  # OwnedPostCommitMemoryPromotion (2 s bounded wait)
  run_authority.py       # RunAuthority gate checked during finish
  run_ownership.py       # shield_cleanup / settle-owned helpers
  run_cleanup.py         # RunCleanupSupervisor for detached staging removal
src/fleet_rlm/result_snapshot.py          # encode_result_snapshot, ResultSnapshotSink
src/fleet_rlm/artifacts/
  models.py              # ArtifactCandidate, ArtifactRef, ArtifactAccess
  promotion.py           # ArtifactPromotion.validate, PromotedArtifact, RunArtifactSink
src/fleet_rlm/persistence/repositories/
  run_final_state.py     # _commit_sql_run / _commit_memory_run / claim transitions
  run_codec.py           # ORM/domain conversion and durable JSON codecs
  run_queries.py         # committed receipt and replay projections
src/fleet_rlm/sessions/committed_turn.py # CommittedTurn and parts vocabulary
```

## Key abstractions

| Type | File | One-line description |
| --- | --- | --- |
| `RunLifecycleService` | `src/fleet_rlm/chat/run_lifecycle.py` | Coordinates validation, Artifact publication, atomic commit, failure settlement |
| `ArtifactPromotion` | `src/fleet_rlm/artifacts/promotion.py` | Validates one complete candidate batch before durable byte writes |
| `commit_success` | `src/fleet_rlm/chat/turn_detail_policy.py` | Normalizes execution details into the canonical `CommittedTurn` |
| `encode_result_snapshot` | `src/fleet_rlm/result_snapshot.py` | Deterministic UTF-8 JSON snapshot of the typed result |
| `OwnedPostCommitMemoryPromotion` | `src/fleet_rlm/chat/post_commit_memory.py` | Keeps the started promotion task owned until it settles |
| `CommittedTurnReceipt` / `FailedRunReceipt` | `src/fleet_rlm/chat/run_lifecycle.py` | Durable settlement outcomes returned to the stream |
| `RunAuthority` | `src/fleet_rlm/chat/run_authority.py` | Revocation flag checked at each finish stage |

## How it works

```mermaid
graph TD
    A[finish: revoked check] --> B{resolution?}
    B -->|RunFailure| F[FailClaim transition]
    B -->|not succeeded| G[rollback staged candidates + FailClaim]
    B -->|succeeded| C[validate Artifact Candidates]
    C --> D[read candidates: byte_size + sha256]
    D --> E[publish durable bytes]
    E --> H[build CommittedTurn]
    H --> I[encode and overlap result snapshot]
    I --> J[atomic store.commit]
    J --> K[reconcile snapshot after commit]
    K --> M[promote Memory Candidates]
    M --> N[settle staging]
    N --> O[CommittedTurnReceipt]
```

Stages in `finish()` (`src/fleet_rlm/chat/run_lifecycle.py`):

1. Refuse to settle a Run whose `RunAuthority` was revoked (`RunLifecycleUnavailableError`).
2. `RunFailure` resolution becomes a `FailClaim` claim command directly.
3. A non-successful outcome rolls back any staged candidate bytes and settles `FailClaim` with a mapped code (`preparation_failed`, `execution_failed`, `cancelled`, `timeout`, or `commit_failed`).
4. Success path: `ArtifactPromotion.validate` enforces candidate ownership against `ArtifactAccess`, unique IDs and paths, distinct staging and durable paths, `1 <= byte_size <= max_artifact_bytes`, and a 64-hex SHA-256 checksum. Candidates require a `RunArtifactSink`.
5. `_read_candidates` reads staging bytes concurrently (shielding each read) then verifies size and checksum sequentially so the first bad candidate fails fast.
6. `_publish` writes each candidate to its UUID-unique durable path and records `PromotedArtifact` refs.
7. `commit_success` (`src/fleet_rlm/chat/turn_detail_policy.py`) normalizes the execution details into ordered `CommittedPart` entries, appends one `ArtifactPart` per promoted Artifact, a `UsagePart`, an optional `StructuredResultPart` (only when the prediction has more than one output), and the final `TextPart`. `CommittedTurn` has `schema_version=1`.
8. When a `ResultSnapshotSink` exists, `encode_result_snapshot` builds the deterministic `result.json` derivative and the snapshot write starts as a task before the commit so the volume round-trip overlaps the DB transaction.
9. `_settle_owned` runs the store commit through repeated caller cancellation. The SQL commit (`_commit_sql_run` in `src/fleet_rlm/persistence/repositories/run_final_state.py`) locks the RunRow and SessionRow, re-validates claim owner and base Checkpoint, inserts the user and assistant `TurnRow` pair (assistant row id is the run id), inserts `ArtifactRow`s, bumps `session.checkpoint_version`, sets `commit_checkpoint_version`, and clears `claim_owner` and `claim_heartbeat_at`.
10. After a durable commit, `_reconcile_snapshot_after_commit` settles the overlapped snapshot write best-effort: a snapshot failure logs a warning and removes partial bytes but never rolls back the committed Turn, because the snapshot is a read cache the committed state never references.
11. `_promote_memory_candidates_after_commit` runs one optional memory promotion through `OwnedPostCommitMemoryPromotion.promote` with a 2-second deadline, recording `completed`, `deadline_exceeded`, `interrupted`, or `failed` outcomes. A failure or timeout leaves the Turn committed.
12. `_settle_staging` removes staging paths, detached through the cleanup supervisor when capacity is available, inline otherwise.

Any exception mid-way enters the rollback path: it settles an in-flight snapshot write, removes the snapshot path, removes written durable artifacts in reverse, removes staging paths, and returns a `FailClaim` with `commit_failed` and the closed message "Turn could not be committed". If the caller was cancelled during cleanup, the failure re-raises as `CancelledError`. `PreparedRun.aclose()` first awaits `post_commit_memory_promotion.wait_owned()` so promotion work that still needs the Run lease settles before Run resources release.

Terminal events: after a committed receipt the driver projects the durable suffix (`artifact.created*`, usage, structured result, text) from `CommittedTurnEventProjector` in `live_suffix` mode, then emits exactly one `run.completed` with the committed `checkpoint_version`. Failures project a single `run.failed` (closed public message), `run.cancelled` (abort chunk), or `run.timed_out`.

## Integration points

- The store facade `src/fleet_rlm/persistence/repositories/turns.py` applies `finish()` commands; `src/fleet_rlm/persistence/repositories/run_codec.py` owns ORM/domain and durable JSON conversion; `src/fleet_rlm/persistence/repositories/run_queries.py` projects committed receipts and replays.
- `RunArtifactSink` and `ResultSnapshotSink` come from the prepared environment (`src/fleet_rlm/daytona/run_environment.py`).
- The Daytona composition builds `RunLifecycleService` with `max_artifact_bytes`, heartbeat and stale thresholds, and the shared `RunCleanupSupervisor` (`src/fleet_rlm/composition/daytona.py`).
- `ArtifactCreated` events reach the client only after a durable commit, through the SSE projector in `src/fleet_rlm/api/sse.py`.

## Entry points for modification

- Change commit policy or settlement mapping: `src/fleet_rlm/chat/run_lifecycle.py`.
- Change the durable Turn vocabulary: `src/fleet_rlm/chat/turn_detail_policy.py` and `src/fleet_rlm/sessions/committed_turn.py`.
- Change the SQL transaction shape: `src/fleet_rlm/persistence/repositories/run_final_state.py` and `src/fleet_rlm/persistence/repositories/run_codec.py`.
- Change the result snapshot: `src/fleet_rlm/result_snapshot.py`.
- Change post-commit promotion: `src/fleet_rlm/chat/post_commit_memory.py`.

## Key source files

| File | Purpose |
| --- | --- |
| `src/fleet_rlm/chat/run_lifecycle.py` | Successful commit and failure settlement policy |
| `src/fleet_rlm/chat/turn_detail_policy.py` | Outcome to `CommittedTurn` normalization and tombstone |
| `src/fleet_rlm/artifacts/promotion.py` | Candidate validation and promotion policy |
| `src/fleet_rlm/result_snapshot.py` | Private typed-result snapshot encoding |
| `src/fleet_rlm/persistence/repositories/run_final_state.py` | Atomic SQL and in-memory commit transitions |
| `src/fleet_rlm/chat/post_commit_memory.py` | Owned post-commit Memory promotion |
