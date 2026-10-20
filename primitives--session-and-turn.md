# Sessions and turns

Active contributors: Zachary Bensalem

## Purpose

A Session is a private, validated identity that owns a Daytona workspace subtree,
one sandbox tree, one engine, and a row in PostgreSQL. A Turn is one request
executed inside that Session. This page covers the identity rules, the runtime
object that holds live resources, the Turn record and its lifecycle, and the
idempotency rules that decide whether a retry is answered from storage or refused.

Execution progress through the engine is covered in
[turn pipeline](systems--engine--turn-pipeline); lease fencing and sandbox
ownership in [lifecycle and leases](systems--sandbox--lifecycle-and-leases).

## Session identity

`validate_session_id` in `src/fleet_rlm/workspace.py` accepts 1 to 64 characters
matching `^[A-Za-z0-9][A-Za-z0-9_.-]{0,63}$` and rejects `.`, `..`, and any ID
containing `..`. The same function guards the Daytona Volume subpath
(`sessions/<id>`) and every Store call that takes a Session or memory ID. Validation
happens before the value becomes a path, so a bad ID fails at the boundary instead
of creating a directory or querying with it.

## SessionRuntime

`SessionRuntime` in `src/fleet_rlm/session.py` is the live half of a Session. It
holds:

- `sandbox_mgr` (`DaytonaSandboxManager`) for the root sandbox, budgets, workspace
  transfer, and child agents.
- `harness` (`VolumePostgresHarness`) for memory, Turn claim and commit, and
  history rendering.
- `skill_mgr` (`SkillManager`) for Skill synchronization and the catalog.
- `engine` (`AdaptiveFleetEngine`) for routing and the three execution programs.
- `turn_lock`, a `threading.Lock` that serializes Turns and workspace mutations.
  Routes run in FastAPI's threadpool, so a threading lock is the right primitive.
- `execution_mode` (`hybrid`, `rlm`, or `flex`), `context` (an optional
  `WorkspaceDataset`), and `configuration_overrides` for persisted mode and model
  choices.
- `lease`, `lease_lost`, and the lease monitor, which is covered in the sandbox
  lifecycle page.

The registry (`SessionRuntimeRegistry`) builds a runtime on first use, bounds the
number of live Sessions, and evicts idle ones. Eviction fences the runtime before
releasing its advisory lease, so another worker cannot take ownership while the
old owner still believes it holds the Session.

## Turn identity: idempotency key and task digest

The API accepts an optional `idempotency_key` (up to 128 characters) on
`TurnRequest`; when absent, the Turn ID itself is used as the key. The Turn runner
passes `(turn_id, key, task)` to `harness.claim_turn`, which hashes the task with
SHA-256 and writes a row into `fleet_lite_turns`.

The table enforces `UNIQUE(session_id, idempotency_key)`. `claim_turn` inserts with
`ON CONFLICT DO NOTHING RETURNING turn_id`; a returned row means this is the first
attempt. If nothing was inserted, the method loads the prior row and returns it.

