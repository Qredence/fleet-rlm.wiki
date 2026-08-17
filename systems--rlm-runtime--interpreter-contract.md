# Interpreter contract

Active contributors: Zachary BENSALEM, Zochory

## Purpose

`src/fleet_rlm/rlm/dspy_interpreter_contract.py` is a small module that holds Fleet's explicit knowledge of DSPy 3.3.x's custom-interpreter injection and `FinalOutput` protocol. It exists so the rules of that protocol are written down once, in code owned by Fleet, instead of being scattered through the Daytona adapter. The concrete interpreter implementation lives behind the Daytona boundary; this page covers the contract side, and [Daytona interpreter and broker](systems--daytona-runtime--interpreter-and-broker) covers the sandbox side.

## Directory layout

```
src/fleet_rlm/rlm/
└── dspy_interpreter_contract.py   # inject/FinalOutput protocol constants and helpers

Cross-cutting counterpart:
src/fleet_rlm/daytona/
├── dspy_sync_bridge.py            # sync view over async Daytona SDK objects
├── interpreter.py                 # Daytona CodeInterpreter adapter (implements this contract)
└── broker_source.py / http_broker.py  # host tool transport into the sandbox
```

## Key abstractions

| Type / function | File | One-line description |
|---|---|---|
| `CodeInterpreter` (re-export) | `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | DSPy's public interpreter surface: `tools`, `start`, `execute`, `shutdown` |
| `FinalOutput` (re-export) | `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | DSPy's pinned terminate signal for a successful `SUBMIT` |
| `initial_tools_registered()` / `mark_tools_registered()` | `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | The two legal values of the `_tools_registered` flag across inject cycles |
| `needs_tool_reinjection()` | `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | True when the adapter must re-register host tools and SUBMIT this cycle |
| `copy_output_fields()` | `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | Deep-copies signature output metadata so interpreter state never aliases Fleet data |
| `wrap_final_output()` / `is_final_output()` | `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | Wrap a SUBMIT payload as `FinalOutput`, and detect one coming out of `execute()` |
| `PUBLIC_FINAL_OUTPUT_LABEL` | `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | Bounded public stand-in (`"FINAL submitted"`) for raw final output text |

## How it works

### The inject seam

Stock `dspy.RLM` in the 3.3 line probes custom interpreters during `_inject_execution_context` with exactly three touches:

1. `interpreter.tools.update(execution_tools)` — the interpreter must accept tool re-registration at any time, not just at startup.
2. If `hasattr(interpreter, "output_fields")`, DSPy assigns signature output metadata; Fleet adapters store an independent copy (`copy_output_fields()`).
3. If `hasattr(interpreter, "_tools_registered")`, DSPy sets `_tools_registered = False`, forcing a reinjection cycle.

`needs_tool_reinjection(tools_registered=..., http_broker_ready=...)` encodes when the adapter must re-register host tools and SUBMIT: whenever the flag is false, or the HTTP broker has not yet been started for this reinjection cycle. This is why the version pin in `assert_dspy_version()` (see [DSPy contract](systems--rlm-runtime--dspy-contract)) exists: these attribute names and probe order are verified against DSPy 3.3 sources and could change silently in another minor line.

### Caller-owned lifecycle

Native RLM construction never accepts an interpreter. Fleet invokes `await rlm.acall(interpreter, **named_inputs)` with the interpreter as the first positional argument, and Fleet or the child lease owns `shutdown()`; DSPy must not shut the interpreter down. The runner enforces this by refusing to pass positional arguments for anything that is not exactly `dspy.RLM` (`_native_call_args` in `src/fleet_rlm/rlm/runner.py`), and `build_native_rlm()` installs a fail-closed `interpreter_factory` so a missing interpreter surfaces as `RLMConfigError` rather than a silently created DSPy default interpreter.

Deterministic test doubles stay keyword-only substitutes: they never receive the positional interpreter, which keeps private tests credential-free while exercising the same keyword input validation.

### Sync bridge

DSPy's interpreter port is synchronous, while Fleet's Daytona composition owns async `AsyncSandbox` objects on the uvicorn loop. `SyncBridgeDispatcher` in `src/fleet_rlm/daytona/dspy_sync_bridge.py` is the explicit transport bridge: each composition owns exactly one dispatcher, worker threads post SDK coroutines to the registered service loop and block until they settle. The dispatcher's identity-checked `clear_loop()` prevents one composition from tombstoning another's loop, and the registered loop never performs nested synchronous waits, so posted coroutines are always serviced. This is a sync view, not a Daytona synchronous client stack; provider authority stays async.

### Corrective feedback

The interpreter returns bounded corrective feedback instead of stopping on recoverable mistakes (policy stated in `src/fleet_rlm/AGENTS.md` and `docs/how-to-guides/dspy-integration.md`, implemented in the Daytona interpreter):

- Empty or oversized intermediate code returns a direct repair message with no backend execution.
- A repeated identical action producing the same result returns one bounded repair ("Repeated interpreter action produced no progress. Choose a different action, use the existing output, or call SUBMIT"). A second consecutive identical repeat raises `RunNoProgressError` from `src/fleet_rlm/rlm/errors.py`, which terminates the Turn with the public message "Turn stopped after repeated tool calls made no progress". Any different action resets the counter, so the model always keeps at least one bounded recovery step.

## Integration points

- Consumed by the runner's invocation path; see [RLM runtime](systems--rlm-runtime).
- Implemented on the provider side by the Daytona interpreter and broker; see [Daytona interpreter and broker](systems--daytona-runtime--interpreter-and-broker).
- Final-output text is masked to `PUBLIC_FINAL_OUTPUT_LABEL` during trajectory projection in `src/fleet_rlm/rlm/trajectory_projection.py`; see [Events and tools](systems--rlm-runtime--events-and-tools).

## Entry points for modification

- Protocol change in a future DSPy version: update the attribute probes documented at the top of `src/fleet_rlm/rlm/dspy_interpreter_contract.py` together with `assert_dspy_version()` and the Daytona adapter.
- Corrective-feedback policy: the repair/no-progress thresholds sit in the Daytona interpreter (`src/fleet_rlm/daytona/interpreter.py`); the terminal error type is `RunNoProgressError` in `src/fleet_rlm/rlm/errors.py`.
- Bridge behavior: `SyncBridgeDispatcher` in `src/fleet_rlm/daytona/dspy_sync_bridge.py`.

## Key source files

| File | Why it matters |
|---|---|
| `src/fleet_rlm/rlm/dspy_interpreter_contract.py` | Single home for the inject/FinalOutput protocol |
| `src/fleet_rlm/daytona/dspy_sync_bridge.py` | Sync-to-async transport bridge for the interpreter port |
| `src/fleet_rlm/daytona/interpreter.py` | Concrete interpreter implementing the contract |
| `src/fleet_rlm/rlm/dspy_contract.py` | `build_native_rlm` fail-closed factory and observer binding |
| `docs/how-to-guides/dspy-integration.md` | Narrative description of the same contract |
