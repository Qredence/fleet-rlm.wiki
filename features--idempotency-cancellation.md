# Idempotency and cancellation
Active contributors: Zachary BENSALEM

Turn submission is keyed by the caller-provided `Idempotency-Key`, but the key
is never meaningful outside the process-local User, Workspace, and Session
scope. The state store binds it to the canonical Turn input so retries are safe
and accidental reuse is visible.

## Idempotency state machine

```mermaid
stateDiagram-v2
    [*] --> Claimed: new key + input
    Claimed --> Committed: successful Commit
    Claimed --> Failed: execution/preparation failure
    Claimed --> Cancelled: cancellation settles
    Committed --> Replay: same key + same input
    Claimed --> Conflict: same key + different input
    Claimed --> InProgress: another active Run in Session
    Cancelled --> [*]: key is not a replay identity
    Failed --> [*]
```

The fingerprint includes request text, Attachment IDs, and exact Skill
selection IDs/versions. Therefore changing a Skill version under the same key
is an input mismatch, not a second interpretation of the original request.

## Retry behavior

| Situation | Result |
| --- | --- |
| Same key and identical input after successful Commit | `CommittedRunReplay`; preparation and RLM execution are bypassed |
| Same key with changed text, Attachments, or Skill versions | Stream `errorText: "Idempotency key input mismatch"` then `finish(error)` |
| Different key while a Session has an active Run | Stream `errorText: "A Turn is already running"` then `finish(error)` |
| Same key after cancellation tombstone | A fresh Run may be claimed; the tombstone is not replayed |
| Same key after a non-committed failed attempt | State-store policy determines the next claim; no successful answer is fabricated |

Replay uses the canonical durable `CommittedTurn`. It reconstructs
`run.started(delivery="replay")`, replay status, semantic parts, and
`run.completed(delivery="replay")`; it never stores or replays raw SSE frames.

## Cancellation

`PUT /api/runs/{run_id}/cancellation` checks local ownership and records a
durable request:

```json
{"run_id": "...", "state": "requested"}
```

The operation is idempotent. Repeating it returns `already_requested`; a
completed or otherwise terminal Run returns `already_terminal`; an unknown or
out-of-scope Run returns `404` `run_not_found`.

The execution and preparation layers poll the cancellation probe. The runner
does not abandon caller-owned provider/interpreter work mid-cleanup: owned
tasks are shielded until they settle, then the coordinator closes resources.
Cancellation during commit also waits for the owned commit side effect. A
racing successful Commit wins; otherwise the Run settles as cancelled.

## Tombstone contract

The live stream ends with exactly:

```text
data: {"type":"abort","reason":"Turn cancelled"}
data: [DONE]
```

There is no `finish`, `data-usage`, checkpoint metadata, reasoning, code,
output, or Tool evidence after `abort`. Once settlement completes, Session
history contains the original user input and one bounded assistant message:

- `data-status`: `phase=cancelled`, `status=cancelled`;
- observed usage, if any; and
- the constant text `Turn cancelled`.

Private Workspace files may survive because they are immediate Session
Workspace state, but private Artifact Candidates and result snapshots are
rolled back and no Artifact identity is published.

## Source and tests

| Responsibility | Full repository-root path |
| --- | --- |
| Run claim and lifecycle | `src/fleet_rlm/chat/run_lifecycle.py` |
| State store and cancellation transitions | `src/fleet_rlm/persistence/repositories/` |
| Tombstone construction | `src/fleet_rlm/chat/turn_detail_policy.py` |
| Cancellation route | `src/fleet_rlm/api/routes/runs.py` |
| Turn route error projection | `src/fleet_rlm/api/routes/turns.py` |
| In-memory state tests | `tests/unit/backend/test_in_memory_turn_state.py` |
| Cancellation API tests | `tests/contracts/backend/test_run_cancellation_api.py` |
| Coordinator cancellation tests | `tests/unit/backend/test_turn_coordinator_cancellation.py` |
