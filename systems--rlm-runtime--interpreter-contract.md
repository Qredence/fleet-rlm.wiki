# Interpreter contract
Active contributors: Zachary BENSALEM


Fleet injects a caller-owned interpreter into the native `dspy.RLM` and keeps shutdown responsibility itself. The contract is defined in `src/fleet_rlm/rlm/dspy_interpreter_contract.py` and implemented for production by `src/fleet_rlm/daytona/interpreter.py`. DSPy's public `CodeInterpreter` only requires `tools`, `start`, `execute`, and `shutdown`; Fleet adds the SUBMIT terminate signal, a tool reinjection flag, and bounded corrective feedback on the Daytona adapter.

## Purpose

- Keep the interpreter an execution/lifecycle boundary, not a mirror of DSPy history.
- Guarantee that a missing interpreter fails closed instead of silently using DSPy's default `PythonInterpreter`.
- Give the RLM a single typed terminate signal (`FinalOutput`) for `SUBMIT`.
- Turn recoverable mistakes into bounded repair feedback, and stop only when a repeated action makes no progress.

## Directory layout

The contract spans the RLM-side seam and the Daytona adapter:

```
src/fleet_rlm/rlm/
└── dspy_interpreter_contract.py   # FinalOutput protocol, tool reinjection seam
src/fleet_rlm/daytona/
├── interpreter.py                 # DaytonaCodeInterpreter, repair feedback, backends
├── interpreter_output.py          # stdout delta replay and stream closure
├── dspy_sync_bridge.py            # sync view over async sandboxes
├── http_broker.py                 # HTTP-in-sandbox host-tool/SUBMIT mediation
└── broker_source.py               # SUBMIT setup code and final payload extraction
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | `CodeInterpreter` adapter with `start`/`execute`/`shutdown` and SUBMIT mediation |
| `wrap_final_output` / `is_final_output` | `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | Wrap and recognize DSPy's `FinalOutput` terminate signal |
| `needs_tool_reinjection` | `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | Decides when tools and SUBMIT must be re-registered for an inject cycle |
| `_RepairFeedback` | `src/fleet_rlm/daytona/interpreter_output.py` | Private bounded repair message that never leaks into public frames |
| `InProcessInterpreterBackend` | `src/fleet_rlm/daytona/interpreter.py` | Offline shared-namespace backend for tests and diagnostics |
| `_SandboxProcessBackend` + HTTP broker | `src/fleet_rlm/daytona/interpreter.py` | Live Daytona execution with a persistent sandbox namespace |

## Injection seam

DSPy's `_inject_execution_context` runs on every `forward`/`acall` when an interpreter is provided:

1. `interpreter.tools.update(execution_tools)` (fresh `llm_query`, `llm_query_batched`, user tools each call).
2. If the interpreter has `output_fields`, assign the signature output metadata.
3. If it has `_tools_registered`, reset it to `False`.

`dspy_interpreter_contract.py` owns the adapter side of that contract: `copy_output_fields` returns an independent copy, `initial_tools_registered()` is `False`, `needs_tool_reinjection(tools_registered, http_broker_ready)` returns `True` when tools are not registered or the broker has not started, and `mark_tools_registered()` flips the flag after binding. `wrap_final_output` and `is_final_output` wrap and recognize DSPy's `FinalOutput` terminate signal; `PUBLIC_FINAL_OUTPUT_LABEL = "FINAL submitted"` is the public label for a successful submit.

## Caller-owned lifecycle

The runner calls `await rlm.acall(interpreter, **named_inputs)` with the interpreter as the first positional argument. DSPy injects execution context into it but does not shut it down. Fleet owns shutdown. `build_native_rlm` in `src/fleet_rlm/rlm/dspy_contract.py` passes `interpreter_factory=_missing_caller_owned_interpreter`, which raises `RLMConfigError` if any path would create DSPy's default interpreter. `RLMRunner._native_call_args` raises the same error when a native RLM runs without a configured interpreter.

```mermaid
graph TD
    R[RLMRunner<br/>src/fleet_rlm/rlm/runner.py] -->|acall interpreter, **named_inputs| D[Fresh dspy.RLM]
    D -->|inject execution context<br/>tools + output_fields| I[DaytonaCodeInterpreter<br/>src/fleet_rlm/daytona/interpreter.py]
    I -->|start + execute| B{Backend}
    B -->|offline seam| INP[InProcessInterpreterBackend<br/>shared namespace, host tools]
    B -->|live| SB[_SandboxProcessBackend + HTTP broker<br/>sandbox broker process]
    I -->|repeated no-progress| NP[RunNoProgressError]
    I -->|recoverable mistake| RF[_RepairFeedback<br/>bounded repair message]
    I -->|SUBMIT| FO[FinalOutput]
    FO --> D --> R
    R -->|RunLifecycle.finish<br/>src/fleet_rlm/chat/run_lifecycle.py| C[Cleanup: interpreter.shutdown]
