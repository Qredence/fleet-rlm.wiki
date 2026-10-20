# Turn pipeline

Active contributors: Zachary Bensalem

`run_turn` in `src/fleet_rlm/engine/turn.py` runs one Turn on a worker thread. It claims the Turn,
assembles bounded inputs, executes the selected program, commits one durable outcome, and reports
events through a plain callable. The API route turns those events into Server-Sent Events; the TUI
renders them. Because delivery is the caller's concern, the pipeline itself has no HTTP or client
dependency.

## Purpose

The pipeline exists to make four guarantees:

- A Turn's intent is persisted before side effects, so a retry can be recognized.
- Inputs are bounded and witness-verified where they come from the workspace.
- A completed Turn commits workspace history, the outcome, and an optional replay snapshot in one
  database transaction.
- An unknown outcome is never guessed or replayed.

The engine programs that run inside this pipeline are described on
[Routing and programs](systems--engine--routing-and-programs). Lease ownership and Session lifecycle are owned by
`src/fleet_rlm/session.py` and described on
[Session lifecycle](systems--session-and-workspace--session-lifecycle).

## The five stages

### 1. Claim

`run_turn` starts by asserting the Session lease with `runtime.assert_lease_held()`. It installs the
event emitter on the sandbox manager, resets the shared Turn budget and deadline, and calls
`claim_turn(turn_id, idempotency_key or turn_id, task)`.

`claim_turn` inserts a row into `fleet_lite_turns` with status `running` and the task digest. A unique
constraint on `(session_id, idempotency_key)` decides the outcome:

- **New claim**: the insert returns a row and execution continues.
- **Prior claim**: the insert does nothing and the stored attempt is returned. If the prior attempt
  is `completed`, `run_turn` emits the stored completion payload with the prior `turn_id`. Otherwise
  it emits an error saying the prior Turn had a failed or uncertain outcome and did not replay.
- **Same key, different task**: `IdempotencyConflictError` is raised. This is the one exception whose
  text is exposed to the client.

Claiming happens before the MLflow span is opened, so a replay produces no new trace.

### 2. Prepare

Preparation runs in `_prepare_inputs`, with one child span per step:

| Step | Source | Result |
| --- | --- | --- |
| Load context | `runtime.harness.load_context` | Session memory summary and rendered recent Turn history |
| Sync Skills | `runtime.skill_mgr.sync_local_skills_to_volume` | Bundled and user Skills present under `/workspace/skills` before hashing |
| Workspace inputs | `runtime.sandbox_mgr.turn_inputs` | File digests, shared learned notes, environment hint |
| Shared notes | `_distinct_notes` | At most 8 newest non-duplicate notes, Jaccard similarity 0.5 |
| Replay files | `runtime.sandbox_mgr.read_workspace_file` | Opt-in only; digest-checked, 8 MB total limit |
| Reviewed memories | `runtime.harness.memories(..., reviewed_only=True)` | Up to 12,000 characters appended to the summary |
| Catalog | `runtime.skill_mgr.build_catalog_xml` | Stage-1 Skill catalog XML |

The manifest is a comma-separated list of `/workspace/<path>` entries, or `/workspace/files (empty)`.
Workspace files are model-writable, so their digests are inputs to the Turn but cannot approve an
executable program. Shared learned notes are labelled unreviewed hints, never a verification
reference. If replay capture is enabled, every workspace file is read back and its digest compared
with the manifest; a changed file aborts preparation. The replay snapshot also records the
configuration digest, execution mode, timeout, transport name, and package version.

The resulting dictionary carries `manifest`, `context_files`, `skills_catalog`, `memory_summary`,
`session_history`, and `replay_files`. The full inputs replace the small provisional payload on the
`fleet_turn` span.

### 3. Run

Execution uses a scoped DSPy context:

```python
with dspy.context(callbacks=[*dspy.settings.callbacks, callback], disable_history=True):
    prediction = runtime.engine(
        workspace_manifest=...,
        skills_catalog=...,
        memory_summary=...,
        session_history=...,
        task=task,
        execution_mode=runtime.execution_mode,
        context=runtime.context,
    )
```

`AdaptiveFleetEngine.forward` adds usage callbacks, reloads any changed compiled program, checks the
dataset revision, routes, optionally preloads Skills, and runs `direct`, `flex`, or `rlm`. The shared
Turn deadline and budget are enforced by the sandbox manager, not by this function.

After the program returns, `run_turn` extracts:

- `answer`, `learned_skill_note`, and `route`
- `lm_calls`, `sandbox_errors`, `submit_rejections`, `budget_breakdown` from host usage
- `execution_evidence`, the host-collected observation of artifacts and children

It then reasserts the lease. A lost lease after the program ran still prevents persistence.

`_artifact_changes` compares pre-Turn `artifacts/` digests with bounded post-Turn evidence. Each path
is `created`, `modified`, `retained`, `deleted`, or `unknown` when evidence is incomplete. Unchanged
bytes are retained, not proof of a new write.

### 4. Persist

`runtime.harness.commit_turn` receives the Turn record, the learned note, and the optional replay
snapshot. `src/fleet_rlm/store/db.py` validates the record, lists workspace files, and derives the
reported artifact list from `artifacts/`.

The database write is one transaction:

