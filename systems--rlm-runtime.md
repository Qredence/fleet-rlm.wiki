# RLM runtime

Active contributors: Zachary BENSALEM, Zochory

## Purpose

`src/fleet_rlm/rlm/` is the RLM execution package. It executes one fresh native DSPy 3.3.x `dspy.RLM` per Turn inside a caller-owned Daytona interpreter, streams typed `RuntimeEvent` observations while the model works, and returns one immutable `RLMOutcome` that the Turn pipeline commits or settles. The package also owns bounded recursive child RLMs, tool guarding and observation, trajectory reconciliation, and the DSPy version pin.

Fleet never reuses an RLM module across Turns. Each Turn builds a new `dspy.RLM` through `src/fleet_rlm/rlm/dspy_contract.py` `build_native_rlm()`, passes the caller-owned interpreter positionally via `await rlm.acall(interpreter, **named_inputs)`, and keeps interpreter shutdown responsibility with Fleet, not DSPy. The general DSPy history contract is that `RLM` owns one immutable `REPLHistory` per `acall`/`forward` invocation and exposes completed interactions as `Prediction.trajectory`; Fleet only normalizes that public projection.

## Directory layout

```
src/fleet_rlm/rlm/
├── dspy_contract.py              # DSPy 3.3.x pin, RLMOptions, build_native_rlm, prediction/usage validation
├── dspy_interpreter_contract.py  # inject / FinalOutput protocol knowledge, reinjection helpers
├── factory.py                    # RLMFactory: fresh RLM construction seam used by the runner
├── model_bundle.py               # RLMModelBundle: Root/Sub/utility LM roles, fork_for_child
├── lm_factory.py                 # build_lm / build_model_bundle via stock dspy.LM
├── signature.py                  # FleetRLMSignature, root_signature_for_recursion
├── input_models.py               # Strict Pydantic DTOs at the model-visible input boundary
├── inputs.py                     # build_rlm_input_kwargs; one serialization before acall
├── instructions.py               # Composable Root instruction fragments
├── provider_probe.py             # Provider compatibility probe for the native RLM protocol
├── errors.py                     # RLMConfigError, RunTerminalError family
├── context.py                    # Immutable RLMExecutionContext consumed by the runner
├── runner.py                     # RLMRunner: worker task, detail relay, observation projection
├── outcome.py                    # RLMOutcome, ExecutionDetail, TerminalStatus
├── events.py                     # Closed RuntimeEvent vocabulary and EventRecorder
├── tool_guards.py                # Workspace integrity ledger and no-progress guard
├── tool_observer.py              # observe_tool wrapper and ToolEventView projections
├── trajectory_projection.py      # reconcile_trajectory: fill live gaps from the native trajectory
├── sanitize.py                   # Public-safe redaction, truncation, declared-output safety
├── delegation_metrics.py         # Thread-safe role/depth LM metrics
├── recursive_calls.py            # RecursiveRLMExecutor: bounded child RLM tool
├── recursive_batch.py            # Bounded ThreadPool scheduling for reserved child batches
├── child_runtime.py              # Provider-neutral child runtime lease protocol
└── routing_eval.py               # Routing evaluation lanes (see features page)
```

## Key abstractions

| Type / function | File | One-line description |
|---|---|---|
| `RLMOptions` | `src/fleet_rlm/rlm/dspy_contract.py` | Three execution limits (`max_iters`, `max_llm_calls`, `max_output_chars`) named exactly after the DSPy 3.3.x constructor keywords |
| `build_native_rlm()` | `src/fleet_rlm/rlm/dspy_contract.py` | Builds one fresh `dspy.RLM` with a fail-closed `interpreter_factory` so an omitted interpreter is a `RLMConfigError`, never a silent DSPy default |
| `assert_dspy_version()` | `src/fleet_rlm/rlm/dspy_contract.py` | Fails composition unless the installed DSPy is a 3.3.x release |
| `RLMFactory` | `src/fleet_rlm/rlm/factory.py` | Runner-facing factory that never reuses a module |
| `RLMModelBundle` | `src/fleet_rlm/rlm/model_bundle.py` | Server-owned Root / Sub / optional utility LM roles; `fork_for_child()` copies runtimes for child RLMs |
| `FleetRLMSignature` | `src/fleet_rlm/rlm/signature.py` | Default Root signature with strict Pydantic input DTOs and composed instruction fragments |
| `RLMExecutionContext` | `src/fleet_rlm/rlm/context.py` | Immutable five-member input accepted by the runner (identity, session, execution, capabilities, delegation) |
| `RLMExecutionSpec` | `src/fleet_rlm/rlm/context.py` | Host-composed execution inputs: signature, host `dspy.Tool` objects, tool event views, workspace metadata |
| `RLMRunner` | `src/fleet_rlm/rlm/runner.py` | Runs the prepared Turn on a worker thread and emits no terminal detail itself |
| `RunEventStream` | `src/fleet_rlm/rlm/runner.py` | Async iterator of `RuntimeEvent` values plus the measured outcome after completion |
| `RLMOutcome` | `src/fleet_rlm/rlm/outcome.py` | Immutable result: terminal status, validated prediction, usage, artifact/memory candidates, execution details |
| `EventRecorder` | `src/fleet_rlm/rlm/events.py` | Assigns strictly increasing sequences and guards exactly one terminal detail per Run |
| `DelegationMetrics` | `src/fleet_rlm/rlm/delegation_metrics.py` | Thread-safe content-free role/depth LM call, latency, and token counters |

## How it works

One Turn flows like this inside the package:

