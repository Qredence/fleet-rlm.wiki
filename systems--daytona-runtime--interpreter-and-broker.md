# Interpreter and broker
Active contributors: Zachary BENSALEM, Zochory


## Purpose

The DSPy interpreter port is synchronous, while Daytona SDK objects are
asynchronous and loop-affine. `src/fleet_rlm/daytona/interpreter.py` executes
generated code, `broker.py` mediates host tools and `SUBMIT`, and
`interpreter_output.py` bounds public stdout. The same `broker.py` contains
the sync view that safely posts SDK work to the composition loop.

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | Caller-owned DSPy interpreter with persistent execution state. |
| `InProcessInterpreterBackend` | `src/fleet_rlm/daytona/interpreter.py` | Credential-free shared-namespace test backend. |
| `_SandboxProcessBackend` | `src/fleet_rlm/daytona/interpreter.py` | Live Daytona process backend. |
| `BackendExecutionResult` | `src/fleet_rlm/daytona/interpreter.py` | Normalized code result, output, final payload, and error. |
| `DaytonaHttpToolBroker` | `src/fleet_rlm/daytona/broker.py` | Preview-URL broker for host tools and final output. |
| `SyncBridgeDispatcher` | `src/fleet_rlm/daytona/broker.py` | Composition-owned async-to-sync dispatcher. |
| `extract_final_payload()` / `final_output_frame()` | `src/fleet_rlm/daytona/broker.py` | Parse and render marker-bracketed typed output. |
| `_PublicStdoutProjector` | `src/fleet_rlm/daytona/interpreter_output.py` | Removes private final frames from public output. |

## How it works

```mermaid
graph TD
    RLM["native dspy.RLM"] --> Interpreter["DaytonaCodeInterpreter"]
    Interpreter -->|code| Backend["Sandbox or in-process backend"]
    Interpreter --> Broker["DaytonaHttpToolBroker"]
    Broker --> Remote["stdlib broker in Sandbox"]
    Remote --> Pending["pending host calls"]
    Pending --> Host["observed Fleet tools"]
    Remote --> Submit["typed SUBMIT frame"]
    Interpreter --> Output["bounded stdout projector"]
    Output --> Events["RLM output events"]
```

`DaytonaCodeInterpreter` preserves a Python namespace across actions. It
rejects empty or oversized actions with bounded repair feedback, detects
repeated no-progress actions, and raises `RunNoProgressError` on the terminal
repeat. Execution output is bounded by interpreter constants and final-output
frames never appear in public stdout.

For a live Sandbox, `DaytonaHttpToolBroker` uploads and starts the broker
server, authenticates requests with per-Sandbox secrets, registers kwargs-only
host-tool wrappers, and polls `/pending` and `/output`. Host calls execute
under copied Turn and tracing contexts. `SUBMIT` emits a marker-bracketed JSON
frame and raises the private `FleetFinalOutputError`, which the interpreter
turns into the native `FinalOutput` value.

`SyncBridgeDispatcher` owns the only worker-thread path to async SDK objects.
It uses `asyncio.run_coroutine_threadsafe`; a call from the servicing loop
fails fast rather than deadlocking. `tombstone_sync_sandbox()` makes late
calls fail after provider release.

## Integration points

- `RLMRunner` passes the caller-owned interpreter to `dspy.RLM.acall`; see
  [RLM runtime](systems--rlm-runtime).
- `RLMExecutionSpec` supplies observed host tools; see
  [Events and tools](systems--rlm-runtime--events-and-tools).
- `run_environment.py` selects the live Sandbox and context mount; see
  [Daytona runtime](systems--daytona-runtime).

## Entry points for modification

- Interpreter limits and repair semantics: `interpreter.py`.
- Broker protocol, request/output caps, and `SUBMIT`: `broker.py`.
- Public stdout deltas: `interpreter_output.py`.
- Provider error mapping: `errors.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/daytona/interpreter.py` | DSPy-facing execution |
| `src/fleet_rlm/daytona/broker.py` | Tool broker, final output, and sync bridge |
| `src/fleet_rlm/daytona/interpreter_output.py` | Output stream projection |
| `src/fleet_rlm/daytona/errors.py` | Sanitized provider errors |
