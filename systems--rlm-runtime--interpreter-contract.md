# Interpreter contract

`src/fleet_rlm/rlm/dspy_interpreter_contract.py` records how stock `dspy.RLM` interacts with a custom code interpreter: the `_inject_execution_context` reinjection cycle, and the `FinalOutput` signal that terminates a run when the model calls `SUBMIT`. Interpreter adapters (Daytona's and tests') implement against this module instead of reading DSPy internals.

## Purpose

Public `CodeInterpreter` only requires `tools`, `start`, `execute`, and `shutdown`. Stock `dspy.RLM` additionally probes custom interpreters during `_inject_execution_context`:

1. `interpreter.tools.update(execution_tools)`
2. If `hasattr(interpreter, "output_fields")`: assign signature output metadata
3. If `hasattr(interpreter, "_tools_registered")`: set `_tools_registered = False`

When that flag reads false, or the adapter's HTTP broker has not yet been started for this reinjection cycle, the adapter must re-register host tools and `SUBMIT` before executing model code.

## Key abstractions

| Abstraction | Contract |
|---|---|
| `FinalOutput` (re-exported from `dspy.primitives.code_interpreter`) | The pinned terminate signal type |
| `PUBLIC_FINAL_OUTPUT_LABEL = "FINAL submitted"` | The public label for a submitted final answer |
| `copy_output_fields` | Defensive copy of signature output metadata for interpreter state |
| `initial_tools_registered()` | Returns `False`, the registration flag before the first reinjection |
| `needs_tool_reinjection(tools_registered, http_broker_ready)` | True when tools/SUBMIT must be (re)registered for this cycle |
| `mark_tools_registered()` | Returns `True` after tools and SUBMIT are bound |
| `wrap_final_output(value)` | Wrap a SUBMIT payload into `FinalOutput` |
| `is_final_output(value)` | Detect a successful SUBMIT signal returned by `execute()` |

## How it works

```mermaid
sequenceDiagram
    participant RLM as dspy.RLM
    participant INT as Interpreter adapter
    RLM->>INT: tools.update(execution_tools)
    RLM->>INT: output_fields = signature outputs
    RLM->>INT: _tools_registered = False
    INT->>INT: needs_tool_reinjection? register host tools + SUBMIT
    RLM->>INT: execute(code)
    INT-->>RLM: FinalOutput(value) on SUBMIT, else output text
```

`execute()` returns ordinary interpreter output text per step. When the model's code calls `SUBMIT(...)`, the adapter wraps the payload with `wrap_final_output`; the runner detects termination with `is_final_output`. Deno passes `interpreter=None` so DSPy creates its own default Deno/Pyodide interpreter, which follows DSPy's built-in path instead.

## Integration points

- `src/fleet_rlm/daytona/interpreter.py` (`DaytonaCodeInterpreter`) implements this Protocol and owns the Daytona HTTP broker lifecycle; see [Daytona runtime](systems--daytona-runtime).
- `src/fleet_rlm/rlm/provider_probe.py` uses the in-process backend of the same adapter for its startup protocol probe.
- `src/fleet_rlm/rlm/runner.py` and `recursive_calls.py` detect `typed_submit` termination versus `native_extraction_fallback` via the `final_reasoning` marker after this contract completes.

## Entry points for modification

- New interpreter backends: implement the public surface plus the three inject probes above, gated by `needs_tool_reinjection`; never persist SUBMIT payloads beyond the Turn.
- SUBMIT semantics changes (for example multiple output fields) belong here and in the adapter together, keeping `FleetRLMSignature`'s "exactly one typed SUBMIT" instruction aligned.

Related: [RLM runtime](systems--rlm-runtime), [DSPy contract](systems--rlm-runtime--dspy-contract), [Daytona runtime](systems--daytona-runtime).