```mermaid
graph TD
    coord[TurnCoordinator] -->|RLMExecutionContext| runner[RLMRunner]
    runner --> factory[RLMFactory]
    factory -->|build_native_rlm| rlm[(fresh dspy.RLM)]
    runner -->|observe_tool wrappers| tools[dspy.Tool set]
    runner -->|worker thread| acall[await rlm.acall interpreter]
    acall --> interp[Caller-owned Daytona interpreter]
    acall -->|rlm_query / rlm_query_batched| rec[RecursiveRLMExecutor]
    rec -->|child lease| child[Child native RLM]
    acall -->|Prediction| pred[Prediction]
    runner -->|normalize + reconcile| traj[Trajectory projection]
    runner --> events[RuntimeEvent stream]
    runner --> outcome[RLMOutcome]
    outcome --> lifecycle[RunLifecycle.finish]
```

1. `src/fleet_rlm/chat/turn_coordinator.py` hands an immutable `RLMExecutionContext` to `RLMRunner.stream()` in `src/fleet_rlm/rlm/runner.py`. The runner consumes only that prepared context and emits no terminal detail; settlement belongs to `RunLifecycle`.
2. Initial events are `RunStarted`, a `Status("execution", "running")`, preparation notices, and drained capability details. A cancellation probe runs before any worker starts.
3. `_start_worker()` builds the tool set: every host `dspy.Tool` is wrapped by `observe_tool()` (`src/fleet_rlm/rlm/tool_observer.py`) with its `ToolEventView`, plus the recursive `rlm_query` / Root-only `rlm_query_batched` tools when recursion is enabled. The signature is recomposed by `root_signature_for_recursion()` so recursion guidance only appears when the tools exist.
4. `RLMFactory.create()` calls `build_native_rlm()`, which installs a fail-closed `interpreter_factory`. The model action predictor gets one run-local `_RLMReasoningCallback` via `bind_native_rlm_observer()`; a `_RLMTraceCallback` is scoped to the Turn through `dspy.context(...)` along with the Root LM, `dspy.JSONAdapter()`, and `track_usage=True`.
5. The worker runs `await rlm.acall(interpreter, **kwargs)` on a dedicated thread with its own event loop. `_WorkerMonitor` polls cancellation and deadline at most every 250 ms and relays detail events through a bounded `_DetailRelay` queue (cap 1024 ordinary details; step/tool lifecycle details are never capped because they are durable protocol signals).
6. On success the runner normalizes `Prediction.trajectory` and calls `reconcile_trajectory()` to fill gaps or corrections between the live observation and the canonical native record. `prediction_result()` then validates declared outputs through their annotations, enforces the output character budget, and rejects private material.
7. The runner produces one `RLMOutcome` (`completed`, `cancelled`, `timeout`, or `failed`) with a closed public failure message. Failures drain any memory candidates and never expose raw exceptions.

Termination mode is recorded for evidence: `typed_submit` when the model issued a typed `SUBMIT`, or `native_extraction_fallback` when DSPy forced final output extraction.

## Integration points

- Turn pipeline: the runner is invoked from preparation through [Turn pipeline](systems--turn-pipeline); `RunLifecycle.finish()` owns artifact promotion and commit ordering.
- Events: the detail vocabulary is defined in `src/fleet_rlm/rlm/events.py` and mirrored by the canonical vocabulary described in [Canonical event vocabulary](primitives--runtime-events).
- Daytona: the caller-owned interpreter and the HTTP tool broker live behind the Daytona boundary; see [Daytona interpreter and broker](systems--daytona-runtime--interpreter-and-broker).
- Observability: `_RLMTraceCallback` and `_RLMReasoningCallback` open MLflow child spans via `fleet_rlm.observability.turn_tracing`; see [Observability](systems--observability).
- User-facing recursion behavior is documented separately in [Recursive turns](features--recursive-turns); routing evaluation in [Routing evaluation](features--routing-evaluation).

## Entry points for modification

- Change iteration / LM-call / output budgets: `RLMOptions` in `src/fleet_rlm/rlm/dspy_contract.py` and the `[rlm]` TOML policy resolved into it.
- Change the default Root contract: `FleetRLMSignature` in `src/fleet_rlm/rlm/signature.py` plus the fragments in `src/fleet_rlm/rlm/instructions.py`.
- Change model roles or provider wiring: `build_model_bundle()` in `src/fleet_rlm/rlm/lm_factory.py` and `RLMModelBundle` in `src/fleet_rlm/rlm/model_bundle.py`.
- Change observation behavior: `src/fleet_rlm/rlm/tool_observer.py`, `src/fleet_rlm/rlm/tool_guards.py`, and `src/fleet_rlm/rlm/trajectory_projection.py`.
- Change recursion: `src/fleet_rlm/rlm/recursive_calls.py` and `src/fleet_rlm/rlm/recursive_batch.py` (`RLM_NATIVE_CHILD_DEPTH = 1` is a product invariant, not a policy knob).

## Key source files

| File | Why it matters |
|---|---|
| `src/fleet_rlm/rlm/runner.py` | Full Turn execution loop, worker ownership, outcome construction |
| `src/fleet_rlm/rlm/dspy_contract.py` | Version pin, constructor seam, prediction and usage validation |
| `src/fleet_rlm/rlm/context.py` | Immutable execution context and spec contracts |
| `src/fleet_rlm/rlm/recursive_calls.py` | Bounded recursive child execution |
| `docs/how-to-guides/dspy-integration.md` | Authoritative integration guide for the DSPy/Daytona contract |
