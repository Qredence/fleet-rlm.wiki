# Turn pipeline
Active contributors: Zachary BENSALEM

The Turn pipeline converts one validated user message into one Run attempt.
Its contract is deliberately staged:

1. `TurnCoordinator.open()` claims or replays the Turn.
2. `DefaultRunPreparer.prepare()` acquires resources and builds an immutable
   execution context before delivery begins.
3. `RLMRunner` executes one fresh native DSPy RLM and emits Runtime Events.
4. `RunLifecycle.finish()` validates the outcome, publishes commit-gated
   derivatives, and atomically commits the Turn or records failure.
5. The coordinator projects the durable suffix or terminal result, then closes
   the stream and releases owned resources.

## End-to-end sequence

```mermaid
sequenceDiagram
    participant Client as pi-tui / HTTP client
    participant API as turns route + SSE
    participant C as TurnCoordinator
    participant L as RunLifecycle
    participant P as RunPreparation
    participant R as RLMRunner
    participant S as Run state + Volume

    Client->>API: POST /api/sessions/{id}/turns + Idempotency-Key
    API->>C: OpenTurnCommand
    C->>L: begin(claim)
    alt committed matching key
        L-->>C: CommittedRunReplay
        C-->>API: replay Runtime Events
    else new claim
        C->>P: prepare(run, deadline)
        P-->>C: PreparedRun
        C->>R: stream(execution)
        R-->>API: live Runtime Events
        R-->>C: RLMOutcome
        C->>L: finish(outcome)
        L->>S: validate, promote, commit
        S-->>L: RunSettlement
        L-->>C: receipt
        C-->>API: committed suffix + one terminal event
    end
    C-->>API: cleanup
    API-->>Client: typed UI chunks + [DONE]
```

## Stage contract

| Stage | Owner | Input | Output | State created or changed |
| --- | --- | --- | --- | --- |
| HTTP translation | `src/fleet_rlm/api/routes/turns.py` | JSON body, local scope, idempotency header | `OpenTurnCommand` | No Run state yet |
| Claim/replay | `src/fleet_rlm/chat/run_lifecycle.py` plus persistence | Session access, input fingerprint, key | `ClaimedRun` or `CommittedRunReplay` | Running claim, or no new execution |
| Preparation | `src/fleet_rlm/chat/run_preparation.py` | Claimed Run and deadline | `PreparedRun` | Private interpreter, staged inputs, host capabilities |
| Execution | `src/fleet_rlm/chat/run_execution.py` and `src/fleet_rlm/rlm/runner.py` | Immutable execution context | Runtime Events and `RLMOutcome` | Live evidence and Run-local candidates |
| Settlement | `src/fleet_rlm/chat/run_lifecycle.py` | Outcome or bounded failure | `CommittedTurnReceipt` or `FailedRunReceipt` | Durable Turn/Run state, promoted Artifacts |
| Delivery/cleanup | `src/fleet_rlm/chat/turn_coordinator.py` | Receipt, stream, leases | Terminal Runtime Event | Stream closed; leases and private state released |

## State vocabulary

### Live state

Live state is the evidence and control plane for the current Run:

- Runtime Events record `run.started`, status, reasoning, code, output, Tool
  views, result parts, Artifact notices, and one terminal outcome.
- A heartbeat maintains the durable claim while preparation and execution are
  active.
- Cancellation is observed through the Run's cancellation probe and by the
  runner's pending-event boundary.

Live events do not become the storage schema. The SSE layer validates and
projects them into AI SDK UI v1 chunks; the TUI consumes those chunks.

### Durable state

The persistence facade owns Session history, Run claim/final status,
checkpoint versions, cancellation markers, and committed semantic parts.
`CommittedTurn` is the only replay source. A successful Run can also retain a
private result snapshot, but the snapshot is a derivative and not a replay
source. Promoted Artifacts have their own durable metadata and content.

### Private state

Interpreter globals persist only within the current Run. Staged Attachment
bytes, Artifact Candidate bytes, cleanup tasks, and uncommitted snapshots are
private until their owning commit gate succeeds. Session Workspace files and
Workspace Memory are immediate Volume state: they can outlive a failed Run,
but are not Session History.

## Important ordering rules

- Preparation completes before the route exposes the execution stream; later
  preparation failures are mapped to safe streamed errors.
- The runner never emits a terminal Runtime Event. Settlement creates the
  terminal event after the receipt is known.
- A successful live commit projects the durable suffix (usage, structured
  result, text, and artifacts) before `run.completed`.
- Replay starts with `delivery="replay"` and projects the committed Turn
  without preparation or model execution.
- A claim-loss race is fail-closed: revoke the claim, fence provider work,
  close the stream, and release the claim only after cleanup. A committed Run
  wins a race against late heartbeat or revocation.

## Source map

| Concern | Full source path |
| --- | --- |
| Coordinator and public ordering | `src/fleet_rlm/chat/turn_coordinator.py` |
| Post-preparation state machine | `src/fleet_rlm/chat/run_execution.py` |
| Lifecycle and commit | `src/fleet_rlm/chat/run_lifecycle.py` |
| Preparation | `src/fleet_rlm/chat/run_preparation.py` |
| Runtime Event definitions | `src/fleet_rlm/rlm/events.py` |
| Durable-to-live projection | `src/fleet_rlm/chat/committed_turn_events.py` |
| Public SSE projection | `src/fleet_rlm/api/sse.py` |

Read the detailed pages for [coordination](systems--turn-pipeline--coordination),
[lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit), and
[preparation](systems--turn-pipeline--preparation).
