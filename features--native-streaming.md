# Native streaming
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Fleet streams RLM reasoning, generated code, bounded interpreter output, and
host-tool activity while a Turn runs. This is a typed Runtime Event path
through SSE into the pi-tui client, not DSPy's `verbose` logger output.

## How it works

`src/fleet_rlm/rlm/runtime.py` runs the native RLM worker and relays details.
`bind_native_rlm_observer()` and the RLM callbacks live in
`src/fleet_rlm/rlm/_dspy_compat.py`. `observe_tool()` in
`src/fleet_rlm/rlm/events.py` wraps host tools. The event types
`RLMReasoning`, `RLMCode`, and `RLMOutput` carry bounded step text with stable
stream identities and delta/final flags.

The Daytona interpreter emits step and output details as actions execute.
`ToolStarted`, `ToolCompleted`, and `ToolFailed` expose only the allowlisted
metadata selected by `ToolEventView`. Public text is bounded and sanitized;
the private typed `SUBMIT` frame is never emitted as stdout.

When the native call completes, `normalize_prediction_trajectory()` in
`src/fleet_rlm/rlm/result.py` reads DSPy's public trajectory projection.
`reconcile_trajectory()` in `src/fleet_rlm/rlm/events.py` fills missing live
details, aligns setup steps, and re-emits changed payloads as updates rather
than duplicate streams. DSPy's native `REPLHistory` remains authoritative.

```mermaid
graph LR
    RLM["fresh dspy.RLM"] --> Interpreter["DaytonaCodeInterpreter"]
    Interpreter --> Events["RLM details and tool observations"]
    Callback["_RLMReasoningCallback"] --> Events
    Events --> Recorder["EventRecorder"]
    Recorder --> SSE["api/sse.py"]
    SSE --> TUI["fleet-tui"]
    Trajectory["Prediction.trajectory"] --> Reconcile["reconcile_trajectory"]
    Reconcile --> Recorder
```

`dspy.RLM(verbose=...)` remains a host logging side channel. It has no typed
sequence, stable stream identity, SSE projection, or bounded delta contract.

Recoverable interpreter mistakes produce bounded repair feedback. A second
consecutive identical no-progress action raises `RunNoProgressError`; the
Turn pipeline then emits the closed failure event.

## Integration points

- Canonical details: [Runtime events](primitives--runtime-events).
- RLM implementation: [RLM runtime](systems--rlm-runtime).
- Public projection: [SSE stream](api--sse-stream).
- Client projection: [Fleet TUI SSE pipeline](applications--fleet-tui--sse-pipeline).
- Trace correlation: [MLflow tracing](features--mlflow-tracing).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/runtime.py` | Worker, relay, and stream |
| `src/fleet_rlm/rlm/_dspy_compat.py` | DSPy observer callbacks |
| `src/fleet_rlm/rlm/events.py` | Live details and trajectory reconciliation |
| `src/fleet_rlm/rlm/result.py` | Native trajectory normalization |
| `src/fleet_rlm/daytona/interpreter.py` | Code execution and repair feedback |
| `src/fleet_rlm/api/sse.py` | Public SSE projection |
