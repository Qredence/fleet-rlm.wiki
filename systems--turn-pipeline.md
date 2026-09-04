# Turn pipeline
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/chat/turn_runtime.py` owns the complete public Turn flow:
idempotent begin, claim heartbeat, prepare-before-stream, RLM execution,
durable settlement, replay/live projection, and cleanup. It composes the
separate lifecycle, preparation, RLM, persistence, and Daytona seams without
duplicating their authority.

## Directory layout

```text
src/fleet_rlm/chat/
├── commands.py               # OpenTurnCommand
├── turn_runtime.py           # TurnRuntime, OpenedTurnStream, stream orchestration
├── preparation.py            # PreparedTurn and ordered resource preparation
├── capability_preparation.py # host tools, Skills, and execution capabilities
├── run_lifecycle.py          # begin, finish, claim transitions, receipts
├── run_claim.py              # pure claim-transition policy
├── run_authority.py          # Run-local revoke fence
├── run_ownership.py          # heartbeat and cancellation-shield helpers
├── turn_detail_policy.py     # RLMOutcome to durable CommittedTurn
├── committed_turn_events.py  # replay and live-suffix projection
├── post_commit_memory.py     # owned post-commit Memory effect
└── session_context.py        # bounded Session context manifest
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `TurnRuntime` | `src/fleet_rlm/chat/turn_runtime.py` | Single facade for claim, prepare, execute, settle, project, and close. |
| `OpenedTurnStream` | `src/fleet_rlm/chat/turn_runtime.py` | Async stream handle that owns open and close settlement. |
| `OpenTurnCommand` | `src/fleet_rlm/chat/commands.py` | Validated access, Session, input, idempotency, and proposed Run id. |
| `RunLifecycleService` | `src/fleet_rlm/chat/run_lifecycle.py` | Durable begin/finish and artifact-aware commit authority. |
| `DefaultRunPreparer` | `src/fleet_rlm/chat/preparation.py` | Builds one immutable `PreparedTurn` before headers are sent. |
| `RunRunner` | `src/fleet_rlm/chat/turn_runtime.py` | Protocol consumed to stream prepared RLM execution. |
| `RunAuthority` | `src/fleet_rlm/chat/run_authority.py` | One-way local fence checked by commit and host-mediated tools. |
| `CommittedTurnEventProjector` | `src/fleet_rlm/chat/committed_turn_events.py` | Projects committed parts for replay or live suffix. |

## How it works

```mermaid
sequenceDiagram
    participant Route
    participant Runtime as TurnRuntime
    participant Life as RunLifecycle
    participant Prep as DefaultRunPreparer
    participant Runner as RunRunner
    participant Store as durable store

    Route->>Runtime: open(OpenTurnCommand)
    Runtime->>Life: begin(RunClaim)
    alt committed idempotent retry
        Life-->>Runtime: CommittedRunReplay
        Runtime-->>Route: replay events
    else new claim
        Runtime->>Runtime: start ClaimHeartbeat
        Runtime->>Prep: prepare(claim, deadline)
        Prep-->>Runtime: PreparedTurn
        Runtime->>Runner: stream(execution context)
        Runner-->>Runtime: Runtime Events + RLMOutcome
        Runtime->>Life: finish(outcome)
        Life->>Store: commit or failure transition
        Runtime-->>Route: live suffix + one terminal event
    end
```

1. `_open_impl()` checks cleanup capacity, creates the absolute Turn deadline,
   and calls `RunLifecycle.begin()`. A `CommittedRunReplay` never reacquires a
   provider runtime.
2. A new `ClaimedRun` starts a `ClaimHeartbeat` and `DefaultRunPreparer`.
   Preparation completes before the transport sends stream headers. Claim loss
   revokes `RunAuthority`, cancels preparation, and hands late cleanup to the
   bounded supervisor.
3. The prepared context goes to the RLM runner. `TurnRuntime` drains only
   non-terminal Runtime Events; the runner cannot emit a terminal event itself.
4. A completed `RLMOutcome` goes through `RunLifecycle.finish()`. Success
   validates and promotes artifacts, builds the durable `CommittedTurn`, and
   commits Turn/Run/checkpoint state atomically. Cancellation, timeout, and
   failures settle with a closed receipt.
5. After a successful commit, `CommittedTurnEventProjector` emits only the
   durable suffix not already present in the live stream. `terminal()` emits
   exactly one closed terminal event.
6. Stream close waits for the RLM worker, child ownership, prepared resources,
   and post-commit effects. `shield_cleanup()` preserves cleanup under caller
   cancellation.

## Integration points

- HTTP routes construct `OpenTurnCommand` and consume `OpenedTurnStream`; see
  [Turn execution](features--turn-execution).
- Preparation invokes Daytona and capabilities; see
  [Preparation](systems--turn-pipeline--preparation) and [Daytona runtime](systems--daytona-runtime).
- Native RLM execution is documented in [RLM runtime](systems--rlm-runtime).
- Durable claim and commit semantics are in
  [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit).

## Entry points for modification

- Stage ordering and terminal delivery: `TurnRuntime._open_impl()` and
  `_execute_claimed()` in `turn_runtime.py`.
- Resource acquisition or rollback: `DefaultRunPreparer.prepare()` in
  `preparation.py`.
- Durable success or failure semantics: `RunLifecycleService.finish()` and
  `run_claim.py`.
- Replay/live suffix behavior: `CommittedTurnEventProjector`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/turn_runtime.py` | Orchestration, heartbeat, stream, settlement, and cleanup |
| `src/fleet_rlm/chat/preparation.py` | Immutable preparation boundary |
| `src/fleet_rlm/chat/run_lifecycle.py` | Durable claim and commit authority |
| `src/fleet_rlm/chat/run_claim.py` | Pure claim transition policy |
| `src/fleet_rlm/chat/turn_detail_policy.py` | Durable Turn normalization |
| `src/fleet_rlm/chat/committed_turn_events.py` | Durable-to-live event projection |
