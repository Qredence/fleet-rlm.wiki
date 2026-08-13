# RLM runtime
Active contributors: Zachary BENSALEM


The RLM runtime is the execution heart of fleet-rlm. For every Turn it constructs one fresh native `dspy.RLM` (Recursive Language Model / REPL code agent), drives it against a caller-owned interpreter, streams typed observations out, and returns a closed `RLMOutcome`. It owns none of the Turn lifecycle: stream settlement, atomic commit, and resource release belong to the [Turn pipeline](systems--turn-pipeline).

The DSPy 3.3.x line is the only authoritative LLM/runtime contract. Under that line `dspy.RLM` owns one immutable `REPLHistory` per invocation, and completed interactions come back as `Prediction.trajectory`. Fleet builds every RLM through the pinned constructor seam in `src/fleet_rlm/rlm/dspy_contract.py`, injects a fail-closed interpreter factory, and normalizes trajectory output without mutating the prediction.

## Purpose

- Execute one fresh native `dspy.RLM` per Turn inside a worker thread, with bounded iteration, LM-call, and output limits.
- Keep the runtime module ignorant of transport. It emits `RuntimeEvent` detail records; only `src/fleet_rlm/api/sse.py` projects the public AI SDK UI v1 stream.
- Preserve explicit public reasoning, code, output, and answer text up to configured bounds while redacting provider noise and credentials.
- Delegate bounded subproblems to recursive child RLMs under a shared call budget, one native depth deep.
- Never mutate DSPy's prediction or history; reconciliation only fills gaps in the public observation projection.

## Directory layout

The subsystem is `src/fleet_rlm/rlm/`, with the interpreter adapter on the Daytona side.

```
src/fleet_rlm/rlm/
├── __init__.py                    # side-effect-free package init
├── child_runtime.py               # ChildRuntimeFactory/Lease protocol (provider-neutral)
├── context.py                     # RLMExecutionContext, RLMExecutionSpec, prepared capabilities
├── delegation_metrics.py          # thread-safe root/sub/child counters
├── dspy_contract.py               # build_native_rlm, trajectory/usage normalization, version pin
├── dspy_interpreter_contract.py   # FinalOutput protocol + tool reinjection seam
├── errors.py                      # RLMConfigError, RunTerminalError family
├── events.py                      # closed transport-neutral RuntimeEvent records
├── factory.py                     # RLMFactory
├── input_models.py                # strict pydantic input DTOs
├── inputs.py                      # one bounded JSON serialization before acall
├── instructions.py                # composable Root instruction fragments
├── lm_factory.py                  # stock dspy.LM construction, normalize_model_id, tiers
├── model_bundle.py                # root/sub/utility LM roles + child fork
├── outcome.py                     # RLMOutcome
├── provider_probe.py              # Root LM compatibility probe
├── recursive_batch.py             # bounded ThreadPool batch scheduling
├── recursive_calls.py             # RecursiveRLMExecutor (rlm_query / rlm_query_batched)
├── routing_eval.py                # routing evaluation from public execution facts
├── runner.py                      # RLMRunner
├── sanitize.py                    # public-safe redaction and declared-output validation
├── signature.py                   # FleetRLMSignature
├── tool_guards.py                 # workspace integrity ledger + no-progress guard
├── tool_observer.py               # observed dspy.Tool wrappers with event views
└── trajectory_projection.py       # live/canonical trajectory reconciliation
```

The caller-owned interpreter lives on the Daytona side: `src/fleet_rlm/daytona/interpreter.py` (with `src/fleet_rlm/daytona/interpreter_output.py` for stdout delta projection and `src/fleet_rlm/daytona/dspy_sync_bridge.py` for the sync view over async sandboxes). Recursive children get disposable runtimes from `src/fleet_rlm/daytona/recursive_child_runtime.py`.

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `RLMRunner` | `src/fleet_rlm/rlm/runner.py` | Executes one fresh RLM and streams observations; emits no terminal event and owns no commit |
| `RLMExecutionContext` | `src/fleet_rlm/rlm/context.py` | Immutable prepared Run inputs: identity, session view, execution runtime, capabilities, delegation policy |
| `RLMFactory` | `src/fleet_rlm/rlm/factory.py` | Builds a fresh `dspy.RLM` per Turn through the pinned constructor seam |
| `RLMOptions` | `src/fleet_rlm/rlm/dspy_contract.py` | The three native execution limits: `max_iterations`, `max_llm_calls`, `max_output_chars` |
| `FleetRLMSignature` | `src/fleet_rlm/rlm/signature.py` | Strict pydantic DTO signature: request, bounded `session_context`, bounded `skill_cards`, bounded attachment metadata, `answer` |
| `RLMModelBundle` | `src/fleet_rlm/rlm/model_bundle.py` | Root (steers) and Sub (semantic work) LM roles, plus optional utility LM |
| `RuntimeEvent` | `src/fleet_rlm/rlm/events.py` | Immutable delivery envelope over one closed typed detail |
| `RLMOutcome` | `src/fleet_rlm/rlm/outcome.py` | Runner result: terminal status, prediction, usage, artifact/memory candidates, execution details |
| `RecursiveRLMExecutor` | `src/fleet_rlm/rlm/recursive_calls.py` | Bounded child delegation via `rlm_query` / `rlm_query_batched` |
| `DaytonaCodeInterpreter` | `src/fleet_rlm/daytona/interpreter.py` | Caller-owned `CodeInterpreter` adapter with host-tool and SUBMIT mediation |

