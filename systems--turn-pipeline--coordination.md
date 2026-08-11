# Turn coordination
Active contributors: Zachary BENSALEM

`TurnCoordinator` owns the public lifecycle of a stream without owning the
database commit or Artifact publication. It joins the lifecycle, preparation,
runner, and cleanup modules and enforces the externally visible ordering.

Source of truth:
`src/fleet_rlm/chat/turn_coordinator.py`.
The post-preparation execution state machine is in
`src/fleet_rlm/chat/run_execution.py`.

## Open and replay

`open(command)` first checks that detached cleanup capacity exists and creates
one absolute deadline from the configured Turn timeout. It then calls
`RunLifecycle.begin()` before returning an `OpenedTurnStream`.

The begin result has two forms:

- `CommittedRunReplay`: the idempotency key and acceptable input fingerprint
  identify a completed Run. Preparation, heartbeat, and runner are bypassed.
  `_replay()` records `run.started(delivery="replay")`, a replay status,
  projects the committed Turn, and emits one `run.completed` terminal event.
- `ClaimedRun`: the Run is new and must be prepared and executed. The
  coordinator starts claim heartbeat supervision before preparation, so the
  claim remains live while environment acquisition and capability preparation
  are waiting.

The route can emit a transient preparation prelude while `open()` is gated;
the coordinator itself does not turn that prelude into a durable Runtime Event.
Once an `OpenedTurnStream` exists, all subsequent evidence comes from the
coordinator's execution generator.

## Live stream ordering

```mermaid
sequenceDiagram
    participant C as TurnCoordinator
    participant H as claim heartbeat
    participant P as RunPreparation
    participant E as RunExecutionDriver
    participant L as RunLifecycle
    participant K as cleanup supervisor

    C->>L: begin
    C->>H: start
    C->>P: prepare
    P-->>C: PreparedRun
    C->>E: stream
    E-->>C: non-terminal Runtime Events
    E->>L: finish or settle
    L-->>E: receipt
    E-->>C: committed suffix or failure
    C-->>C: exactly one terminal event
    C->>K: detached cleanup when needed
    K-->>C: close stream, resources, heartbeat
```

The runner is forbidden from yielding a terminal detail. The driver records
incoming sequence continuity, forwards non-terminal events, and then:

1. settles a timeout or cancellation directly;
2. waits for `RunLifecycle.finish()` for a completed outcome; or
3. records a safe failure if execution raises.

For a committed live Run, `CommittedTurnEventProjector` emits only the durable
suffix not already represented by live evidence. The coordinator then emits
exactly one `run.completed`. A failure produces one of `run.failed`,
`run.cancelled`, or `run.timed_out`, and never a second terminal event.

## Heartbeats and claim loss

The heartbeat task uses the lifecycle's `heartbeat_seconds` interval and a
stale window of at least three intervals. It retries transient persistence
failures until an authority deadline. A successful heartbeat advances the
deadline; a lifecycle/state error or exhausted retry window revokes the in
memory `RunAuthority` and sets the loss event.

The loss waiter covers both preparation and execution:

- During preparation, the preparation task is cancelled, a bounded detached
  cleanup revokes the claim, optionally fences the Session's provider work,
  completes settlement, and stops the heartbeat.
- During execution, pending event delivery is cancelled, the provider stream
  is closed, and cleanup is handed off. The driver emits a safe unavailable
  failure without exposing provider details.
- During finalization, claim loss wins unless the finalization task has already
  completed. Cleanup revokes the claim and prevents stale commit; a racing
  successful commit wins and makes revocation a benign no-op.

After a committed Run, a heartbeat seeing `RunAlreadyCompletedError` stops
without marking the stream failed. This is the explicit commit-wins rule.

## Cleanup ownership

`RunCleanupSupervisor` is a bounded process-owned inventory of detached jobs.
`open()` refuses new work when capacity is unavailable. A detached job retains
strong ownership until it has:

1. revoked the claim when required;
2. fenced provider work when claim authority was lost;
3. closed the provider stream and waited for its owned worker;
4. awaited in-flight finalization;
5. closed `PreparedRun` resources; and
6. released the durable settling claim.

Cleanup is idempotent at each boundary. `PreparedRun.aclose()` itself is
idempotent and closes capabilities before the environment release. Supervisor
shutdown stops accepting new work and drains for a bounded interval.

## State ownership

| State | Coordinator behavior | Durable owner |
| --- | --- | --- |
| Runtime Event sequence | Records and orders live/replay evidence | None; replay is rebuilt from committed parts |
| Heartbeat task and `RunAuthority` | Starts, observes, revokes, and stops | Run repository heartbeat and claim state |
| Provider stream and interpreter lease | Hands off or closes during cleanup | Daytona lease/composition |
| Completed Turn | Projects suffix before terminal | `RunLifecycle.finish()` and Run state store |
| Detached cleanup | Owns task lifetime and bounded capacity | Process memory only |

## Focused tests

| Behavior | Test path |
| --- | --- |
| Replay bypasses preparation and runner | `tests/unit/backend/test_turn_coordinator_replay.py` |
| Preparation heartbeat loss and retry | `tests/unit/backend/test_turn_claim_heartbeat.py` |
| Claim-loss fencing and commit races | `tests/unit/backend/test_turn_claim_heartbeat.py` |
| Bounded detached cleanup | `tests/unit/backend/test_turn_cleanup.py` |
| Cancellation during commit and stream close | `tests/unit/backend/test_turn_coordinator_cancellation.py` |
| Live suffix before terminal | `tests/unit/backend/test_turn_coordinator_commit.py` |
