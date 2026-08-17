# DSPy contract

Active contributors: Zachary BENSALEM, Zochory

## Purpose

`src/fleet_rlm/rlm/dspy_contract.py` defines Fleet's contract with DSPy. It pins the supported DSPy version, owns the fresh-RLM constructor seam, validates predictions and usage coming back out of DSPy, and houses the two run-local DSPy callbacks that feed live reasoning events and MLflow tracing. Surrounding modules (`factory.py`, `model_bundle.py`, `lm_factory.py`, `signature.py`, `inputs.py`, `input_models.py`, `provider_probe.py`, `errors.py`) complete the seam from TOML policy to one pinned `await rlm.acall(interpreter, **named_inputs)` per Turn.

## Directory layout

```
src/fleet_rlm/rlm/
├── dspy_contract.py    # version pin, RLMOptions, build_native_rlm, prediction/usage validation, callbacks
├── factory.py          # RLMFactory over build_native_rlm
├── model_bundle.py     # RLMModelBundle Root/Sub/utility roles, child forking
├── lm_factory.py       # build_lm / build_model_bundle via stock dspy.LM
├── signature.py        # FleetRLMSignature + recursion-aware instruction composition
├── instructions.py     # Instruction fragments consumed by signature.py
├── input_models.py     # Strict Pydantic DTOs for the model-visible input boundary
├── inputs.py           # build_rlm_input_kwargs; single serialization before acall
├── provider_probe.py   # probe_root_lm compatibility probe
└── errors.py           # RLMConfigError family
```

## Key abstractions

| Type / function | File | One-line description |
|---|---|---|
| `assert_dspy_version()` | `src/fleet_rlm/rlm/dspy_contract.py` | Rejects anything outside DSPy 3.3.x releases, including pre-releases and 3.4+ |
| `RLMOptions` | `src/fleet_rlm/rlm/dspy_contract.py` | `max_iters`, `max_llm_calls`, `max_output_chars`; names mirror DSPy 3.3.x constructor keywords exactly |
| `build_native_rlm()` | `src/fleet_rlm/rlm/dspy_contract.py` | One fresh `dspy.RLM`; installs a fail-closed `interpreter_factory` (`_missing_caller_owned_interpreter`) |
| `PredictionResult` / `prediction_result()` | `src/fleet_rlm/rlm/dspy_contract.py` | Validates declared outputs through their Pydantic annotation, then strict JSON with a character budget |
| `normalize_prediction_trajectory()` | `src/fleet_rlm/rlm/dspy_contract.py` | Converts `Prediction.trajectory` into a tuple of strictly typed `TrajectoryStep` records |
| `RLMUsage` / `observed_usage()` | `src/fleet_rlm/rlm/dspy_contract.py` | Closed usage shape read only from public Prediction surfaces, allowlisted keys, no estimates |
| `_RLMReasoningCallback` | `src/fleet_rlm/rlm/dspy_contract.py` | DSPy module start/end callback that emits bounded `RLMReasoning` events per action iteration |
| `_RLMTraceCallback` | `src/fleet_rlm/rlm/dspy_contract.py` | DSPy LM callback that opens root/sub MLflow spans and records delegation metrics |
| `RLMFactory` | `src/fleet_rlm/rlm/factory.py` | Runner-facing factory; fresh module every time |
| `RLMModelBundle` | `src/fleet_rlm/rlm/model_bundle.py` | Root steers, Sub answers `llm_query`; `fork_for_child()` returns copied runtimes with deadline-bound LM calls |
| `build_model_bundle()` | `src/fleet_rlm/rlm/lm_factory.py` | Builds stock `dspy.LM` roles from TOML policy; credentials come only from policy-referenced environment variables |
| `FleetRLMSignature` | `src/fleet_rlm/rlm/signature.py` | Default Root signature: `request`, `session_context`, `skill_cards`, `attachments` inputs, `answer` output |
| `build_rlm_input_kwargs()` | `src/fleet_rlm/rlm/inputs.py` | Validates and JSON-serializes the bounded input payload once, immediately before `acall` |
| `probe_root_lm()` | `src/fleet_rlm/rlm/provider_probe.py` | Runs a real multi-iteration probe including one `rlm_query` child to prove the configured Root LM speaks Fleet's protocol |

## How it works

### Version pinning strategy

`assert_dspy_version()` runs at composition before resources start. It accepts only releases in the 3.3 minor line: patch releases within 3.3 are fine, pre-releases and any other minor (3.4 and up) raise `RuntimeError`. The reason is that Fleet's interpreter-injection seam depends on stock `dspy.RLM` behavior that is only verified against the 3.3 line: the `_inject_execution_context` probing (`tools.update`, `output_fields` assignment, `_tools_registered` reset), `Prediction.trajectory` as a list of `reasoning`/`code`/`output` mappings, `max_iters` as the iteration-budget keyword, and the JSON action protocol with `dspy.JSONAdapter()`. The current lock resolves DSPy 3.3.0. A dedicated CI workflow (`check-dspy-pin`) keeps the pin honest, and `docs/how-to-guides/dspy-integration.md` states the contract: Fleet stays on DSPy's public program and LM call surfaces and does not opt into DSPy's experimental typed LM API while the 3.3.x line is selected.

### Construction and invocation

```mermaid
graph TD
    policy[TOML profile] -->|LLMRoleSettings| bundle[build_model_bundle]
    bundle --> models[RLMModelBundle]
    options[RLMOptions from policy] --> factory[RLMFactory]
    models --> factory
    signature[FleetRLMSignature + instructions] --> factory
    factory --> build[build_native_rlm]
    build --> rlm[fresh dspy.RLM]
    inputs[build_rlm_input_kwargs] --> acall[await rlm.acall]
    rlm --> acall
    interp[Caller-owned interpreter] --> acall
    acall --> pred[Prediction]
    pred --> pr[prediction_result]
    pred --> traj[normalize_prediction_trajectory]
```

