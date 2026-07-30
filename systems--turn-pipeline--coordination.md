# Coordination

`TurnCoordinator` in `src/fleet_rlm/chat/turn_coordinator.py` is the Turn use case: it owns public delivery ordering while domain modules own state and resources. It sequences begin, prepare, execute, settle, and close, and it emits the single terminal `RuntimeEvent` of every Run.

## Purpose

The coordinator is the only component that both touches the live event stream and decides what the client sees at the end of a Turn. The runner (`RLMRunner` via the `TurnRunner` protocol) emits non-terminal typed events only; if a runner ever emits a terminal detail, the coordinator raises a hard error. Final receipts from the lifecycle (`CommittedTurnReceipt` or `FailedRunReceipt`) are translated by the private `_terminal()` helper into exactly one of `RunCompleted`, `RunCancelled`, `RunTimedOut`, or `RunFailed`.

## Key abstractions

| Type | Role |
| --- | --- |
| `TurnCoordinator` | Orchestrates one Turn end to end; no durable state of its own |
| `TurnRunner` (Protocol) | `stream(context) -> TurnEventStream`; implemented by `RLMRunner` |
| `TurnEventStream` (Protocol) | Async iterator of non-terminal `RuntimeEvent` plus `outcome`, `aclose()`, `wait_owned()` |
| `OpenedTurnStream` | Returned to routes after claim + preparation; `aclose()` shields settlement via `_shield_cleanup` |
| `_ClaimHeartbeat` | Background task pair (task, lost-event) that maintains and watches the claim |
| `CommittedTurnEventProjector` | Replay and live-suffix projection from `src/fleet_rlm/chat/committed_turn_events.py` |

## How it works

```mermaid
sequenceDiagram
    participant R as Route
    participant C as TurnCoordinator
    participant L as TurnLifecycle
    participant P as TurnPreparation
    participant RU as TurnRunner
    participant CL as TurnCleanupSupervisor

    R->>C: open(OpenTurnCommand)
    C->>L: begin(BeginTurn) within deadline
    alt ReplayTurn
        C-->>R: replay stream (RunStarted replay -> projected parts -> RunCompleted replay)
    else ExecuteTurn
        C->>C: start claim heartbeat
        C->>P: prepare() racing heartbeat loss
        C->>RU: stream(prepared.execution)
        loop each event
            RU-->>C: non-terminal RuntimeEvent (raced vs heartbeat loss)
            C-->>R: forwarded with optional trace_id
        end
        C->>L: finish() or settle()
        C-->>R: artifact/usage/text suffix then one terminal event
        C->>CL: submit detached cleanup (stream close, lease release, complete_settling)
    end
```

### Stream lifecycle

1. `open()` first checks `TurnCleanupSupervisor` capacity, then computes a wall-clock deadline from `turn_timeout_seconds` (default 1800) and calls `TurnLifecycle.begin()` inside `asyncio.timeout_at`. A claim/create timeout becomes `TurnPreparationTimeoutError`, which the route turns into an ordinary HTTP error.
2. A `ReplayTurn` short-circuits: the coordinator replays `RunStarted(delivery="replay")`, a `Status("replay", ...)` marker, every projected part, and `RunCompleted(delivery="replay")` with the stored checkpoint version.
3. An `ExecuteTurn` gets a heartbeat before preparation starts. Preparation races heartbeat loss with `asyncio.wait(FIRST_COMPLETED)`; a lost claim cancels preparation, submits claim-loss cleanup, and raises `TurnLifecycleUnavailableError`.
4. `_execute_traced()` iterates the runner stream. Each `anext` is raced against heartbeat loss. Runner events pass through `_with_trace_id`, which attaches the MLflow trace id only to `RunStarted`/`RunCompleted` details when tracing policy allows it.
5. After the stream ends, `stream.outcome` decides the settlement path. Timeout or cancelled outcomes go through `lifecycle.settle()`; success, failure, and unknown outcomes go through `lifecycle.finish()` in a shielded finalization task raced against heartbeat loss and the remaining execution deadline.
6. On a `CommittedTurnReceipt`, the projector's `live_suffix` mode re-emits only `ArtifactPart`, `UsagePart`, `StructuredResultPart`, and `TextPart` before the terminal event, so the client sees `artifact.created*` then exactly one `run.completed`.

