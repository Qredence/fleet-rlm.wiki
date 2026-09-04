# Coordination
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`TurnRuntime` in `src/fleet_rlm/chat/turn_runtime.py` is the orchestration
facade for one public Turn. It decides when a claim begins, ensures
preparation completes before headers, watches heartbeat loss, coordinates RLM
streaming and durable settlement, and delivers exactly one terminal event.

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `TurnRuntime` | `src/fleet_rlm/chat/turn_runtime.py` | Claim-to-cleanup orchestration facade. |
| `OpenedTurnStream` | `src/fleet_rlm/chat/turn_runtime.py` | Lazy open and cancellation-resistant close handle. |
| `ClaimHeartbeat` | `src/fleet_rlm/chat/run_ownership.py` | Heartbeat task plus claim-loss event. |
| `shield_cleanup()` | `src/fleet_rlm/chat/run_ownership.py` | Keeps owned effects settling under caller cancellation. |
| `terminal()` | `src/fleet_rlm/chat/turn_runtime.py` | Maps a durable receipt to one public terminal event. |
| `RunCleanupSupervisor` | `src/fleet_rlm/runtime/cleanup.py` | Bounded owner for detached cleanup tasks. |

## How it works

```mermaid
sequenceDiagram
    participant Route
    participant Runtime as TurnRuntime
    participant Life as RunLifecycle
    participant Prep as DefaultRunPreparer
    participant Runner as RLM runner

    Route->>Runtime: open(command)
    Runtime->>Life: begin(claim)
    alt replay
        Life-->>Runtime: CommittedRunReplay
        Runtime-->>Route: replay projection
    else claimed
        Runtime->>Runtime: heartbeat
        Runtime->>Prep: prepare before headers
        Prep-->>Runtime: PreparedTurn
        Runtime->>Runner: stream(context)
        Runner-->>Runtime: details and outcome
        Runtime->>Life: finish(outcome)
        Runtime-->>Route: suffix and terminal
    end
```

`open()` awaits `_open_impl()`. `open_owned()` returns an
`OpenedTurnStream` whose owned task completes the same path without exposing a
second ownership object. `_open_impl()` first reserves cleanup capacity,
creates one absolute deadline, and calls `RunLifecycle.begin()`.

For a new claim, `_start_heartbeat()` refreshes the durable claim at the
configured interval. Definitive loss or a stale failure revokes
`run.authority`, which fences commit and host-mediated effects. Preparation
loss cancels or quarantines the late task and either settles or completes
settling through `RunCleanupSupervisor`.

During execution, `TurnRuntime` drains the RLM stream while racing the claim
loss waiter. The RLM runner owns detail events and the outcome; it may not
emit a terminal detail. A successful receipt is projected as a live suffix,
then `terminal()` emits `RunCompleted`. Failure receipts map to closed
cancelled, timeout, preparation, commit, unavailable, or execution events.

All close paths use `shield_cleanup()`. The stream is primed before closing
when it was never iterated, so generator `finally` blocks still run. The
runtime waits for provider, child, post-commit, and quarantine ownership
before releasing resources.

## Integration points

- Durable claim transitions: [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit).
- Preparation and rollback: [Preparation](systems--turn-pipeline--preparation).
- Execution details: [RLM runtime](systems--rlm-runtime).
- Public stream contract: [Runtime Events](primitives--runtime-events).

## Entry points for modification

- Change stage order or claim-loss handling in `_open_impl()` and
  `_execute_claimed()` in `turn_runtime.py`.
- Change heartbeat cadence in the lifecycle service and the selected runtime
  policy.
- Change terminal mapping in `terminal()`; public messages are intentionally
  closed.
- Change detached cleanup capacity in `src/fleet_rlm/runtime/cleanup.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/turn_runtime.py` | Main orchestration and stream ownership |
| `src/fleet_rlm/chat/run_lifecycle.py` | Durable claim and settlement |
| `src/fleet_rlm/chat/run_ownership.py` | Heartbeat and cleanup shielding |
| `src/fleet_rlm/runtime/cleanup.py` | Detached cleanup inventory |
