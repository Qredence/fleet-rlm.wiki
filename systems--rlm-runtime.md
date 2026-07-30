# RLM runtime

The `rlm/` package is Fleet's sole DSPy contract boundary. It builds one fresh native `dspy.RLM` per Turn, observes it through pinned public callback and interpreter surfaces, wraps host tools with fail-closed public projections, and emits the closed `RuntimeEvent` union that the API stream projects. Everything Fleet knows about DSPy 3.3.0b1 internals lives here and nowhere else.

## Purpose

Centralizing the DSPy contract in one package serves three goals:

- The rest of the backend (chat coordination, API, TUI) never imports DSPy private surfaces. Construction and observation go through `src/fleet_rlm/rlm/dspy_contract.py`; interpreter inject and `FinalOutput` semantics go through `src/fleet_rlm/rlm/dspy_interpreter_contract.py`.
- Public evidence is bounded and sanitized by construction. Runtime Events, tool event views, and declared outputs pass through allowlists and redactors before they cross to clients.
- Invocation surfaces are narrow. Only `await rlm.acall(**named_inputs)` is called; `dspy.LM` is the only LLM access path (litellm is never imported under `src/`, enforced by `tests/unit/test_litellm_invariant.py`).

## Directory layout

`src/fleet_rlm/rlm/` modules:

| Module | Role |
|---|---|
| `dspy_contract.py` | Native RLM construction, callbacks, trajectory normalization, usage validation, pinned version assertion |
| `dspy_interpreter_contract.py` | Interpreter inject cycle, `FinalOutput` wrap/detect, tool reinjection flags |
| `factory.py` | `RLMFactory`, the runtime-facing wrapper over `build_native_rlm` |
| `runner.py` | `RLMRunner`: executes one prepared Turn on a worker thread and streams typed observations |
| `context.py` | `RLMExecutionContext` / `RLMExecutionSpec` immutable runner inputs |
| `outcome.py` | `RLMOutcome`, the internal sealed result handed to Turn lifecycle |
| `events.py` | Closed `RuntimeEvent` union and `EventRecorder` sequencing guard |
| `signature.py` | `FleetRLMSignature`, the default Turn signature |
| `input_models.py`, `inputs.py` | Strict input DTOs and `build_rlm_input_kwargs` serialization |
| `lm_factory.py`, `model_bundle.py` | `dspy.LM` construction, root/sub roles, capability tiers |
| `tool_observer.py` | `observe_tool` wrapper and `ToolEventView` public projections |
| `tool_guards.py` | Per-Turn integrity ledger and no-progress guard |
| `recursive_calls.py` | `RecursiveRLMExecutor`, the bounded `rlm_query` child-RLM tool |
| `sanitize.py` | Public error redaction and declared-output safety validation |
| `errors.py` | Terminal error taxonomy with stable public messages |
| `provider_probe.py` | Startup RLM protocol compatibility probe |

## Key abstractions

| Abstraction | File | Contract |
|---|---|---|
| `build_native_rlm` / `RLMOptions` | `src/fleet_rlm/rlm/dspy_contract.py` | The only `dspy.RLM` constructor spelling (`max_iterations`, `max_llm_calls`, `max_output_chars`) |
| `FleetRLMSignature` | `src/fleet_rlm/rlm/signature.py` | Default Turn I/O: request, session context, skill cards, attachments in; `answer` out |
| `RuntimeEvent` / `EventRecorder` | `src/fleet_rlm/rlm/events.py` | Immutable envelope plus monotone sequencing with one terminal detail per run |
| `observe_tool` / `ToolEventView` | `src/fleet_rlm/rlm/tool_observer.py` | Host tool wrapping with fail-closed allowlisted event projections |
| `RecursiveRLMExecutor` | `src/fleet_rlm/rlm/recursive_calls.py` | Bounded sub-LM recursion behind the `rlm_query` tool |
| `RLMModelBundle` | `src/fleet_rlm/rlm/model_bundle.py` | Root and sub LM roles required per Turn |
| `RLMOutcome` | `src/fleet_rlm/rlm/outcome.py` | Sealed runner result: terminal status, prediction, usage, artifact candidates |