```

## Corrective feedback rules

The Daytona interpreter returns bounded repair feedback instead of stopping on recoverable mistakes:

- **Empty or oversized code**: no executable code returns a direct repair message (`empty_code`); code over the intermediate action cap (12,000 characters) returns a size repair message (`code_too_large`). Both come back to the RLM as `_RepairFeedback`, a private type that never leaks into public frames.
- **Repeated identical action**: the interpreter fingerprints `(normalized_code, result)`. One bounded `no_progress` repair is issued on the first consecutive repeat; a second consecutive identical action raises `RunNoProgressError`, which terminates the Turn with the public message "Turn stopped after repeated tool calls made no progress". Any different action resets the counter.
- **Execution errors**: `_RepairFeedback` with the error category (`SyntaxError`, `NameError`, and so on) and a sanitized message, including bounded stderr.

The tool-level mirror of this rule lives in `src/fleet_rlm/rlm/tool_guards.py`: identical consecutive host-tool calls emit one `tool_no_progress` warning and then fail through `RunNoProgressError`. See [Events and tools](systems--rlm-runtime--events-and-tools).

## RLMOutput deltas and one canonical output part

Each interpreter step opens an output stream with a stable identity (`interpreter:<namespace>:output:<step>`). The public projector in `src/fleet_rlm/daytona/interpreter_output.py`:

- replays stdout as `RLMOutput` delta records (`is_delta=True`, `is_final=False`), hiding the SUBMIT control frame;
- closes the stream with a non-delta final frame for terminal text: `PUBLIC_FINAL_OUTPUT_LABEL` for a submit, a bounded error frame for repair feedback;
- keeps the final flush idempotent so already-streamed content is never repeated, and drops straggler deltas after a terminal frame closed the stream.

After the run completes, `src/fleet_rlm/rlm/trajectory_projection.py` reconciles these live details against the canonical DSPy `Prediction.trajectory`. Rows with an identical public payload keep their position and only receive canonical flags; a differing same-step detail is replaced and re-emitted with the same stable step id so the TUI upserts one card. The durable projection ends with one canonical output part per step, never duplicates.

## Backends

`DaytonaCodeInterpreter` works with two backends behind a narrow `InterpreterBackend` protocol:

- `InProcessInterpreterBackend` (`src/fleet_rlm/daytona/interpreter.py`): offline seam with a shared Python namespace, direct host-tool binding, and a SUBMIT setup block; used by deterministic tests and diagnostics.
- `_SandboxProcessBackend` plus `src/fleet_rlm/daytona/http_broker.py`: live Daytona execution. Generated code runs inside the sandbox broker process with a persistent namespace; host tools and SUBMIT are mediated over HTTP-in-sandbox with host-side polling. The sync view over async sandboxes comes from `src/fleet_rlm/daytona/dspy_sync_bridge.py`.

`bind_context_capsule` binds the host-created attachment manifest (sha256-pinned) before the RLM starts, and `drain_context_accesses` reports which staged attachments the code actually read. The volume is the durable boundary, so failed Runs and sandbox replacement leave workspace state intact; see [Daytona runtime](systems--daytona-runtime).

## Integration points

- The [Turn pipeline](systems--turn-pipeline) acquires the interpreter lease and passes it through `RLMExecutionContext.execution.interpreter`; the runner binds it as the positional `acall` argument and owns shutdown.
- The [DSPy contract](systems--rlm-runtime--dspy-contract) supplies the fail-closed `interpreter_factory` so no default interpreter can be created.
- `bind_context_capsule` and `drain_context_accesses` connect to staged Attachments and volume preparation from the [Daytona runtime](systems--daytona-runtime).
- Recursive children reuse the same interpreter adapter through `build_child_runtime_factory` in `src/fleet_rlm/daytona/recursive_child_runtime.py`; see [Recursive calls](systems--rlm-runtime--recursive-calls).

## Entry points for modification

- Change repair thresholds (empty code, intermediate code cap) or the no-progress rule: `src/fleet_rlm/daytona/interpreter.py`.
- Change output delta replay or stream closure: `src/fleet_rlm/daytona/interpreter_output.py`.
- Change tool/SUBMIT reinjection decisions: `src/fleet_rlm/rlm/dspy_interpreter_contract.py`.
- Change broker behavior: `src/fleet_rlm/daytona/http_broker.py` and `src/fleet_rlm/daytona/broker_source.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | FinalOutput protocol, tool reinjection seam, output-field copies |
| `src/fleet_rlm/daytona/interpreter.py` | `DaytonaCodeInterpreter`, repair feedback, backends, bindings |
| `src/fleet_rlm/daytona/interpreter_output.py` | Stdout delta replay, stream closure, final flush, private repair type |
| `src/fleet_rlm/daytona/dspy_sync_bridge.py` | Synchronous view over async Daytona sandboxes |
| `src/fleet_rlm/daytona/http_broker.py` | HTTP-in-sandbox host-tool and SUBMIT mediation |
| `src/fleet_rlm/daytona/broker_source.py` | SUBMIT setup code and final-payload extraction |
| `src/fleet_rlm/rlm/trajectory_projection.py` | Live/canonical reconciliation to one output part |
| `src/fleet_rlm/rlm/tool_guards.py` | No-progress guard mirror for host Tools |

Unit coverage includes `tests/unit/backend/rlm/test_dspy_interpreter_contract.py`, `tests/unit/backend/daytona/test_interpreter_observation.py`, and `tests/contracts/backend/test_host_tool_submit_binding.py`. Related: [DSPy contract](systems--rlm-runtime--dspy-contract), [RLM runtime overview](systems--rlm-runtime).