Key contract rules, each owned at the seam in `src/fleet_rlm/rlm/dspy_contract.py`:

- Fresh per Turn. `RLMFactory.create()` in `src/fleet_rlm/rlm/factory.py` always returns a new module. Under the pinned 3.3.x line `RLM` owns one immutable `REPLHistory` per `acall` invocation, so reuse would mix histories.
- `max_iters` end-to-end. The public configuration key is `rlm.max_iters`; `RLMOptions.max_iters` passes straight to `dspy.RLM(max_iters=...)` with no alias. Policies carrying the legacy pre-3.3 iteration key fail validation.
- Caller-owned interpreter. Construction never accepts an interpreter. The installed `interpreter_factory` raises `RLMConfigError("native RLM execution requires a caller-owned interpreter")` instead of letting DSPy build its default. At invocation the runner passes the interpreter as the first positional argument: `await rlm.acall(interpreter, **named_inputs)`. Fleet, or a child lease, owns shutdown; DSPy must not shut it down.
- Scoped context, not global. Execution wraps the call in `dspy.context(lm=root_lm, adapter=dspy.JSONAdapter(), callbacks=[_RLMTraceCallback(...)], track_usage=True)`. There is no `dspy.configure()`, so concurrent Turns with different models cannot contaminate each other.

### Inputs and outputs

`src/fleet_rlm/rlm/input_models.py` defines frozen, strict, `extra="forbid"` Pydantic DTOs (`SessionContextInput`, `SkillCardInput`, `AttachmentInput`, and helpers). `build_rlm_input_kwargs()` in `src/fleet_rlm/rlm/inputs.py` validates the prepared session manifest, skill cards, attachments, and the bounded workspace-memory digest once, then `model_dump(mode="json")` produces the exact JSON payload the signature annotates. This is the single serialization point before `acall`. When prepared attachment context exists, an `AttachmentContextCapsule` (a `dspy.SandboxSerializable`) replaces the metadata list so the interpreter receives a checksummed manifest instead of duplicated bytes.

On the way out, `prediction_result()` encodes every declared output through its annotation with `TypeAdapter`, enforces strict JSON (finite floats, string keys), requires a non-blank `answer`, enforces the `max_output_chars` budget on the serialized outputs, and runs `validate_declared_public_value()` from `src/fleet_rlm/rlm/sanitize.py` so private material (credentials, DSNs, host paths, stack dumps, prompt dumps) fails the Turn cleanly rather than leaking. Anything invalid raises `PredictionOutputError`, whose public messages are the closed strings "Turn output is invalid" or "Turn output is too large".

### Provider probe

`probe_root_lm()` in `src/fleet_rlm/rlm/provider_probe.py` executes a real probe RLM: at least three REPL iterations, one `rlm_query` recursive child call, and a typed `SUBMIT(answer=...)`. Parse failures, missing multi-step trajectory, missing typed output, or a recursion that never fired each raise `RLMProviderContractError`, so an incompatible Root LM is caught at startup rather than inside a user Turn.

## Integration points

- The runner in `src/fleet_rlm/rlm/runner.py` is the only caller of `build_native_rlm()` for Turns; see [RLM runtime](systems--rlm-runtime).
- Interpreter injection knowledge is split out to [Interpreter contract](systems--rlm-runtime--interpreter-contract).
- LM telemetry flows into MLflow spans; see [Observability](systems--observability).
- Settings resolution that feeds `build_model_bundle()` comes from `src/fleet_rlm/config.py`; recursion limits from the same TOML policy feed `RecursiveRLMOptions` (see [Recursive calls](systems--rlm-runtime--recursive-calls)).

## Entry points for modification

- Bump the DSPy version: change `assert_dspy_version()` in `src/fleet_rlm/rlm/dspy_contract.py`, the lock, and the CI `check-dspy-pin` workflow together, and re-verify the inject seam in `src/fleet_rlm/rlm/dspy_interpreter_contract.py` against the new `dspy.RLM` source.
- Add or change declared outputs: edit `FleetRLMSignature` in `src/fleet_rlm/rlm/signature.py`; validation automatically follows the annotations in `prediction_result()`.
- Add a model role: extend `RLMModelBundle` in `src/fleet_rlm/rlm/model_bundle.py` and `build_model_bundle()` in `src/fleet_rlm/rlm/lm_factory.py`.
- Tighten or widen input shape: `src/fleet_rlm/rlm/input_models.py` and `build_rlm_input_kwargs()` in `src/fleet_rlm/rlm/inputs.py`.

## Key source files

| File | Why it matters |
|---|---|
| `src/fleet_rlm/rlm/dspy_contract.py` | Version pin, constructor seam, usage/prediction validation, callbacks |
| `src/fleet_rlm/rlm/lm_factory.py` | Stock `dspy.LM` construction from policy; `normalize_model_id`, `sanitize_base_url` |
| `src/fleet_rlm/rlm/model_bundle.py` | Role ownership and child LM copying with deadlines |
| `src/fleet_rlm/rlm/signature.py`, `src/fleet_rlm/rlm/instructions.py` | Root signature and instruction composition |
| `src/fleet_rlm/rlm/inputs.py`, `src/fleet_rlm/rlm/input_models.py` | Strict typed input boundary |
| `src/fleet_rlm/rlm/provider_probe.py` | Startup protocol compatibility proof |
| `docs/how-to-guides/dspy-integration.md` | Narrative contract referenced by these modules |
