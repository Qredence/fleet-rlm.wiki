# Interpreter contract
Active contributors: Zachary BENSALEM

Fleet gives native DSPy RLMs a caller-owned interpreter. The public protocol
comes from DSPy's `CodeInterpreter` and is isolated behind
`src/fleet_rlm/rlm/dspy_interpreter_contract.py`.
Fleet's adapter supplies `tools`, `start()`, `execute()`, and `shutdown()`;
`src/fleet_rlm/rlm/runner.py`
supplies the instance positionally to `rlm.acall()`.

## Injection cycle

The released DSPy RLM also probes custom interpreter state during execution
context injection. Fleet's documented adapter contract accounts for three
operations:

1. DSPy updates `interpreter.tools` with execution Tools.
2. If present, DSPy assigns Signature output metadata to
   `interpreter.output_fields`.
3. If present, DSPy sets `_tools_registered = False`.

`DaytonaCodeInterpreter` therefore re-registers host Tool wrappers and the
`SUBMIT` binding whenever the registration flag is false or the HTTP broker is
not ready. Output-field metadata is defensively copied before it enters
interpreter state. The registration helpers are tested independently so this
private DSPy probe does not leak into the rest of the runtime.

```mermaid
sequenceDiagram
    participant R as native dspy.RLM
    participant I as DaytonaCodeInterpreter
    participant B as InProcess backend or HTTP broker
    participant H as Fleet host

    R->>I: inject execution Tools + output_fields
    I->>B: bind wrappers and SUBMIT
    R->>I: execute(code, variables)
    I->>B: run persistent Python cell
    B->>H: host Tool request, if any
    H-->>B: bounded result or sanitized error
    B-->>I: stdout, repair feedback, or FinalOutput
    I-->>R: output text, repair feedback, or FinalOutput
```

## Stateful execution and SUBMIT

`src/fleet_rlm/daytona/interpreter.py`
keeps one Python namespace for the interpreter lifetime. Variables created by
one action are available to later actions in the same Run. The in-process
backend is the deterministic private-test implementation; live Daytona uses a
co-located HTTP broker whose server process owns the persistent namespace.

`SUBMIT` is installed from
`src/fleet_rlm/daytona/broker_source.py`
using the declared output fields. A successful submission is wrapped in
DSPy's public `FinalOutput` type. Fleet's stable public label is `FINAL
submitted`; the private broker marker and repair feedback are not exposed as
ordinary user-facing output.

The interpreter emits step-boundary observations for each execution:
`StepStarted`, bounded `RLMCode`, streamed or flushed `RLMOutput`, and
`StepFinished`. Stdout is capped and projected through
`src/fleet_rlm/daytona/interpreter_output.py`.
The projector hides the exact private SUBMIT frame, avoids duplicate terminal
flushes, and closes an output stream against late backend callbacks.

Generated code is normalized and bounded before execution. Backend exceptions
become repair feedback when the action can continue; provider and lifecycle
failures are mapped to sanitized Daytona errors. Async host Tool results are
rejected at this synchronous interpreter boundary.

## Host Tool mediation

In-process execution binds validated wrappers directly. Live Daytona starts an
HTTP-in-sandbox broker through
`src/fleet_rlm/daytona/http_broker.py`.
The broker polls pending requests, dispatches host Tools in bounded worker
threads, and returns JSON-compatible results or sanitized errors. Tool
arguments cross the broker by keyword name; this matches DSPy's interpreter
Tool invocation contract.

Daytona SDK objects are asynchronous and loop-affine. The RLM itself runs on a
worker thread, so `_SyncDaytonaSandbox` in
`src/fleet_rlm/daytona/interpreter.py`
posts allowlisted SDK calls to the composition service loop and blocks only on
that bridge. Calling the synchronous bridge from its owning event loop fails
closed. The bridge is tombstoned when its interpreter is closed, preventing
late work after resource release.

## Lifecycle ownership

The interpreter factory belongs to Run preparation, but the
caller-provided interpreter remains owned by Fleet. DSPy does not shut it down
and the RLM module does not retain a shared interpreter. Normal Run cleanup
calls `shutdown()` after execution; child leases request strict broker cleanup.
Shutdown stops the broker, closes backend resources, and can surface a cleanup
failure to the recursive runtime.

This ownership rule prevents Python state, host Tool bindings, broker sessions,
and Daytona Sandbox handles from crossing Turn boundaries. See
[DSPy contract](systems--rlm-runtime--dspy-contract), [Daytona runtime](systems--daytona-runtime),
and [recursive calls](systems--rlm-runtime--recursive-calls).

## Tests

- `tests/unit/backend/rlm/test_dspy_interpreter_contract.py`
- `tests/unit/backend/daytona/test_interpreter_observation.py`
- `tests/unit/backend/daytona/test_interpreter_output_cap.py`
- `tests/contracts/backend/test_dspy_rlm_constructor.py`