The harness then compares `prior["task_sha256"]` with the new digest. A mismatch
raises `IdempotencyConflictError` ("Idempotency key already belongs to another
task"); the Turn runner reports that message verbatim. A match means the same
request is being retried, and `_replayed` decides the response:

- `status == "completed"` returns the stored completion payload with the original
  `turn_id`. Nothing executes.
- Any other status returns an error stating that the prior Turn has an uncertain
  or failed outcome and was not replayed.

This is the core rule: a key identifies a request, and a request is only answered
twice when the first attempt demonstrably finished.

## Turn status lifecycle

`fleet_lite_turns.status` starts at `running` from the column default. It moves to
one of three terminal values:

- `completed`, written inside the same transaction that appends the Turn record
  and stores any selected replay snapshot.
- `failed`, written by the runner's exception path when the sandbox was not
  cancelled.
- `cancelled`, written by the same path when the manager's cancellation flag is
  set.

```mermaid
stateDiagram-v2
    [*] --> running: claim_turn inserts intent
    running --> completed: commit_turn transaction
    running --> failed: exception, not cancelled
    running --> cancelled: client disconnect or cancel_turn
    running --> unknown: transport outcome unknown, reported as failed
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
```

There is no stored `unknown` status column value. An unknown remote outcome is
raised as `ExecutionOutcomeUnknownError` and recorded as `failed`; the distinction
lives in the reason the Turn was not retried. `finish_turn` only updates rows whose
status is not already `completed`, so a late failure cannot overwrite a committed
result.

`GET /sessions/{session_id}/turns/{turn_id}` returns the recorded status, result,
and update time via the `TurnStatus` schema. A Turn that is still `running` after a
process restart is not resumed; its row stays as evidence that the outcome is
unknown.

## What a Turn record contains

`commit_turn` serializes a bounded record (1 MB maximum) with these fields:

| Field | Meaning |
| --- | --- |
| `task` | The user request |
| `workspace_manifest` | Rendered `/workspace/<path>` list used as input |
| `skills_catalog` | Stage-1 catalog text used as input |
| `answer` | Final answer text |
| `route` | `direct`, `flex`, or `rlm` |
| `learned_skill_note` | The optional note, truncated to 10,000 characters |
| `turn_id`, `idempotency_key` | Identity |
| `execution_mode` | Session mode at run time |
| `trace_id` | MLflow trace, when a trace destination was set |
| `lm_calls`, `sandbox_errors`, `submit_rejections`, `budget_breakdown` | Host-owned usage |
| `context_files` | Map of workspace path to SHA-256 at preparation time |
| `artifact_changes` | Pre/post digest comparison for `artifacts/` |
| `replay_snapshot_selected`, `replay_snapshot_sha256` | Replay capture reference |

The same data is written into the `fleet_lite_turns.result` JSONB column for
completed Turns through the completion tuple, so an idempotent replay and a status
lookup see the same payload.

## History and memory summary storage

History lives on the Session row, not in a turn table join. `fleet_lite_sessions`
holds `turns` as a JSONB array and `memory_summary` as text.

- `_APPEND_TURN` prepends the new record, then keeps the newest
  `_MAX_STORED_TURNS` (200) entries in original order.
- The append is guarded on `turn_id`: if an entry with that ID already exists, the
  whole update is skipped. This makes a connection retry safe.
- `memory_summary` is replaced only when a non-empty note arrives, and is trimmed
  to the rightmost 20,000 characters.
- `load_context` renders at most the last 8 Turns (`_SESSION_HISTORY_TURNS`) within
  16,000 characters (`_SESSION_HISTORY_CHARS`), shortening the task and keeping the
  tail of the answer when it must cut.

`session_history` and `memory_summary` are both FleetTask inputs, so the trimming
constants are part of the prompt contract.

## Cancellation

Cancellation is cooperative at the Turn boundary and forceful at the sandbox
boundary. `cancel_turn` in `src/fleet_rlm/sandbox/manager.py` sets the cancellation
event, emits `cancellation_requested`, shuts down child sandboxes, and stops the
root sandbox. Stopping the root is what interrupts remote Python, including an
infinite loop. The streaming route calls it when the client disconnects or when the
request is cancelled while waiting for the Turn lock.

The runner then sees `manager._cancelled.is_set()` in its exception path and commits
`cancelled`. It also emits `turn_cancelled` rather than the generic error event, and
always emits a final `{"event": "done"}`.

## Unknown outcome semantics

Some failures cannot distinguish "the code did not run" from "the code ran and the
answer was lost". The transport raises `ExecutionOutcomeUnknownError` for exactly
that case. Three rules follow:

1. The Turn is not replayed. `claim_turn` will not create a second attempt under
   the same key, and an operator retry with a new key is a deliberate new request.
2. The status becomes `failed`, and the error text is generic unless it is an
   idempotency conflict.
3. Artifact verification, which also executes remote code, propagates the same
   exception instead of retrying. A known failure can be retried; an unknown one
   must stay terminal.

## Where each piece is persisted

| Item | Location |
| --- | --- |
| Session row, memory summary, bounded history | `fleet_lite_sessions` in `src/fleet_rlm/store/db.py` |
| Turn intent, status, result | `fleet_lite_turns` |
| Immutable replay snapshot | `fleet_lite_replay_snapshots` |
| Reviewed labels for optimization | `fleet_lite_review_labels` |
| Workspace bytes | Daytona Volume, not PostgreSQL |
| Trace | MLflow (`fleet_turn` span) |

## Integration points

- `src/fleet_rlm/api/routes/turns.py` streams a Turn and owns disconnect handling.
- `src/fleet_rlm/api/routes/sessions.py` exposes history and Turn status.
- `src/fleet_rlm/engine/turn.py` is the only writer of Turn outcomes.
- `src/fleet_rlm/store/db.py` is the only place SQL for these tables exists.
- `src/fleet_rlm/replay.py` encodes the optional snapshot that commits with the Turn.

## Entry points for modification

Add a new Turn field by extending the record in `run_turn`, the completion payload,
and the `_APPEND_TURN` readers that render history. Add a status only if the
existing three terminal values genuinely cannot express the outcome; any new value
must be handled by `_replayed` and by the TUI status display. Schema changes go
through a new numbered migration in `src/fleet_rlm/store/db.py`.

## Key source files

| Path | Role |
| --- | --- |
| `src/fleet_rlm/session.py` | `SessionRuntime`, registry, lease monitor |
| `src/fleet_rlm/engine/turn.py` | `run_turn`, `_replayed`, `_prepare_inputs` |
| `src/fleet_rlm/store/db.py` | Turn claim/finish/commit, history rendering, tables |
| `src/fleet_rlm/workspace.py` | `validate_session_id` |
| `src/fleet_rlm/api/schemas.py` | `TurnRequest`, `TurnStatus`, `History` |
| `src/fleet_rlm/api/routes/turns.py` | Streaming route and cancellation |
| `src/fleet_rlm/sandbox/manager.py` | `cancel_turn` |
| `src/fleet_rlm/sandbox/repl.py` | `ExecutionOutcomeUnknownError` |

## Related

- [Turn pipeline](systems--engine--turn-pipeline)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Lifecycle and leases](systems--sandbox--lifecycle-and-leases)
- [Store schema and migrations](systems--store--schema-and-migrations)
- [Routes and signatures](primitives--routes-and-signatures)
- [API endpoints](api--endpoints)
