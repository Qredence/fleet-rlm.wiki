# Turn execution
Active contributors: Zachary BENSALEM

A Turn is the durable unit of user work. The HTTP route accepts text and
bounded capability references; the coordinator claims one Run, prepares
Daytona resources and context, executes a fresh native DSPy RLM, then commits a
typed result and any validated Artifacts.

## One Turn

```mermaid
flowchart TD
    A["POST Turn + Idempotency-Key"] --> B["validate body and local scope"]
    B --> C["claim Run or replay committed Run"]
    C -->|new| D["prepare history, Attachments, Skills, Tools"]
    D --> E["fresh dspy.RLM + caller-owned interpreter"]
    E --> F["Runtime Events"]
    F --> G["validate output and candidates"]
    G --> H["promote Artifacts + commit Turn"]
    H --> I["finish(stop)"]
    C -->|replay| J["project committed parts"]
    J --> K["finish(stop, delivery=replay)"]
```

### 1. Request and claim

FastAPI validates non-empty text (up to 100,000 characters), at most 32
Attachments, and up to four unique exact Skill selections. `LocalScope`
provides the process-local User and Workspace. `RunLifecycle.begin()` checks
the Session, idempotency fingerprint, and active claim. An archived or missing
Session is not executable.

### 2. Preparation

`TurnCoordinator.open()` starts claim heartbeats and prepares bounded Session
history, Attachment metadata/context, Skill Cards, Workspace context, and
host-owned Tools. The route emits transient preparation status while this
completes. Preparation has the Turn deadline and a cleanup supervisor; a
timeout records a durable timeout failure instead of leaving a claim behind.

### 3. Native execution

The runner creates one fresh RLM with the selected Root/Sub models and explicit
Tools. Daytona supplies a caller-owned Interpreter. DSPy is invoked through
`await rlm.acall(interpreter, **named_inputs)` for native RLMs. Runtime Events
capture bounded reasoning, interpreter code/output, Tool activity, Skills,
Attachment reads, warnings, usage, structured results, and answer text.

The RLM input contains request text, bounded `session_context`, Skill Cards,
Attachment metadata/context, Workspace values, and the Workspace Memory digest.
Older Session messages are accessed through the bounded history Tool rather than
being copied unboundedly into every prompt.

### 4. Finalization

`RunLifecycle.finish()` validates the typed prediction and output character
budget, reads and checksum-validates private Artifact Candidates, promotes
Artifacts, optionally writes a private result snapshot, and atomically commits
the durable `CommittedTurn`. Optional autonomous Memory Candidate promotion
happens only after the Turn Commit and cannot uncommit it.

If any commit-stage operation fails, staged Artifacts and snapshots are rolled
back and the public result is `Turn could not be committed`. No public Turn or
Artifact identity is exposed for an uncommitted result.

### 5. Delivery and replay

`TurnCoordinator` owns event ordering, heartbeat shutdown, terminal settlement,
and cleanup. `api/sse.py` projects Runtime Events into typed AI SDK UI chunks.
The durable `CommittedTurn` owns reload semantics. A retry that resolves to a
committed Run is projected as `delivery=replay`, bypassing preparation and the
RLM runner.

## User-visible outcomes

| Outcome | Live terminal | Durable state |
| --- | --- | --- |
| Completed | Evidence, answer, `finish(stop)` | Committed Turn and promoted Artifacts |
| Execution failure | `error`, `finish(error)` | Failed Run state; no successful Turn |
| Preparation timeout | `error`, `finish(error)` | Timeout failure and released/settled claim |
| Cancellation | `abort` only | Bounded cancellation tombstone |
| Idempotent retry | Replay evidence, `finish(stop)` | Existing committed Turn, no rerun |

## Source and tests

| Responsibility | Full repository-root path |
| --- | --- |
| Turn route | `src/fleet_rlm/api/routes/turns.py` |
| Coordination and replay | `src/fleet_rlm/chat/turn_coordinator.py` |
| Claim/commit lifecycle | `src/fleet_rlm/chat/run_lifecycle.py` |
| Execution driver | `src/fleet_rlm/chat/run_execution.py` |
| Native runner | `src/fleet_rlm/rlm/runner.py` |
| Durable detail normalization | `src/fleet_rlm/chat/turn_detail_policy.py` |
| Replay test | `tests/unit/backend/test_turn_coordinator_replay.py` |
| Commit tests | `tests/unit/backend/test_turn_lifecycle.py` |
