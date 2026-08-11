# RLM runtime
Active contributors: Zachary BENSALEM

The RLM runtime is Fleet's native DSPy execution subsystem. It turns a
prepared `RLMExecutionContext` into one fresh `dspy.RLM` invocation, a bounded
set of live Runtime Events, and an immutable `RLMOutcome` for the Turn
pipeline. Daytona supplies the caller-owned interpreter; DSPy owns the
per-invocation REPL history and completed trajectory.

## Execution boundary

```mermaid
flowchart LR
    P["Run preparation<br/>RLMExecutionContext"] --> F["RLMFactory<br/>fresh dspy.RLM"]
    F --> C["DSPy 3.3.x<br/>RLM.acall(interpreter, inputs...)"]
    C --> I["DaytonaCodeInterpreter<br/>persistent Python namespace"]
    I --> H["Host Tools + SUBMIT"]
    C --> T["Prediction.trajectory"]
    I --> E["Runtime observation details"]
    T --> R["trajectory reconciliation"]
    E --> R
    R --> O["RLMOutcome<br/>prediction, usage, details"]
```

`src/fleet_rlm/chat/run_preparation.py`
authorizes models, Tools, Skills, Attachments, workspace capability, and
interpreter resources before the runtime starts. The prepared context is
consumed by
`src/fleet_rlm/rlm/runner.py`;
the runner does not construct repositories or provider clients.

The root signature receives the current request, bounded Session metadata,
Skill Cards, and Attachment metadata. Older committed message bodies remain
behind a Session History Tool, while Attachment context may be materialized
inside the interpreter through a host-verified capsule. The RLM's Python
namespace persists between action iterations within the Run, but a later Turn
gets a fresh interpreter and a fresh native RLM.

## Pages in this subsystem

- [DSPy contract](systems--rlm-runtime--dspy-contract): supported constructor, Signature inputs,
  REPL history, trajectory, output validation, and fresh-instance rules.
- [Interpreter contract](systems--rlm-runtime--interpreter-contract): caller-owned Daytona
  interpreter, synchronous worker bridge, host-tool/SUBMIT injection, and
  shutdown.
- [Events and Tools](systems--rlm-runtime--events-and-tools): Runtime Events, live observation,
  trajectory reconciliation, Tool projections, and per-Run guards.
- [Recursive calls](systems--rlm-runtime--recursive-calls): one native child level, dedicated
  leases, depth fallback, authorization, and cleanup.

## Ownership map

| Concern | Owning source |
| --- | --- |
| DSPy version and constructor seam | `src/fleet_rlm/rlm/dspy_contract.py` |
| Root Signature and instruction composition | `src/fleet_rlm/rlm/signature.py` and `src/fleet_rlm/rlm/instructions.py` |
| Strict model-visible input DTOs | `src/fleet_rlm/rlm/input_models.py` and `src/fleet_rlm/rlm/inputs.py` |
| Fresh module construction | `src/fleet_rlm/rlm/factory.py` |
| Execution, observation, and outcome | `src/fleet_rlm/rlm/runner.py` |
| Runtime Event vocabulary | `src/fleet_rlm/rlm/events.py` |
| Tool views and guards | `src/fleet_rlm/rlm/tool_observer.py` and `src/fleet_rlm/rlm/tool_guards.py` |
| Daytona interpreter and broker | `src/fleet_rlm/daytona/interpreter.py` and `src/fleet_rlm/daytona/http_broker.py` |
| Child runtime lease | `src/fleet_rlm/rlm/recursive_calls.py` and `src/fleet_rlm/daytona/recursive_child_runtime.py` |

The runner emits no terminal event itself.
`src/fleet_rlm/chat/run_lifecycle.py`
validates the outcome, promotes candidates, and commits the Turn; the
coordinator owns stream settlement and cleanup. See
[system architecture](overview--architecture) and the
[Turn pipeline](systems--turn-pipeline).
