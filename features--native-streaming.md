# Native streaming

Active contributors: Zachary BENSALEM, Zochory

## Purpose

Operators watch a Turn think while it happens: per-iteration reasoning, the exact code the RLM sends to the Daytona interpreter, and bounded execution output stream over SSE into the pi-tui client in real time. This is Fleet's own observation path, not DSPy's `verbose` flag. The wire vocabulary is the canonical event set described in [Runtime events](primitives--runtime-events); the client side is [Fleet TUI SSE pipeline](applications--fleet-tui--sse-pipeline).

## How it works

### Observation at the interpreter boundary

`src/fleet_rlm/rlm/runner.py` executes one fresh `dspy.RLM` per Turn. Rather than waiting for the finished prediction, it binds an observer into the caller-owned Daytona interpreter through `bind_native_rlm_observer` in `src/fleet_rlm/rlm/dspy_contract.py` (a DSPy `BaseCallback`, `_RLMTraceCallback`), and wraps host tools with `observe_tool` from `src/fleet_rlm/rlm/tool_observer.py`. Each interpreter action produces live details in `src/fleet_rlm/rlm/events.py`:

- `RLMReasoning`, `RLMCode`, `RLMOutput` all carry `step`, a per-step `stream_id`, and `is_delta` / `is_final` flags. Long reasoning, code, and output are emitted as bounded deltas under one stable stream identity per step, so the TUI can append into one growing card instead of repainting.
- Public text is truncated through `rlm/sanitize.py`; the Turn's `max_output_chars` budget bounds what the interpreter returns.

Host-side tool activity (filesystem, memory, recursive `rlm_query`) streams separately through `ToolStarted` / `ToolCompleted` / `ToolFailed` views that expose only bounded allowlisted metadata.

### Trajectory reconciliation

Live observation is best-effort: observability must never slow or alter execution, so gaps are expected. When the native call completes, `normalize_prediction_trajectory` projects DSPy's immutable `REPLHistory` into canonical `TrajectoryStep`s, and `reconcile_trajectory` in `src/fleet_rlm/rlm/trajectory_projection.py` merges them with the live stream:

- Matching is on (type, step, stream_id, public text), ignoring `is_delta`/`is_final` flag drift.
- A canonical full-text row that matches a live row preserves the live `stream_id` and is marked `is_final` with `is_delta=False`, closing one stream rather than duplicating it.
- The interpreter may run a host bootstrap capsule before DSPy's first action; reconciliation aligns canonical details to those earlier observed steps by exact payload match, so setup actions are updated in place instead of emitted twice.
- Genuinely missing iterations (unobserved steps) are filled from the trajectory, which is also how gaps or corrections in the live view heal after completion.

### Why `dspy.RLM(verbose=…)` is not enough

DSPy's `verbose` writes progress to host loggers. It is useful for development, but it is host-logger-only: it is not a typed stream, carries no stable stream identities or bounded deltas, cannot be projected into SSE chunks or the canonical vocabulary, and in benchmark profiles it is turned off (`verbose = false`) to keep host logs free of model-generated output. Operator evidence therefore always flows RuntimeEvents → SSE → TUI; `verbose` remains a side channel for the host operator only.

### Bounded repair instead of hard stops

The Daytona interpreter (`src/fleet_rlm/daytona/interpreter.py`, with output classification in `daytona/interpreter_output.py`) returns corrective feedback on recoverable mistakes rather than terminating the Run: empty or oversized code gets a direct repair message, and a repeated identical action that makes no progress gets one bounded repair (category `no_progress`). A second consecutive identical repeat raises `RunNoProgressError` (`src/fleet_rlm/rlm/errors.py`) and terminates the Turn; any different action resets the counter. Repair feedback is itself a public, bounded observation, so the operator sees the model recover in the stream.

```mermaid
graph LR
    rlm["fresh dspy.RLM (rlm/runner.py)"] --> interp["Daytona interpreter (daytona/interpreter.py)"]
    interp --> observer["bind_native_rlm_observer (rlm/dspy_contract.py)"]
    observer --> details["RLMReasoning/RLMCode/RLMOutput deltas (rlm/events.py)"]
    details --> sse["api/sse.py + api/ui_stream.py chunks"]
    sse --> tui["pi-tui live projection"]
    pred["completed prediction trajectory"] --> recon["reconcile_trajectory (rlm/trajectory_projection.py)"]
    recon --> gaps["fill gaps, finalize streams, align setup steps"]
    gaps --> tui
    interp --> repair["bounded repair / RunNoProgressError"]
    repair --> sse
```

## Integration points

- SSE and transport: `src/fleet_rlm/api/sse.py` is the only projector of the public AI SDK UI v1 stream; `src/fleet_rlm/api/ui_stream.py` owns the typed live chunk union.
- Canonical events: live details adapt into the closed vocabulary in `src/fleet_rlm/events/canonical.py`.
- Tracing: the same Turn optionally opens a `fleet_turn` span; see [MLflow tracing](features--mlflow-tracing). Traces never carry the full event stream.
- Turn pipeline: stream settlement and the replay-vs-live distinction are owned by the coordinator and lifecycle; see [Turn execution](features--turn-execution).

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/runner.py` | Executes the fresh RLM, binds observers, publishes events |
| `src/fleet_rlm/rlm/dspy_contract.py` | `_RLMTraceCallback`, `bind_native_rlm_observer`, `normalize_prediction_trajectory` |
| `src/fleet_rlm/rlm/events.py` | `RLMReasoning`/`RLMCode`/`RLMOutput` with stream identities and delta flags |
| `src/fleet_rlm/rlm/trajectory_projection.py` | `reconcile_trajectory`, canonical projection, setup-step alignment |
| `src/fleet_rlm/daytona/interpreter.py` | Action execution, bounded repair feedback, `RunNoProgressError` trigger |
| `src/fleet_rlm/api/sse.py` / `src/fleet_rlm/api/ui_stream.py` | Public SSE chunk projection and typed stream union |
