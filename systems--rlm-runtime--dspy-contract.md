# DSPy 3.3.x contract
Active contributors: Zachary BENSALEM


Fleet pins DSPy to the 3.3.x line and treats `src/fleet_rlm/rlm/dspy_contract.py` as the single construction and normalization seam. The reference contract is the installed DSPy 3.3.0 source plus dspy.ai docs, not vendor documentation. DSPy's native `RLM` owns one immutable `REPLHistory` per `RLM.acall`/`RLM.forward` invocation and returns completed interactions as `Prediction.trajectory`. Fleet builds the module, validates the public trajectory projection, and leaves history construction and lifecycle ownership to DSPy.

## Purpose

- Construct exactly one fresh native `dspy.RLM` per Turn through a caller-owned interpreter seam.
- Enforce the pinned version policy before any resources start.
- Normalize `Prediction.trajectory`, predicted output, and LM usage into closed public shapes without mutating the prediction.
- Keep `FleetRLMSignature` strict: every input is a bounded, closed pydantic DTO serialized once.

## Directory layout

The contract lives at the boundary between construction and execution. These files own it:

```
src/fleet_rlm/rlm/
├── dspy_contract.py          # build_native_rlm, RLMOptions, trajectory/usage, version pin
├── factory.py                # RLMFactory
├── signature.py              # FleetRLMSignature + recursion instruction composition
├── inputs.py                 # single bounded serialization before acall
├── input_models.py           # strict closed DTOs
├── instructions.py           # composable instruction fragments
├── lm_factory.py             # stock dspy.LM construction, normalize_model_id, tiers
└── model_bundle.py           # root/sub LM roles and child fork
```

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `build_native_rlm` | `src/fleet_rlm/rlm/dspy_contract.py` | One fresh `dspy.RLM` through the pinned constructor seam |
| `RLMOptions` | `src/fleet_rlm/rlm/dspy_contract.py` | `max_iterations`, `max_llm_calls`, `max_output_chars` |
| `TrajectoryStep` / `PredictionResult` | `src/fleet_rlm/rlm/dspy_contract.py` | Strictly normalized trajectory rows and declared outputs |
| `RLMUsage` / `validate_rlm_usage` | `src/fleet_rlm/rlm/dspy_contract.py` | Closed usage shape with allowlisted token keys |
| `FleetRLMSignature` | `src/fleet_rlm/rlm/signature.py` | Strict DTO signature: request, session_context, skill_cards, attachments, answer |
| `build_rlm_input_kwargs` | `src/fleet_rlm/rlm/inputs.py` | Validates and JSON-serializes the bounded payload once |
| `RLMModelBundle` | `src/fleet_rlm/rlm/model_bundle.py` | Root and Sub LM roles, `fork_for_child` copies |
| `build_model_bundle` | `src/fleet_rlm/rlm/lm_factory.py` | Builds roles from the selected TOML profile |

## How the constructor seam works

`build_native_rlm` in `src/fleet_rlm/rlm/dspy_contract.py` maps `RLMOptions` onto the native constructor:

```python
dspy.RLM(
    signature,
    max_iters=options.max_iterations,
    max_llm_calls=options.max_llm_calls,
    max_output_chars=options.max_output_chars,
    verbose=verbose,
    tools=list(tools) if tools is not None else None,
    sub_lm=sub_lm,
    interpreter_factory=_missing_caller_owned_interpreter,
)
```

Three facts matter. First, Fleet maps its `max_iterations` to DSPy's `max_iters`. Second, `sub_lm` supplies the model for native `llm_query`/`llm_query_batched`. Third, the `interpreter_factory` is a fail-closed stub that raises `RLMConfigError`; without it DSPy would silently create its default `PythonInterpreter`. Fleet always passes a caller-owned interpreter positionally, so the factory path is never legitimate.

`RLMOptions` defaults come from `[defaults.rlm]` in `config/fleet.toml`: `max_iterations = 20`, `max_llm_calls = 50`, `max_output_chars = 10000`. Values must be positive integers or construction fails.

