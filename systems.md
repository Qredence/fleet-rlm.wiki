# Systems
Active contributors: Zachary BENSALEM

Fleet RLM is organized around explicit backend systems rather than a single
chat handler. HTTP routes translate requests, the Turn pipeline owns one
execution attempt, the native RLM runtime produces evidence, Daytona owns
provider resources, and persistence owns durable state. The maintained terminal
is a client of these contracts, not another runtime.

## System map

```mermaid
graph TD
    Client["pi-tui or HTTP client"] --> API["FastAPI routes + SSE"]
    API --> COORD["TurnCoordinator"]
    COORD --> PREP["RunPreparation"]
    PREP --> EXEC["RLMRunner"]
    EXEC --> EVENTS["Runtime Events"]
    EXEC --> DAYTONA["Daytona Sandbox + Interpreter Lease"]
    COORD --> LIFE["RunLifecycle"]
    LIFE --> DB["Run state + Session history"]
    LIFE --> VOL["Workspace Volume state"]
    EVENTS --> API
    API --> Client
```

The pipeline pages are the most direct route through this map:

- [Turn pipeline](turn-pipeline/index.md) gives the end-to-end contract.
- [Coordination](turn-pipeline/coordination.md) covers stream ownership,
  replay, heartbeats, terminal ordering, and cleanup.
- [Lifecycle and commit](turn-pipeline/lifecycle-and-commit.md) covers claims,
  settlement, snapshots, candidates, artifacts, and atomic commit.
- [Preparation](turn-pipeline/preparation.md) covers validation, context,
  attachments, capabilities, Tools, and rollback.

Other systems are split by their deepest ownership boundary:

| System | Responsibility | Source |
| --- | --- | --- |
| API and stream | HTTP validation, public errors, Runtime Event → UI chunk projection | `src/fleet_rlm/api/` |
| Turn pipeline | Claim, prepare, execute, settle, replay, and cleanup | `src/fleet_rlm/chat/` |
| Native RLM runtime | DSPy contract, interpreter calls, recursion, event recording | `src/fleet_rlm/rlm/` |
| Daytona runtime | Sandbox admission, leases, interpreter bridge, Volume operations | `src/fleet_rlm/daytona/` |
| Files and memory | Safe Workspace files and immediate Workspace Memory | `src/fleet_rlm/files/` |
| Artifacts | Attachment authorization and Artifact Candidate promotion | `src/fleet_rlm/artifacts/` |
| Persistence | SQLAlchemy repositories, claims, liveness, final state, replay queries | `src/fleet_rlm/persistence/` |
| Sessions | Session, Turn, durable `AssistantPart`, and history projection | `src/fleet_rlm/sessions/` |
| Composition | Production Daytona inventory and deterministic private-test inventory | `src/fleet_rlm/composition/` |

## Ownership boundaries

| Boundary | Owner | Deliberately not owned here |
| --- | --- | --- |
| Request-to-stream orchestration | `TurnCoordinator` | Artifact publication and database commit |
| Result finalization | `RunLifecycle.finish()` | SSE frame serialization and terminal ordering |
| Native execution | `RLMRunner` | Claim heartbeats and durable settlement |
| Provider resources | Daytona composition and leases | Session history semantics |
| Live evidence | Runtime Events and `api/sse.py` | Durable storage schema |
| Durable replay | `CommittedTurn` and `AssistantPart` | Re-running the model or replaying raw SSE |
| Immediate Volume state | Workspace/Memory gateways | Turn Commit and Session History |

The most important invariant is that live, durable, and private state are
different kinds of state:

| State class | Examples | Visibility and lifetime |
| --- | --- | --- |
| Live | Runtime Events, callback reasoning, interpreter code/output, Tool views | Streamed during one Run; not itself the replay schema |
| Durable | Run claim/final state, committed User/Assistant records, promoted Artifacts | Persisted by repositories or Volume publication; replayable only through committed contracts |
| Private | Staged Attachments, Artifact Candidates, `result.json`, interpreter globals, cleanup tasks | Run- or Workspace-scoped; never becomes public without the relevant commit or API projection |

## Failure and trust rules

- A malformed request fails before the SSE stream. Claim, preparation, and
  settlement failures after stream setup become closed public error outcomes.
- A failed or cancelled Run does not advance successful Session history or
  publish an Artifact identity. Cancellation may persist a bounded tombstone
  after cleanup so the attempt remains auditable.
- Runtime Events are transport-neutral. `src/fleet_rlm/api/sse.py` is the only
  owner of the public AI SDK UI v1 projection.
- Daytona SDK imports remain inside
  `src/fleet_rlm/daytona/`.
- Provider exceptions, credentials, raw paths, and stack traces remain private;
  public errors use bounded categories and messages.

## Validation map

Focused pipeline behavior is covered by:

| Contract | Tests |
| --- | --- |
| Replay and live suffix ordering | `tests/unit/backend/test_turn_coordinator_replay.py`, `tests/unit/backend/test_turn_coordinator_commit.py` |
| Heartbeat loss, fencing, and races | `tests/unit/backend/test_turn_claim_heartbeat.py` |
| Detached cleanup and cancellation | `tests/unit/backend/test_turn_cleanup.py`, `tests/unit/backend/test_turn_coordinator_cancellation.py` |
| Commit, rollback, snapshots, and tombstones | `tests/unit/backend/test_turn_lifecycle.py`, `tests/unit/backend/test_turn_lifecycle_cancellation.py` |
| Preparation ordering and diagnostics | `tests/unit/backend/test_turn_preparation.py`, `tests/contracts/backend/test_turn_preparation_diagnostics.py` |
