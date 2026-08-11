# Run lifecycle and commit
Active contributors: Zachary BENSALEM

`RunLifecycleService` owns the durable state transition for one Run. It
translates claim commands into the shared persistence policy, validates
successful outcomes, promotes Artifact Candidates, writes the optional private
result snapshot, and performs the atomic Turn Commit. It does not own stream
ordering, heartbeat task lifetime, or provider cleanup.

Source of truth:
`src/fleet_rlm/chat/run_lifecycle.py`.
Claim policy is shared by the in-memory and SQL stores through
`src/fleet_rlm/chat/run_claim.py`.

## Claim and idempotency

`begin(RunClaim)` is an atomic repository operation. It verifies Session
ownership and active status, binds the `(session_id, idempotency_key)` pair to
the input fingerprint, and enforces one active Run per Session.

| Prior state for the key | Result |
| --- | --- |
| No prior Run | Create a fresh `ClaimedRun` with a checkpoint base version and cancellation probe |
| Same key, different input fingerprint | `RunIdempotencyMismatchError` |
| Same key, Run `running` or `settling` | `RunInProgressError` |
| Same key, completed Run | `CommittedRunReplay`; no new model execution |
| Different key while Session has an active Run | `RunInProgressError` |

The claimed value includes the Run and Session IDs, access scope, Turn input,
bounded committed history, cancellation probe, checkpoint version, and a
`RunAuthority`. The authority can be revoked by claim-loss supervision; all
commit-gated work checks it before committing.

The persistence implementation is behind the Run state facade:
`src/fleet_rlm/persistence/repositories/turns.py`.
SQL and in-memory stores use the same pure decision policy, while the facade
owns transactions or locks.

## Claim transition protocol

The lifecycle exposes typed operations rather than allowing callers to mutate
Run rows:

| Operation | Claim command | Meaning |
| --- | --- | --- |
| `heartbeat()` | `HeartbeatClaim` | Keep a `running` or `settling` claim alive |
| `settle()` | `BeginSettlement` | Revoke commit authority but retain the claim while cleanup completes |
| `revoke_claim()` | `RevokeClaim` | Classify lost authority as `failed/stale_claim` |
| `complete_settling()` | `CompleteSettlement` | Release a retained claim and make the failure durable |
| `finish()` failure path | `FailClaim` | Record a terminal failure immediately when no cleanup retention is needed |

Successful commit and cancellation are separate paths. A completed Run rejects
late failure, settlement, heartbeat, or revocation transitions. A race between
commit and stale-claim cleanup is resolved in favor of the completed Run.

## Successful finalization

`finish(run, RLMOutcome)` accepts only a successful outcome with a valid
prediction. Its commit-gated sequence is:

```mermaid
flowchart LR
    O["RLMOutcome completed"] --> V["Validate Artifact Candidates"]
    V --> R["Read staged bytes"]
    R --> I["Check size + SHA-256"]
    I --> P["Write durable Artifact paths"]
    P --> A["Build CommittedTurn"]
    A --> S["Encode/write private result.json"]
    S --> C["Atomic Run/Turn/Artifact commit"]
    C --> M["Best-effort memory candidate promotion"]
    M --> G["Remove staging bytes"]
```

### Artifact Candidates

`ArtifactPromotion.validate()` checks candidate ownership, Session/Run
identity, access scope, byte limits, and path/metadata shape. The lifecycle
reads candidate bytes through the Run Artifact sink, verifies the declared
byte count and lower-cased SHA-256 checksum, and only then writes the durable
Artifact path. The committed `ArtifactRef` is included in the durable
`CommittedTurn`.

Candidate reads run concurrently, but integrity validation stays ordered so
the first bad candidate fails safely. Candidate staging bytes are removed after
commit when possible. A failure or cancellation removes staging and any
already-written durable paths best-effort; no public Artifact row is committed.

### Result Snapshot

When Daytona preparation supplies a `ResultSnapshotSink`, the lifecycle derives
`result.json` from the prediction and bounded usage. The write starts before
the database commit so Volume latency overlaps the transaction. The commit
requires the snapshot task to settle before returning, but a snapshot write
failure after a durable commit is fail-soft: the Turn remains committed and
partial snapshot bytes are removed best-effort.

The snapshot is private Run state under the Workspace Volume. It is not an
Artifact, is not an API resource, and is not a replay source.

### Atomic Turn Commit

The state store receives the `CommittedTurn` and promoted Artifact values in
one commit operation. A successful receipt contains the committed checkpoint
version, semantic durable parts, and Artifact references. The coordinator then
projects the committed suffix into live Runtime Events.

The commit boundary does not include immediate Session Workspace or Workspace
Memory writes. Those are separate Workspace Volume state. Autonomous
Memory Candidates are also not promoted before commit.

After a successful commit, optional Run-scoped Memory Candidates are promoted
on a best-effort basis. Candidate text is not copied into tracing metadata;
promotion failure logs a bounded warning and never rolls back the Turn.

## Failure, cancellation, and rollback

For a failed, cancelled, or timed-out `RLMOutcome`, the lifecycle removes any
Run-local Artifact Candidate staging bytes and sends a typed claim failure. It
does not create a snapshot or promote an Artifact.

For a `RunFailure` from preparation or execution, `finish()` immediately issues
the corresponding `FailClaim`. For cancellation during execution, the
coordinator first uses `settle()` to retain the claim while provider workers
and prepared resources close. `complete_settling()` then makes the outcome
durable.

Cancellation is not allowed to interrupt owned side effects halfway through:
`_settle_owned()` shields artifact reads/writes, snapshot writes, commit, and
rollback until the operation reaches a known result. Repeated caller
cancellation is remembered and re-raised after cleanup. If commit succeeds,
the receipt and snapshot survive caller cancellation; if commit fails, written
snapshot and Artifact paths are removed before the failure is settled.

Cancelled attempts may persist a bounded tombstone containing a status, usage,
and `Turn cancelled` text. The tombstone is listed as a normal user/assistant
record only after cleanup completes, remains in Session history for audit, and
does not contain live evidence or prevent a fresh retry with the same input.

## Durable/private/live separation

| Concern | Live | Durable | Private |
| --- | --- | --- | --- |
| Outcome | Runtime Events and terminal event | `CommittedTurn` or failure receipt | Native prediction object |
| Artifacts | `artifact.created` only after promotion | Artifact metadata and bytes | Candidate staging path |
| Snapshot | Not streamed as an Artifact | Optional private derivative | `sessions/{session_id}/runs/{run_id}/result.json` |
| Cancellation | Abort/terminal event | Claim state and optional tombstone | Cancellation probe and task state |
| Memory candidates | Bounded count/bytes metadata only | Post-commit Workspace Memory record if promotion succeeds | Run-local candidate until commit |

## Focused tests

| Behavior | Test path |
| --- | --- |
| Idempotency and claim transitions | `tests/unit/backend/test_turn_claim_policy.py`, `tests/unit/backend/test_in_memory_turn_state.py` |
| Artifact validation, publication, and atomic commit | `tests/unit/backend/test_turn_lifecycle.py` |
| Snapshot overlap and post-commit failure | `tests/unit/backend/test_turn_lifecycle_settlement.py`, `tests/contracts/backend/test_result_snapshot_commit.py` |
| Cancellation shielding and rollback | `tests/unit/backend/test_turn_lifecycle_cancellation.py` |
| Tombstone durability and replay | `tests/unit/backend/test_turn_lifecycle_cancellation.py` |
| Memory candidate post-commit behavior | `tests/unit/backend/test_turn_lifecycle.py`, `tests/unit/backend/chat/test_memory_candidate_promotion.py` |