1. Ensure the Session row exists.
2. Lock it with `SELECT ... FOR UPDATE`.
3. Append the Turn to bounded Session history and update the memory summary with the learned note.
4. Insert the immutable replay snapshot when selected, verifying its digest and size.
5. Set status `completed` and store the completion result.

The append is guarded by the Turn id, so a retried connection cannot append the same Turn twice.
History is capped at 200 Turns.

After the commit, `_write_learned_note` writes the note to the shared `/learned` mount. That write is
best-effort: a failure is logged and does not fail an answered Turn.

### 5. Report

The success path emits `turn_complete` with `answer`, `route`, `learned_skill_note`, `artifacts`,
usage counters, and `trace_id` when tracing was configured. The failure path emits `error` or
`turn_cancelled` with the request id and, where available, `trace_id`. Every path ends with
`{"event": "done"}` and restores the previous event callback.

Other engine events (`triage_decision`, `skill_selection`, `agent_spawn`, sandbox lifecycle events)
are emitted by the sandbox manager through the same callback while the Turn runs. The SSE envelope
and client rendering are covered on [the HTTP API](api) and
[TUI rendering](systems--terminal-client).

## Sequence

```mermaid
sequenceDiagram
    participant Worker as run_turn
    participant DB as PostgreSQL
    participant Prep as _prepare_inputs
    participant Eng as AdaptiveFleetEngine
    participant Box as Daytona
    participant Emit as emit

    Worker->>DB: claim_turn intent (running)
    alt prior completed
        DB-->>Worker: stored result
        Worker->>Emit: turn_complete (stored)
        Worker->>Emit: done
    else new claim
        Worker->>Prep: load context, sync Skills, digests, memories, catalog
        Prep-->>Worker: prepared inputs
        Worker->>Eng: forward(inputs)
        Eng->>Box: execute generated Python
        Box-->>Eng: results, artifacts, usage
        Eng-->>Worker: answer, route, note, evidence
        Worker->>DB: commit Turn + history + replay + completed
        Worker->>Emit: turn_complete
        Worker->>Emit: done
    end
```

## Turn states

The stored status is `running` until a terminal write. `completed` is set by the commit transaction;
`failed` and `cancelled` are set by `finish_turn` on the exception path. `unknown` is an observational
state, not a stored status: a lost stream, a dead worker, or an ambiguous transport leaves the row at
`running` and the client without a committed answer. Reading `/history` later reveals whichever
terminal status was actually persisted.

```mermaid
stateDiagram-v2
    [*] --> running: claim_turn inserts intent
    running --> completed: commit_turn transaction
    running --> failed: exception, finish_turn("failed")
    running --> cancelled: cancellation or deadline, finish_turn("cancelled")
    running --> unknown: stream lost or worker outcome not observed
    unknown --> completed: later read finds committed outcome
    unknown --> failed: later read finds failed outcome
    unknown --> cancelled: later read finds cancelled outcome
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
```

## Error and unknown handling

- **Ordinary exception**: the Turn is marked `failed`, a generic message is emitted, and no retry is
  attempted. The stored intent and terminal status make a later duplicate a non-replay.
- **Cancellation or deadline**: `manager._cancelled` is set by `cancel_turn` or the deadline watchdog.
  The exception path marks the Turn `cancelled` and emits `turn_cancelled`.
- **Lost lease**: `assert_lease_held` raises before claim or before commit. The runtime is fenced and
  must be rebuilt; the Turn does not publish.
- **Ambiguous sandbox transport**: `ExecutionOutcomeUnknownError` is re-raised rather than converted
  into an answer. The Turn aborts, the root sandbox is stopped, and code is never replayed. This is
  the same rule used during evidence collection and Python artifact verification.
- **Evidence collection failure**: a bounded collection failure marks evidence incomplete, which
  scores zero, instead of failing an answered Turn. Deadline, cancellation, and unknown transport
  still abort.
- **Replay of a prior attempt**: only a `completed` row replays its stored result. A prior `running`,
  `failed`, or `cancelled` row returns an error; side effects are not repeated.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/engine/turn.py` | `run_turn`, preparation, artifact changes, learned-note write |
| `src/fleet_rlm/engine/programs.py` | Program forward, route dispatch, host evidence attachment |
| `src/fleet_rlm/session.py` | Lease assertion, runtime engine, harness |
| `src/fleet_rlm/store/db.py` | `claim_turn`, `commit_turn`, `finish_turn`, history append |
| `src/fleet_rlm/sandbox/manager.py` | Turn budget, deadline, workspace inputs, learned-note mount |
| `src/fleet_rlm/skills.py` | Skill synchronization and Stage-1 catalog generation |
| `src/fleet_rlm/replay.py` | Snapshot encoding and size limits |
| `src/fleet_rlm/lm_usage.py` | Numeric usage callbacks folded into the Turn record |
| `tests/store/test_store.py` | Claim, commit, replay, and failure behavior |
| `tests/api/test_turns.py` | Turn stream, idempotency, and failure reporting |

## Related

- [Engine](systems--engine)
- [Routing and programs](systems--engine--routing-and-programs)
- [Delegation](systems--engine--delegation)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Sandbox lifecycle and leases](systems--sandbox--lifecycle-and-leases)
- [Skills](systems--skills)
- [Session and turn](primitives--session-and-turn)
- [Architecture](overview--architecture)
