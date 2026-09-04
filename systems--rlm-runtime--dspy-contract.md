# DSPy contract
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/rlm/program.py` is the program-construction entry point.
`src/fleet_rlm/rlm/_dspy_compat.py` isolates the certified DSPy `3.3.1`
adapter, callbacks, JSON action protocol, interpreter contract, and final
output helpers. Together they define the boundary from policy-selected
`dspy.LM` roles to one fresh `dspy.RLM` per invocation.

## Directory layout

```text
src/fleet_rlm/rlm/
├── _dspy_compat.py  # exact DSPy release guard, adapter, callbacks, FinalOutput
├── program.py       # options, model bundle, signatures, inputs, RLM builder
├── runtime.py       # RLMRunner and provider compatibility probe
├── recursion.py     # child RLM tools and shared delegation metrics
└── result.py        # prediction and usage validation
```

## Key abstractions

| Type / function | File | Description |
| --- | --- | --- |
| `CERTIFIED_DSPY_VERSION` | `src/fleet_rlm/rlm/_dspy_compat.py` | Exact supported release, `3.3.1`. |
| `assert_dspy_version()` | `src/fleet_rlm/rlm/_dspy_compat.py` | Fails composition unless the installed version matches exactly. |
| `FleetJSONAdapter` | `src/fleet_rlm/rlm/_dspy_compat.py` | Bounded corrective re-ask and action normalization around DSPy's JSON adapter. |
| `bind_native_rlm_observer()` | `src/fleet_rlm/rlm/_dspy_compat.py` | Installs the run-local reasoning and trace callbacks. |
| `RLMOptions` | `src/fleet_rlm/rlm/program.py` | Exact `max_iters`, `max_llm_calls`, and `max_output_chars` options. |
| `RLMModelBundle` | `src/fleet_rlm/rlm/program.py` | Root/Sub `dspy.LM` roles with isolated deadline-bound copies. |
| `build_native_rlm()` | `src/fleet_rlm/rlm/program.py` | Fresh native `dspy.RLM` with Daytona's caller-owned interpreter factory. |
| `FleetRLMSignature` | `src/fleet_rlm/rlm/program.py` | Root request, Session context, Skills, Attachments, and answer contract. |
| `probe_root_lm()` | `src/fleet_rlm/rlm/runtime.py` | Startup probe for multi-step actions, typed submit, and recursive protocol behavior. |

## How it works

### Exact version guard

`assert_dspy_version()` runs during composition before provider resources are
started. It accepts only `3.3.1`, including no other patch, minor, or
pre-release. The lock and `pyproject.toml` pin the same release. This protects
the exact native `dspy.RLM` constructor keywords, interpreter injection
attributes, public `Prediction.trajectory` shape, JSON action protocol, and
`SUBMIT`/`FinalOutput` behavior Fleet verifies.

### Construction and invocation

```mermaid
graph TD
    Policy["Settings"] --> Bundle["build_model_bundle"]
    Bundle --> Models["RLMModelBundle"]
    Policy --> Options["rlm_options"]
    Models --> Factory["RLMFactory"]
    Options --> Factory
    Factory --> Build["build_native_rlm"]
    Build --> RLM["fresh dspy.RLM"]
    RLM --> Call["acall(interpreter, **named_inputs)"]
    Inputs["build_rlm_input_kwargs"] --> Call
    Interpreter["caller-owned Daytona interpreter"] --> Call
```

The native constructor installs `daytona_provider_contract` as its
`interpreter_factory`; an omitted interpreter raises a configuration error
instead of silently creating a DSPy default. The runner passes the interpreter
positionally at `acall` time. Fleet owns interpreter shutdown.

Root and Sub model instances are process-scoped templates. `bind_turn_deadline`
copies real DSPy LMs before adding Turn-specific deadline and retry wrappers.
`fork_for_child` copies them again for a child runtime. No mutable deadline
wrapper is accumulated on the shared template.

Each call uses scoped `dspy.context(...)` with the Turn-local Root LM,
`dspy.JSONAdapter()`, callbacks, and `track_usage=True`. Fleet does not call
`dspy.configure()`, so concurrent Turns keep provider state isolated.

### Inputs and outputs

`program.py` defines strict frozen Pydantic DTOs for Session context, Skill
cards, Attachments, workspace capability, and workspace-memory injection.
`build_rlm_input_kwargs()` validates and JSON-serializes the prepared payload
once immediately before the native call.

`result.py` validates declared output annotations, strict JSON shape, non-blank
answers, output-character limits, usage fields, and private-value rejection.
It rejects credentials, DSNs, private host paths, stack dumps, and prompt
dumps rather than rewriting them. Public failure text is closed.

### Provider probe

`probe_root_lm()` runs a real multi-iteration RLM probe with typed `SUBMIT` and
one bounded `rlm_query` child. It raises `RLMProviderContractError` for parse,
trajectory, submission, or recursion-contract failures before a user Turn
uses the provider.

## Integration points

- The runner is the only Turn caller of `build_native_rlm`; see
  [RLM runtime](systems--rlm-runtime).
- The interpreter injection and `FinalOutput` protocol are detailed in
  [Interpreter contract](systems--rlm-runtime--interpreter-contract).
- Settings resolution comes from
  [Configuration](systems--configuration); child options come from
  [Recursive calls](systems--rlm-runtime--recursive-calls).

## Entry points for modification

- Change the certified release only with the lock, adapter contract, and
  provider probe together.
- Change input or output contracts in `program.py` and `result.py`.
- Change model copying or provider construction in `RLMModelBundle` and
  `build_model_bundle()` in `program.py`.
- Change callback or action parsing behavior in `_dspy_compat.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/rlm/_dspy_compat.py` | DSPy release guard, adapter, callbacks, and interpreter helpers |
| `src/fleet_rlm/rlm/program.py` | Model roles, signatures, inputs, and native constructor |
| `src/fleet_rlm/rlm/runtime.py` | Runner and provider probe |
| `src/fleet_rlm/rlm/result.py` | Prediction, usage, and public-value validation |
| `docs/how-to-guides/dspy-integration.md` | Narrative DSPy/Daytona contract |