## How it works

```mermaid
flowchart LR
    TC[TurnCoordinator] --> CTX[RLMExecutionContext]
    CTX --> RUN[RLMRunner]
    F[RLMFactory] --> RLM[dspy.RLM]
    RUN --> F
    RUN --> WRK[Worker thread]
    WRK --> RLM
    RLM --> INT[Code interpreter]
    RLM --> TOOLS[Observed host tools]
    RUN --> EV[RuntimeEvent stream]
    EV --> SSE[api/sse.py]
```

Per Turn, `RLMRunner` (in `src/fleet_rlm/rlm/runner.py`) receives an immutable `RLMExecutionContext`, builds a fresh `dspy.RLM` through the factory, binds a `_RLMReasoningCallback` for live per-iteration reasoning, wraps the spec's tools with `observe_tool`, executes `await rlm.acall(**named_inputs)` on a worker thread, relays bounded `ExecutionDetail` records through an `EventRecorder`, and finally reconciles the completed native trajectory to fill observation gaps. The result is an `RLMOutcome` consumed by the Turn lifecycle, plus a live stream of `RuntimeEvent`s. Coordination and commit around the runner belong to `systems/turn-pipeline`; the Daytona interpreter implementation is covered in `systems/daytona-runtime`.

## Integration points

- `chat/TurnCoordinator` assembles `RLMExecutionContext` and consumes the event stream and `RLMOutcome`.
- `composition/` wires `RLMFactory`, the model bundle from `lm_factory`, and interpreter choices (Daytona custom vs Deno default `interpreter=None`).
- `api/sse.py` is the only projection from `RuntimeEvent` to the public stream; see [SSE stream](api--sse-stream).
- Observability callbacks feed fail-soft Databricks MLflow turn spans without changing Turn outcomes.
- `probe_root_lm` in `src/fleet_rlm/rlm/provider_probe.py` runs at startup to verify the configured root LM satisfies the native RLM action contract.

## Entry points for modification

- Change DSPy construction or observation: `src/fleet_rlm/rlm/dspy_contract.py` only, keeping the pinned `DSPY_VERSION = "3.3.0b1"` assertion.
- Add a Runtime Event kind: extend the closed union and `RUNTIME_DETAIL_TYPES` in `src/fleet_rlm/rlm/events.py`, then update `api/sse.py` projection and generated contracts.
- Change model-visible inputs: edit `src/fleet_rlm/rlm/input_models.py` DTOs together with `build_rlm_input_kwargs` and the signature.
- Add a host tool: register it in the execution spec with an explicit `ToolEventView`; a tool without a view exposes identity only.

## Key source files

| File | Starts at | Contract |
|---|---|---|
| `src/fleet_rlm/rlm/runner.py` | `class RLMRunner` (line 401) | Turn execution and event relay |
| `src/fleet_rlm/rlm/dspy_contract.py` | module level | Native DSPy build/observe seam |
| `src/fleet_rlm/rlm/events.py` | module level | Public typed evidence |
| `src/fleet_rlm/rlm/sanitize.py` | module level | Public safety boundary |

## Sub-pages

- [DSPy contract](systems--rlm-runtime--dspy-contract): construction, callbacks, trajectory, usage, version pin
- [Interpreter contract](systems--rlm-runtime--interpreter-contract): inject cycle and `FinalOutput`/`SUBMIT`
- [Events and tools](systems--rlm-runtime--events-and-tools): event union, tool observer and guards, recursion
- [Language models](systems--rlm-runtime--language-models): LM factory, model bundle, tiers, provider probe, sanitization

Related: [Architecture](overview--architecture), [Glossary](overview--glossary), [Turn pipeline](systems--turn-pipeline), [Daytona runtime](systems--daytona-runtime), [Turn execution](features--turn-execution).
