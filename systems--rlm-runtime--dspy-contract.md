# DSPy contract

`src/fleet_rlm/rlm/dspy_contract.py` is the single seam where Fleet constructs and observes native `dspy.RLM`. It pins `dspy==3.3.0b1`, builds RLMs with the exact public constructor spelling, attaches per-run `BaseCallback` observers for live reasoning and LM tracing, and strictly normalizes predictions, trajectories, and usage before anything crosses to the rest of the backend.

## Purpose

DSPy's public API moves between releases, so every Fleet assumption about it is written down once here with line references to the installed package (for example `dspy/predict/rlm.py`, `dspy/utils/callback.py`, `dspy/clients/base_lm.py`). Builders outside this module, such as `RLMFactory` in `src/fleet_rlm/rlm/factory.py` and `RecursiveRLMExecutor`, call into this seam rather than touching `dspy.RLM` directly.

## Key abstractions

| Abstraction | Kind | Contract |
|---|---|---|
| `DSPY_VERSION = "3.3.0b1"` | Constant | `assert_dspy_version()` fails composition before resources start on any other version |
| `RLMOptions` | Frozen dataclass | The three execution limits owned by native RLM: `max_iterations` (default 20), `max_llm_calls` (50), `max_output_chars` (10000); positive integers only |
| `build_native_rlm` | Function | Calls `dspy.RLM(signature, max_iterations=..., max_llm_calls=...)` with tools, `sub_lm`, and interpreter; nothing else |
| `bind_native_rlm_observer` | Function | Attaches one run-local `_RLMReasoningCallback` to `rlm.generate_action`; requires exactly `dspy.RLM` |
| `_RLMReasoningCallback` | `BaseCallback` | Emits a bounded `RLMReasoning` event per completed action iteration; never mutates predictions |
| `_RLMTraceCallback` | `BaseCallback` | Opens fail-soft turn spans around each root/sub LM call, recording call index, context sizes, and per-call usage |
| `TrajectoryStep`, `normalize_prediction_trajectory` | Dataclass + function | Validate the native trajectory as a sequence of mappings with string `reasoning`/`code`/`output`, indexed from 1 |
| `PredictionResult`, `prediction_result` | Dataclass + function | Encode declared signature outputs through their annotations into strict JSON; requires a non-blank `answer` |
| `RLMUsage`, `validate_rlm_usage`, `observed_usage` | TypedDict + functions | Closed usage shape (`iterations`, `observed_lm_usage`, `duration_ms`) filtered to an allowlist of token/cost keys |
| `PredictionOutputError` / `PredictionOutputTooLargeError` | Exceptions | Sanitized failures: "Turn output is invalid" / "Turn output is too large" |

## How it works

```mermaid
flowchart TD
    OPT[RLMOptions] --> BUILD[build_native_rlm]
    BUILD --> RLM[dspy.RLM]
    BIND[bind_native_rlm_observer] --> CB[_RLMReasoningCallback]
    CB --> RLM
    RLM --> PRED[dspy.Prediction]
    PRED --> TRAJ[normalize_prediction_trajectory]
    PRED --> PR[prediction_result]
    PRED --> US[observed_usage]
```

Key behaviors:

- **Version pin.** `assert_dspy_version()` runs during composition; a mismatched install raises `RuntimeError` before any sandbox or LM is created.
- **Reasoning observation.** `_RLMReasoningCallback.on_module_end` accepts only `dspy.Prediction` outputs with non-blank `reasoning`, increments a private iteration counter, truncates text through `truncate_public_text`, and calls the run-local observer with an `RLMReasoning` event. All failures inside callbacks are swallowed (fail-soft observability).
- **LM tracing.** `_RLMTraceCallback` keys spans by `id(instance)` for the root and sub LMs, profiles inputs as sizes only (`prompt_chars`, `message_count`, `context_chars`; never bodies), and reads per-call usage from `BaseLM.history` because `Prediction.get_lm_usage` aggregates across calls. Usage keys are filtered through `_SAFE_USAGE_KEYS` / `_SAFE_USAGE_DETAIL_KEYS`.
- **Declared outputs.** `prediction_result` validates each declared output field with a Pydantic `TypeAdapter` from `field.rebuild_annotation()`, dumps to JSON mode, then `_strict_json` rejects non-string mapping keys and non-finite floats and freezes the result. Output is rejected when the JSON form exceeds `max_output_chars` or when `validate_declared_public_value` finds private material.
- **Usage.** `observed_usage` counts iterations from trajectory length, suppresses provider usage errors, filters unknown keys, and validates through `validate_rlm_usage` so downstream stores see exactly one closed shape.

## Integration points

- `src/fleet_rlm/rlm/runner.py` uses `bind_native_rlm_observer`, `normalize_prediction_trajectory`, `prediction_result`, and `observed_usage` per Turn.
- `src/fleet_rlm/rlm/recursive_calls.py` builds child RLMs through `build_native_rlm` and traces them with `_RLMTraceCallback` at `recursive_depth + 1`.
- `src/fleet_rlm/rlm/events.py` imports `RLMUsage` and `validate_rlm_usage` to freeze `Usage` events (the import direction is annotated in code to avoid a cycle).
- Composition calls `assert_dspy_version()` before installing runtime inventories.

## Entry points for modification

- New execution limits: extend `RLMOptions`, not the `dspy.RLM` call list.
- New usage telemetry: add keys to `_SAFE_USAGE_KEYS` / `_SAFE_USAGE_DETAIL_KEYS` explicitly; unknown keys are dropped (or raise under `validate_rlm_usage`).
- DSPy upgrade: bump `DSPY_VERSION` and re-verify every documented line reference in this module before unpinning.

Related: [RLM runtime](systems--rlm-runtime), [Events and tools](systems--rlm-runtime--events-and-tools), [Language models](systems--rlm-runtime--language-models).