## How it works

`TurnCoordinator` prepares capabilities and an interpreter lease, then hands `RLMRunner` an immutable context. The runner spawns a non-cancellable worker task in a thread, monitors it against the Turn deadline, and streams detail records to an `EventRecorder`. The worker calls `await rlm.acall(interpreter, **named_inputs)` under a pinned `dspy.context` (JSON adapter, trace callback, `track_usage=True`). On completion the runner reconciles live observations with the canonical trajectory, produces `RLMOutcome`, and returns; `RunLifecycle.finish()` owns commit.

```mermaid
graph TD
    TC[TurnCoordinator<br/>src/fleet_rlm/chat/turn_coordinator.py] -->|RLMExecutionContext| RUN[RLMRunner.stream<br/>src/fleet_rlm/rlm/runner.py]
    RUN --> W[Worker task in thread<br/>_execute_rlm]
    W --> FACT[RLMFactory.create<br/>src/fleet_rlm/rlm/factory.py]
    FACT --> DSPY[Fresh dspy.RLM<br/>src/fleet_rlm/rlm/dspy_contract.py]
    DSPY -->|acall interpreter, **named_inputs| INTERP[Caller-owned interpreter<br/>src/fleet_rlm/daytona/interpreter.py]
    INTERP --> SBX[Daytona sandbox + volume]
    INTERP -->|StepStarted / RLMCode / RLMOutput| OBS[Observer callback]
    DSPY -->|action callbacks| CB[_RLMReasoningCallback]
    CB --> OBS
    RUN -->|observed Tools| TOOLS[Wrapped host Tools<br/>src/fleet_rlm/rlm/tool_observer.py]
    TOOLS --> OBS
    OBS --> REC[EventRecorder<br/>src/fleet_rlm/rlm/events.py]
    REC --> SSE[src/fleet_rlm/api/sse.py public stream]
    RUN --> OUT[RLMOutcome]
    OUT --> LIFE[RunLifecycle.finish<br/>src/fleet_rlm/chat/run_lifecycle.py]
    LIFE --> COMMIT[Atomic Turn Commit]
```

The delegation ladder is measured, not aspirational: Python for deterministic work, native `llm_query`/`llm_query_batched` for semantic work, `rlm_query` for one iterative isolated subproblem, Root-only `rlm_query_batched` for ordered independent child RLMs. See [Recursive calls](systems--rlm-runtime--recursive-calls).

## Integration points

- **Preparation**: `DefaultRunPreparer` in the [Turn pipeline](systems--turn-pipeline) composes `RLMExecutionSpec` (tools, signature, skill cards, output schema, workspace capability) and passes it through `PreparedCapabilities`.
- **Interpreter**: the [Daytona runtime](systems--daytona-runtime) supplies the fresh caller-owned interpreter and the recursive child runtime factory. Fleet owns shutdown for caller-provided interpreters.
- **Persistence**: `RunLifecycle.finish()` consumes `RLMOutcome` for the snapshot, Artifact promotion, and atomic commit.
- **Streaming**: `RuntimeEvent` records flow through `src/fleet_rlm/api/sse.py` (public stream) and `src/fleet_rlm/api/ui_stream.py` (typed live chunk union). Runtime events stay transport-neutral.
- **Policy**: `config/fleet.toml` `[defaults.rlm]` supplies the limits; `[profiles.daytona-recursive.rlm]` turns recursion on.

## Entry points for modification

- To change execution limits or the constructor seam: `src/fleet_rlm/rlm/dspy_contract.py`.
- To change per-Turn orchestration inside the runner: `src/fleet_rlm/rlm/runner.py`.
- To change the model-visible signature: `src/fleet_rlm/rlm/signature.py` and `src/fleet_rlm/rlm/instructions.py`.
- To add a public observation kind: `src/fleet_rlm/rlm/events.py`, then the SSE projector in `src/fleet_rlm/api/sse.py`.
- To change interpreter feedback or output deltas: `src/fleet_rlm/daytona/interpreter.py` and `src/fleet_rlm/daytona/interpreter_output.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/runner.py` | Runner, worker monitor, observation buffer, trajectory reconciliation trigger |
| `src/fleet_rlm/rlm/dspy_contract.py` | Native construction, version pin, trajectory/usage normalization |
| `src/fleet_rlm/rlm/events.py` | RuntimeEvent envelope and all detail records |
| `src/fleet_rlm/rlm/context.py` | Immutable Run context consumed by the runner |
| `src/fleet_rlm/rlm/recursive_calls.py` | Recursive child delegation and shared budget |
| `src/fleet_rlm/daytona/interpreter.py` | Caller-owned Daytona interpreter with SUBMIT/host-tool mediation |

Related pages: [DSPy contract](systems--rlm-runtime--dspy-contract), [Interpreter contract](systems--rlm-runtime--interpreter-contract), [Events and tools](systems--rlm-runtime--events-and-tools), [Recursive calls](systems--rlm-runtime--recursive-calls).