```mermaid
sequenceDiagram
    participant R as RLMRunner
    participant F as RLMFactory (src/fleet_rlm/rlm/factory.py)
    participant D as dspy_contract.build_native_rlm
    participant I as dspy.RLM
    participant S as Interpreter (caller-owned)

    R->>F: create(models, options, tools, signature)
    F->>D: build_native_rlm(signature, options, tools, sub_lm)
    D->>I: dspy.RLM(..., max_iters=options.max_iterations,<br/>interpreter_factory=fail_closed)
    R->>I: await rlm.acall(interpreter, named inputs)
    I->>S: inject execution context (tools, output_fields)
    I->>I: one immutable REPLHistory per invocation
    I-->>R: Prediction(trajectory=[...], answer=...)
    R->>R: normalize_prediction_trajectory + prediction_result
```

## REPLHistory immutability and trajectory

Inside `dspy/predict/rlm.py` (pinned 3.3.0), `forward` creates `REPLHistory(max_output_chars=self.max_output_chars)` once and iterates up to `max_iters`. Each completed run returns `Prediction(trajectory=[entry.model_dump() for entry in history], final_reasoning=..., **outputs)`. When `max_iters` is reached, the extract fallback returns `final_reasoning = "Extract forced final output"`. Fleet records that string as the `native_extraction_fallback` termination mode; a real typed `SUBMIT` is `typed_submit`.

The interpreter is execution state only. It must not mirror or reset DSPy's history. `normalize_prediction_trajectory` validates each trajectory row into `TrajectoryStep(index, reasoning, code, output)` with string fields, and `prediction_result` re-encodes every declared output through `signature.output_fields` annotations, validates it as strict JSON, requires a non-empty `answer`, and rejects any encoded payload larger than `max_output_chars` (`PredictionOutputTooLargeError`). `observed_usage` counts iterations from the trajectory length and reads `prediction.get_lm_usage()`, then `validate_rlm_usage` enforces the exact `{iterations, observed_lm_usage, duration_ms}` shape with an allowlisted token-key set. None of this mutates the prediction.

## Version pin

`assert_dspy_version` runs at composition time. It accepts release builds of the 3.3 line, rejects pre-releases, and rejects any other minor (3.4+) because the interpreter-injection seam is only pinned to 3.3. A failed pin raises before any sandbox or provider client starts.

## Signature and inputs

`FleetRLMSignature` in `src/fleet_rlm/rlm/signature.py` declares four inputs and one output:

- `request` (user request text)
- `session_context` (`SessionContextInput`: session id, checkpoint version, message count, at most 6 recent previews of 320 characters each, workspace capability, optional bounded `workspace_memory tail`)
- `skill_cards` (`SkillCardInput` list: id, name, description, scope, version, trust, up to 8 affordances)
- `attachments` (`AttachmentInput` list: id, filename, content type, byte size, sha256 checksum; or an `AttachmentContextCapsule` when a prepared Volume context is staged)
- `answer` (declared output, bounded by the Turn character budget)

`src/fleet_rlm/rlm/inputs.py` builds the kwargs once: `build_rlm_input_kwargs` validates the request (up to 100,000 characters), builds the strict DTOs, JSON-serializes `session_context`, `skill_cards`, and `attachments`, and passes them as plain JSON-compatible values. There is exactly one serialization boundary before `acall`.

The output instructions come from `src/fleet_rlm/rlm/instructions.py`. Small fragments (base, REPL ordering, tool guidance, optional recursion guidance, verification/SUBMIT, discovery) are composed with `compose_rlm_instructions`, and `root_signature_for_recursion` re-composes them with the actual recursion policy and appends selected Skill bodies exactly once. The default `FleetRLMSignature.instructions` uses `recursion_enabled=True`.

## LM factory and provider resolution