### Failure and cancellation paths

- Preparation cancellation, timeout, or generic failure: the coordinator stops the heartbeat and settles the claim itself with `lifecycle.finish(start, TurnFailure(...))` inside `_shield_cleanup`, which completes owned side effects even through repeated caller cancellation.
- Client disconnect (`GeneratorExit`/`CancelledError`) mid-stream: settle as `cancelled`, hand cleanup to the supervisor, and re-raise.
- Mid-stream exception: settle via `_finish_with_trace()` with code `execution_failed` and yield the terminal; if even settlement fails, fall back to `RunFailed(code="unavailable", message="Turn failed")`.

### Terminal event sanitization

`_terminal()` maps receipts to public messages without leaking internals. Only these messages survive: `"Turn could not be prepared"` (`preparation_failed`), `"Turn could not be committed"` (`commit_failed`), `"Turn output is too large"`, `"Turn output is invalid"`, and the default `"Turn failed"`. Everything else is folded into `execution_failed` with `"Turn failed"`.

## Heartbeat and claim loss

`_start_heartbeat()` refreshes the durable claim through `lifecycle.heartbeat()` every `heartbeat_seconds`, with a stale window of `max(3 * interval, stale_after_seconds)`.

- A `TurnLifecycleUnavailableError` or `TurnStateError` from heartbeat immediately revokes `RunAuthority` (`src/fleet_rlm/chat/run_authority.py`) and sets the lost event.
- Transient persistence errors retry with backoff inside the stale window; expiry revokes authority.
- On claim loss the coordinator yields `RunFailed(code="unavailable", message="Turn failed")`, submits a detached cleanup job that calls `lifecycle.revoke_claim()` (failure code `stale_claim`), invokes the optional `claim_loss_fence(session_id)`, releases resources, and calls `complete_settling()`.

Heartbeats stop in a `finally` block, so they never outlive the stream.

## Cleanup

All non-cancellable work after terminal delivery goes to `TurnCleanupSupervisor` (`src/fleet_rlm/chat/turn_cleanup.py`), a bounded (default 8 jobs) detached owner that keeps strong references until cleanup really finishes. `_submit_cleanup()` closes the runner stream, awaits `wait_owned()`, shields any in-flight finalization, closes prepared resources (interpreter lease release, staged attachment removal), and only then calls `complete_settling()` so the retained claim is released after owned cleanup has completed. Coordination itself always closes `PreparedTurn` resources if cleanup was not handed off.

## Integration points

- Inbound: `src/fleet_rlm/api/routes/turns.py` calls `open()` and streams the `OpenedTurnStream` through `src/fleet_rlm/api/sse.py`.
- Tracing: `turn_trace`, `turn_phase_span`, and `annotate_trace_io` from `src/fleet_rlm/observability/turn_tracing.py` wrap prepare, settlement, and cleanup; a cancelled or failed stream annotates the root span but never alters control flow.
- Lifecycle: every durable transition is delegated; the coordinator never calls `transition_claim` directly.

## Entry points for modification

- Change event ordering or terminal mapping: `_execute_traced()` and `_terminal()` in `src/fleet_rlm/chat/turn_coordinator.py`.
- Change heartbeat cadence: `heartbeat_seconds`/`stale_after_seconds` on `TurnLifecycleService` construction.
- Change cleanup bounds: `TurnCleanupSupervisor(max_jobs=...)` in `src/fleet_rlm/chat/turn_cleanup.py`.

## Related pages

- [Turn pipeline](systems--turn-pipeline), package overview and claim state machine
- [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit), what `finish()` and `settle()` do
- [Preparation](systems--turn-pipeline--preparation), how `PreparedTurn` is built
- [Idempotency and cancellation](features--idempotency-cancellation), operator-facing semantics
