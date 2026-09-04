# Events and tools
Active contributors: Zachary BENSALEM, Zochory


## Purpose

The RLM event boundary carries live observations without replacing DSPy's
native trajectory. `src/fleet_rlm/rlm/events.py` owns the closed Runtime Event
vocabulary, observation wrappers, and trajectory reconciliation.
`src/fleet_rlm/rlm/runtime.py` owns per-run integrity and no-progress guards.
`src/fleet_rlm/rlm/result.py` owns public-value sanitization, while
`src/fleet_rlm/tool_events.py` defines the public projection view for a host
tool.

## Directory layout

```text
src/fleet_rlm/rlm/
├── events.py       # RuntimeEvent detail types, recorder, observers, reconciliation
├── runtime.py      # RunIntegrityLedger, ToolProgressGuard, RunToolGuards
├── result.py       # public text/value validation
└── recursion.py    # content-free delegation metrics

src/fleet_rlm/tool_events.py # ToolEventView and ToolObserver protocols
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `RuntimeEvent` | `src/fleet_rlm/rlm/events.py` | Sequenced immutable delivery envelope. |
| `EventRecorder` | `src/fleet_rlm/rlm/events.py` | Assigns sequence and rejects detail after a terminal event. |
| `observe_tool()` | `src/fleet_rlm/rlm/events.py` | Validates and wraps host tools with public projections and guards. |
| `ToolEventView` | `src/fleet_rlm/tool_events.py` | Host-owned input/output projection; metadata-only is the safe default. |
| `reconcile_trajectory()` | `src/fleet_rlm/rlm/events.py` | Merges the completed native trajectory into live details. |
| `RunIntegrityLedger` | `src/fleet_rlm/rlm/runtime.py` | Tracks required workspace targets until verified repair. |
| `ToolProgressGuard` | `src/fleet_rlm/rlm/runtime.py` | Detects consecutive identical tool actions with no progress. |
| `DelegationMetrics` | `src/fleet_rlm/rlm/recursion.py` | Content-free role/depth call and token counters. |

## How it works

```mermaid
graph TD
    Interpreter["Daytona interpreter"] --> Relay["worker event relay"]
    Tools["observed host tools"] --> Relay
    Callback["_RLMReasoningCallback"] --> Relay
    Relay --> Recorder["EventRecorder"]
    Recorder --> SSE["SSE and TUI projection"]
    Native["Prediction.trajectory"] --> Reconcile["reconcile_trajectory"]
    Recorder --> Reconcile
    Reconcile --> Recorder
```

`EventRecorder` assigns a strictly increasing sequence and allows one terminal
detail only. Runtime Events are transport-neutral; `src/fleet_rlm/api/sse.py`
owns the public SSE projection.

`observe_tool()` creates a fresh `dspy.Tool` around each host tool. It validates
arguments before execution, emits `ToolStarted` and `ToolCompleted` or
`ToolFailed`, applies the tool's `ToolEventView`, and opens a fail-soft tool
trace. Async host tools are rejected because the Daytona bridge is synchronous
at the interpreter boundary.

`RunIntegrityLedger` extracts explicit workspace obligations from the request.
Failed writes, appends, edits, and deletes remain unresolved until a verified
repair completes. The runner rejects success while a required target is
unresolved. `ToolProgressGuard` emits one bounded warning for an identical
repeat and raises `RunNoProgressError` on the second consecutive identical
no-progress call.

The live stream and native trajectory can race. `reconcile_trajectory()` builds
canonical step details from the normalized `Prediction.trajectory`, fills
missing brackets, aligns setup-consumed step numbers, and re-emits changed
payloads as upserts rather than duplicate streams. Final-output text is masked
with the public `FINAL submitted` label.

Ordinary detail events travel through a bounded worker relay. Durable step and
tool lifecycle signals are retained even if the ordinary detail cap is reached;
overflow becomes one bounded warning. Child prompts, answers, code, and
provider responses remain private. Recursion exposes only status and aggregate
metrics.

## Integration points

- Preparation supplies tools and `ToolEventView` projections through
  `RLMExecutionSpec`; see [Preparation](systems--turn-pipeline--preparation).
- `TurnRuntime` consumes the stream and projects committed suffix events; see
  [Turn pipeline](systems--turn-pipeline).
- SSE and TUI adapters consume the canonical vocabulary; see
  [Runtime Events](primitives--runtime-events).
- Tracing uses bounded projections; see [Observability](systems--observability).

## Entry points for modification

- Add an event kind in `events.py`, then update SSE and TUI projections.
- Expose a tool payload only by assigning an explicit `ToolEventView` during
  preparation.
- Change workspace integrity or no-progress semantics in `runtime.py`.
- Change trajectory merge rules in `events.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/events.py` | Event vocabulary, observation, and reconciliation |
| `src/fleet_rlm/rlm/runtime.py` | Tool guards and event stream ownership |
| `src/fleet_rlm/rlm/result.py` | Public text and declared-value safety |
| `src/fleet_rlm/rlm/recursion.py` | Delegation evidence |
| `src/fleet_rlm/tool_events.py` | Public tool projection types |