`src/fleet_rlm/rlm/lm_factory.py` builds stock `dspy.LM` instances (normalized LiteLLM-backed API), never calling `litellm` directly:

- `normalize_model_id` enforces the `provider/model` form. A bare id gets the `openai/` prefix because LiteLLM requires a provider even for gateway-local models.
- `build_lm` passes `api_key`, `api_base` (from `sanitize_base_url`), `max_tokens`, `temperature`, `reasoning_effort`, `model_type="chat"`, `cache`, and `num_retries` as kwargs.
- `build_model_bundle` builds explicit Root and Sub roles from the selected TOML profile; both roles must resolve an API key from their named environment variable or construction fails.
- `LMTier` models (FRONTIER, WORKER, FAST) target the Databricks AI Gateway path. FRONTIER is reserved for offline GEPA optimization and must never run inside a live Turn; WORKER is the live root model, FAST the sub-model and inner-loop tier.

`RLMModelBundle` in `src/fleet_rlm/rlm/model_bundle.py` holds `root_lm`, `sub_lm`, and an optional `utility_lm`. `fork_for_child` copies Root/Sub runtimes with `lm.copy(num_retries=0)` and wraps `forward`/`aforward` so every child LM call carries a deadline-bound `timeout`. See [Recursive calls](systems--rlm-runtime--recursive-calls).

## Integration points

- The [Turn pipeline](systems--turn-pipeline) prepares `RLMExecutionSpec` (tools, skill cards, output schema) which the runner feeds into the factory alongside the `RLMModelBundle` and `RLMOptions` resolved from `config/fleet.toml`.
- The [Interpreter contract](systems--rlm-runtime--interpreter-contract) supplies the caller-owned interpreter consumed as the first positional argument of `acall`.
- [Recursive calls](systems--rlm-runtime--recursive-calls) reuse `build_native_rlm` and `RLMOptions` for child RLMs with `child_max_*` limits and `RecursiveSubtaskSignature`.
- `assert_dspy_version` runs during composition before any Daytona inventory starts.

## Entry points for modification

- Change execution limits: `config/fleet.toml` `[defaults.rlm]`, mirrored by `RLMOptions` defaults.
- Change the model-visible signature or its instructions: `src/fleet_rlm/rlm/signature.py` and `src/fleet_rlm/rlm/instructions.py`.
- Change what the RLM sees: the DTOs in `src/fleet_rlm/rlm/input_models.py` and the serialization in `src/fleet_rlm/rlm/inputs.py`.
- Change model resolution or tiers: `src/fleet_rlm/rlm/lm_factory.py` and `src/fleet_rlm/rlm/model_bundle.py`.
- Change trajectory/usage normalization or the version pin: `src/fleet_rlm/rlm/dspy_contract.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/dspy_contract.py` | Construction, trajectory/usage normalization, version pin |
| `src/fleet_rlm/rlm/factory.py` | `RLMFactory.create`, never reuses a previous module |
| `src/fleet_rlm/rlm/signature.py` | `FleetRLMSignature` and recursion-aware instruction composition |
| `src/fleet_rlm/rlm/inputs.py` | One bounded serialization of the model-visible payload |
| `src/fleet_rlm/rlm/input_models.py` | Strict closed pydantic DTOs |
| `src/fleet_rlm/rlm/instructions.py` | Composable Root instruction fragments |
| `src/fleet_rlm/rlm/lm_factory.py` | Stock `dspy.LM` construction, `normalize_model_id`, tiers |
| `src/fleet_rlm/rlm/model_bundle.py` | Root/Sub roles and child runtime fork |

Contract tests live in `tests/contracts/backend/test_dspy_rlm_constructor.py`, `test_native_dspy_fastapi_vertical_slice.py`, `test_rlm_history_retrieval.py`, and `test_host_tool_submit_binding.py`. Related: [Interpreter contract](systems--rlm-runtime--interpreter-contract), [RLM runtime overview](systems--rlm-runtime).
