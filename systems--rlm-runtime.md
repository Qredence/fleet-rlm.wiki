# RLM runtime
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/rlm/` is Fleet's native DSPy RLM boundary. It turns a prepared
`RLMExecutionContext` into one fresh `dspy.RLM` invocation, runs it against a
caller-owned interpreter, relays typed Runtime Events, and returns one
validated `RLMOutcome`. The package also owns DSPy compatibility, bounded
recursive children, public result safety, and session-scoped runtime
fingerprints.

Fleet is certified on exactly DSPy `3.3.1`. DSPy owns native
`REPLHistory` and trajectory semantics. Fleet does not reconstruct, compact, or
reset that history; it normalizes the public `Prediction.trajectory` only
after execution.

## Directory layout

```text
src/fleet_rlm/rlm/
├── _dspy_compat.py    # certified DSPy seam, JSON adapter, callbacks, FinalOutput
├── events.py          # Runtime Events, observation, trajectory reconciliation
├── program.py         # DTOs, signatures, LMs, options, native RLM builder
├── recursion.py       # bounded child RLMs, batches, depth fallback, metrics
├── result.py          # outcome, prediction, usage, and public-value validation
├── runtime.py         # execution context/spec, worker, stream, runner, probe
└── session_runtime.py # resident Session runtime, fingerprints, tool bindings
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `RLMOptions` | `src/fleet_rlm/rlm/program.py` | Native iteration, LM-call, and output-character limits. |
| `RLMProgramSpec` | `src/fleet_rlm/rlm/program.py` | Full input to the native RLM builder, including signature, tools, Sub LM, and recursion instructions. |
| `RLMFactory` | `src/fleet_rlm/rlm/program.py` | Fresh `dspy.RLM` construction seam. |
| `RLMModelBundle` | `src/fleet_rlm/rlm/program.py` | Root/Sub model roles with Turn-deadline copies and child forks. |
| `RLMExecutionContext` | `src/fleet_rlm/rlm/runtime.py` | Immutable identity, Session, execution, capability, and delegation input. |
| `RLMExecutionSpec` | `src/fleet_rlm/rlm/runtime.py` | Prepared signature, host tools, event views, and workspace metadata. |
| `RunEventStream` | `src/fleet_rlm/rlm/runtime.py` | Async Runtime Event stream with an owned `RLMOutcome`. |
| `RLMRunner` | `src/fleet_rlm/rlm/runtime.py` | Worker-thread execution, cancellation/deadline monitoring, and outcome construction. |
| `EventRecorder` | `src/fleet_rlm/rlm/events.py` | Strict sequence and terminal-detail enforcement. |
| `RLMOutcome` | `src/fleet_rlm/rlm/result.py` | Validated success or closed failure projection. |
| `RecursiveRLMExecutor` | `src/fleet_rlm/rlm/recursion.py` | Root tools for bounded `rlm_query` and `rlm_query_batched`. |
| `SessionRLMRegistry` | `src/fleet_rlm/rlm/session_runtime.py` | Session-resident runtime reuse, tainting, and release. |

## How it works

```mermaid
graph TD
    Prep["DefaultRunPreparer"] --> Context["RLMExecutionContext"]
    Context --> Runner["RLMRunner.stream"]
    Runner --> Spec["RLMExecutionSpec"]
    Spec --> Factory["RLMFactory / build_native_rlm"]
    Factory --> RLM["fresh dspy.RLM"]
    RLM -->|acall(interpreter, inputs)| Daytona["caller-owned interpreter"]
    RLM -->|rlm_query tools| Rec["RecursiveRLMExecutor"]
    RLM --> Pred["Prediction"]
    Pred --> Normalize["trajectory and output validation"]
    Normalize --> Stream["RuntimeEvent stream + RLMOutcome"]
    Stream --> Runtime["TurnRuntime settlement"]
```

1. `src/fleet_rlm/chat/preparation.py` creates the immutable context. Its
   `execution.program` carries the typed host `dspy.Tool` set and public
   `ToolEventView` projections.
2. `RLMRunner.stream()` starts an owned worker. The worker binds a Turn-local
   copy of the Root LM, creates the fresh program through `RLMFactory`, and
   invokes `await rlm.acall(interpreter, **named_inputs)`.
3. `_dspy_compat.py` binds the certified JSON action adapter and callbacks. The
   callbacks emit bounded reasoning and LM telemetry; they do not create a
   second history or expose provider content.
4. `DaytonaCodeInterpreter` executes generated Python in the caller-owned
   Daytona runtime. Host tools and the typed `SUBMIT` path are mediated by the
   Daytona broker.
5. `RecursiveRLMExecutor` reserves child calls under one shared budget. A
   native child gets its own interpreter lease and copied model runtimes. The
   fixed native child depth is one; deeper requests use the bounded Sub-LM
   fallback.
6. On completion, `Prediction.trajectory` is normalized and reconciled with
   live observations. Declared outputs, usage, and public text are validated
   in `src/fleet_rlm/rlm/result.py`. Invalid or private output fails closed.
7. `RLMRunner` exposes an outcome with terminal status `completed`, `cancelled`,
   `timeout`, or `failed`. `src/fleet_rlm/chat/turn_runtime.py` owns durable
   commit or failure settlement and closes prepared resources.

The worker monitor checks cancellation and the absolute Turn deadline while a
bounded relay carries detail events back to the async stream. Ordinary detail
volume is bounded; step and tool lifecycle records remain durable protocol
signals. If a worker cannot settle synchronously, ownership is retained by the
runtime cleanup boundary rather than detached.

## Integration points

- Preparation supplies the context and caller-owned interpreter; see
  [Preparation](systems--turn-pipeline--preparation).
- `TurnRuntime` drains the stream and settles the Run; see
  [Turn pipeline](systems--turn-pipeline).
- Daytona owns the interpreter and SDK bridge; see
  [Interpreter and broker](systems--daytona-runtime--interpreter-and-broker).
- Runtime Event projection is defined in
  [Events and tools](systems--rlm-runtime--events-and-tools) and
  [Canonical event vocabulary](primitives--runtime-events).
- MLflow child spans use the tracing boundary in
  [Observability](systems--observability).

## Entry points for modification

- Change native budgets or signatures in `src/fleet_rlm/rlm/program.py` and
  the corresponding `[defaults.rlm]` policy.
- Change certified DSPy behavior only in `src/fleet_rlm/rlm/_dspy_compat.py`
  with the exact lock and compatibility tests.
- Change execution ownership, event relays, or provider probes in
  `src/fleet_rlm/rlm/runtime.py`.
- Change child limits or cleanup in `src/fleet_rlm/rlm/recursion.py`.
- Change public output safety in `src/fleet_rlm/rlm/result.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/program.py` | Native program specification, model roles, signatures, and input DTOs |
| `src/fleet_rlm/rlm/_dspy_compat.py` | Exact DSPy `3.3.1` contract, adapter, callbacks, and final-output helpers |
| `src/fleet_rlm/rlm/runtime.py` | Context, worker, event stream, runner, and provider probe |
| `src/fleet_rlm/rlm/events.py` | Runtime Event recording, observation, and trajectory reconciliation |
| `src/fleet_rlm/rlm/recursion.py` | Bounded recursive execution and delegation evidence |
| `src/fleet_rlm/rlm/result.py` | Result, usage, sanitization, and output validation |
| `src/fleet_rlm/rlm/session_runtime.py` | Session runtime fingerprints and tool authorization |
