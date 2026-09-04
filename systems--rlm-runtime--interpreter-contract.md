# Interpreter contract
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Fleet's certified DSPy seam is split between
`src/fleet_rlm/rlm/_dspy_compat.py` and the Daytona implementation. The
compatibility module records the exact injection, `CodeInterpreter`, and
`FinalOutput` behavior. `src/fleet_rlm/daytona/interpreter.py` and
`src/fleet_rlm/daytona/broker.py` implement it without letting DSPy own the
interpreter lifecycle.

## Directory layout

```text
src/fleet_rlm/rlm/
└── _dspy_compat.py       # DSPy probes, bindings, FinalOutput, corrective adapter

src/fleet_rlm/daytona/
├── broker.py             # sync bridge, HTTP broker, SUBMIT mediation
├── interpreter.py        # DaytonaCodeInterpreter and execution backends
├── interpreter_output.py # bounded stdout and repair projection
└── errors.py             # sanitized provider failure mapping
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `CodeInterpreter` / `FinalOutput` | `src/fleet_rlm/rlm/_dspy_compat.py` | Re-exported DSPy public protocol types used by Fleet's adapter. |
| `copy_output_fields()` | `src/fleet_rlm/rlm/_dspy_compat.py` | Copies output metadata before it enters interpreter state. |
| `needs_binding_refresh()` | `src/fleet_rlm/rlm/_dspy_compat.py` | Detects a new execution-tool generation or an unready broker. |
| `wrap_final_output()` / `is_final_output()` | `src/fleet_rlm/rlm/_dspy_compat.py` | Create and recognize the typed final-output sentinel. |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | Caller-owned `CodeInterpreter` implementation with bounded execution. |
| `SyncBridgeDispatcher` | `src/fleet_rlm/daytona/broker.py` | Posts SDK coroutines from the DSPy worker to the composition loop. |
| `DaytonaHttpToolBroker` | `src/fleet_rlm/daytona/broker.py` | Mediates host tools and typed `SUBMIT` through the Sandbox preview. |

## How it works

### Injection

The certified DSPy release probes a custom interpreter when execution begins:

1. `interpreter.tools.update(execution_tools)` re-registers the current host
   tools.
2. `output_fields` receives a copy of signature output metadata when the
   interpreter exposes that attribute.
3. `_tools_registered` is reset when present so the next action rebinds tools.

`needs_binding_refresh()` tracks the generation and broker readiness without
duplicating DSPy's native history. The release guard in
`_dspy_compat.py` protects these exact names and ordering.

### Caller-owned lifecycle

`build_native_rlm()` installs `daytona_provider_contract` as a fail-closed
factory. Fleet invokes `await rlm.acall(interpreter, **named_inputs)` and the
Turn or child runtime closes the interpreter. DSPy never shuts down the
provider runtime.

The Daytona SDK is async and loop-affine while the DSPy interpreter port is
synchronous. `SyncBridgeDispatcher` posts SDK work to the composition loop
with `asyncio.run_coroutine_threadsafe`. Calls made from the owning loop fail
fast instead of deadlocking. The dispatcher is composition-owned and its
identity-checked teardown prevents one composition from invalidating another.

### Corrective feedback

`DaytonaCodeInterpreter` returns bounded repair feedback for empty or oversized
code and repeated no-progress actions. A second consecutive identical
no-progress action raises `RunNoProgressError`. Intermediate output is
head-tail truncated, and the private `SUBMIT` frame is omitted from public
stdout. Provider errors are mapped through
`src/fleet_rlm/daytona/errors.py`.

## Integration points

- `RLMRunner` drives `acall` and supplies the interpreter; see
  [RLM runtime](systems--rlm-runtime).
- Daytona provisioning supplies the Sandbox and broker; see
  [Daytona runtime](systems--daytona-runtime).
- Public projection is reconciled in
  [Events and tools](systems--rlm-runtime--events-and-tools).

## Entry points for modification

- Update `_dspy_compat.py` and the exact version guard for a DSPy change.
- Update interpreter limits and repair behavior in
  `src/fleet_rlm/daytona/interpreter.py`.
- Update broker wire or bridge behavior in
  `src/fleet_rlm/daytona/broker.py`.
- Keep public output projection in `interpreter_output.py` and the Runtime
  Event contract synchronized.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/_dspy_compat.py` | Certified DSPy injection and final-output contract |
| `src/fleet_rlm/daytona/broker.py` | Sync/async bridge and host-tool broker |
| `src/fleet_rlm/daytona/interpreter.py` | DSPy-facing code interpreter |
| `src/fleet_rlm/daytona/interpreter_output.py` | Bounded stdout and repair projection |
| `src/fleet_rlm/daytona/errors.py` | Sanitized provider failures |
