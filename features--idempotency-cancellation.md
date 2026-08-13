# Idempotency and cancellation
Active contributors: Zachary BENSALEM


Every Turn request is idempotent and cancellable. This page covers the `Idempotency-Key`, Run Claims, replay, the cancellation API, heartbeats, and startup recovery. See [turn execution](features--turn-execution) for the full Turn lifecycle and [artifacts publication](features--artifacts-publication) for what a committed Run publishes.

## Purpose

A network retry, a slow client, or a client disconnect must not create duplicate Turns or double-commit history. The `Idempotency-Key` gives the operator a stable handle: retrying the same key returns the same Run or replays the committed Turn. Cancellation lets the operator stop an in-flight Run and settle it durably.

## How it works

### Run Claims

When a Turn request arrives, `TurnCoordinator.open()` asks the lifecycle to `begin()` a claim. A claim is the idempotent acquisition of a Run identity for the request, keyed by the request's idempotency key. The claim carries the access scope, session, input, key, and a proposed Run id.

The claim lifecycle is a small state machine with statuses `running`, `settling`, `completed`, `failed`, `cancelled`, and `timeout`. The pure transition policy lives in `decide_claim_transition()` in `src/fleet_rlm/chat/run_claim.py`, and both the in-memory and SQL Run state stores apply it through one `transition_claim()` operation. Successful `commit()` and `request_cancel()` stay separate atomic paths.

```mermaid
stateDiagram-v2
    [*] --> running : begin(claim)
    running --> running : heartbeat
    running --> settling : settle(failure) / revoke / begin settlement
    settling --> settling : heartbeat (while settling)
    settling --> failed : complete_settling
    settling --> cancelled : complete_settling
    settling --> timeout : complete_settling
    running --> completed : commit (success)
    failed --> [*]
    cancelled --> [*]
    timeout --> [*]
    completed --> [*]
```

### Idempotent replay

A same-key retry is handled by `begin()`: if the key already produced a committed Turn, the caller receives a `CommittedRunReplay` and the coordinator streams a replay of the committed content, ending with a `run.completed` terminal in replay mode. The committed Turn is the only replay source. A same-key request that is still in flight returns the already-claimed Run instead of opening a second execution.

### Heartbeats

While a Run is claimed, `TurnCoordinator` runs a heartbeat that refreshes the durable claim (`heartbeat_seconds=10`, `stale_after_seconds=60` by default). If the claim cannot be refreshed, the local authority is revoked and claim-loss cleanup runs. A heartbeat that races a completed commit never classifies its own committed Run as claim loss.

### Cancellation

The operator cancels a Run with `PUT /api/runs/{run_id}/cancellation`. The lifecycle's `request_cancel()` marks the Run for cancellation and returns one of `requested`, `already_requested`, or `already_terminal`. Cancellation is durable: a tombstone is persisted, and the in-flight execution observes the cancellation probe and settles to `cancelled`.

### Recovery

On startup, the SQL store scans for eligible nonterminal claims and takes conditional recovery ownership of stale claims, applying the stale-claim transition and persisting cancellation tombstones. Recovery ownership is taken conditionally inside the facade transaction so only one process can recover a given stale claim.

## Integration points

- `src/fleet_rlm/chat/run_claim.py` is the pure claim transition policy.
- `src/fleet_rlm/chat/run_lifecycle.py` exposes `begin`, `finish`, `heartbeat`, `settle`, `revoke_claim`, `complete_settling`, and `request_cancel`.
- `src/fleet_rlm/chat/turn_coordinator.py` owns the heartbeat task and claim-loss cleanup.
- `src/fleet_rlm/api/routes/runs.py` owns the cancellation endpoint.
- `src/fleet_rlm/persistence/repositories/run_liveness.py` owns recovery, heartbeat, cancellation marking, and tombstone persistence.
- `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` groups idempotency and active-Run fencing.

## Entry points for modification

- To change the claim state machine, edit `decide_claim_transition` in `src/fleet_rlm/chat/run_claim.py` (both stores share it).
- To change heartbeat or stale timing, adjust `run_heartbeat_seconds` and `run_stale_after_seconds` in `src/fleet_rlm/config.py`.
- To change recovery behavior, edit `src/fleet_rlm/persistence/repositories/run_liveness.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/chat/run_claim.py` | Pure claim transition policy (`transition_claim`) |
| `src/fleet_rlm/chat/run_lifecycle.py` | Lifecycle begin/finish/heartbeat/cancel |
| `src/fleet_rlm/chat/turn_coordinator.py` | Heartbeat task, claim-loss cleanup, replay |
| `src/fleet_rlm/api/routes/runs.py` | `PUT /api/runs/{run_id}/cancellation` |
| `src/fleet_rlm/persistence/repositories/run_liveness.py` | Recovery, heartbeat, cancellation, tombstone |
| `src/fleet_rlm/persistence/repositories/run_claim_decisions.py` | Idempotency and active-Run fencing |
