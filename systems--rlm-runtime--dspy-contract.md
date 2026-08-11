# DSPy contract
Active contributors: Zachary BENSALEM

Fleet targets the released DSPy 3.3.x line. The dependency range is declared
in `pyproject.toml`, and
`assert_dspy_version()` rejects other minors and 3.3 prereleases before
composition starts. This page describes only the surfaces locked by Fleet's
source and contract tests.

## Constructor and invocation

`src/fleet_rlm/rlm/dspy_contract.py`
constructs the native module with the DSPy 3.3.x names:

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

Fleet deliberately does not pass `max_iterations` to DSPy, and the constructor
does not receive an interpreter. The returned module is invoked with the
caller-owned interpreter as the first positional argument:

```python
kwargs = build_rlm_input_kwargs(...)
prediction = await rlm.acall(interpreter, **kwargs)
```

`src/fleet_rlm/rlm/runner.py`
uses this native call for production execution. The private
`_missing_caller_owned_interpreter` factory fails closed if a caller omits the
interpreter rather than silently creating a DSPy default.

`RLMOptions` owns three positive limits: `max_iterations` (default 20),
`max_llm_calls` (default 50), and `max_output_chars` (default 10,000).
Recursive children receive a separate, smaller option set; see
[recursive calls](systems--rlm-runtime--recursive-calls).

## Signature inputs and instructions

The default
`src/fleet_rlm/rlm/signature.py`
declares:

| Field | Direction | Contract |
| --- | --- | --- |
| `request` | input | Current non-empty request, bounded to 100,000 characters by input preparation |
| `session_context` | input | Strict bounded Session metadata, recent previews, workspace capability, and optional Memory tail |
| `skill_cards` | input | Authorized Skill metadata only |
| `attachments` | input | Authorized immutable Attachment metadata, or the host-created context capsule |
| `answer` | output | Non-empty user-facing text within the configured output budget |

`src/fleet_rlm/rlm/inputs.py`
builds these values once. Pydantic DTOs in
`src/fleet_rlm/rlm/input_models.py`
are strict, frozen, and reject extra fields before JSON serialization. The
current `workspace_memory` injection is a bounded, untrusted tail; full
history and Memory remain host Tool surfaces.

`src/fleet_rlm/rlm/instructions.py`
composes plain instruction fragments. They establish that this RLM is a
REPL/code agent, not a retrieval module; use deterministic Python first; use
semantic LLM Tools only for bounded judgments; verify; and issue one typed
`SUBMIT` with keyword arguments. Recursive guidance is appended only when the
prepared execution spec exposes `rlm_query`.

Custom Skill Signatures may change declared fields and output schema, but they
retain JSON-compatible common inputs and the host's declared output contract.
`root_signature_for_recursion()` adds Fleet operating instructions without
mutating the original Signature.

## Native history and prediction

For each `RLM.acall`/`RLM.forward` invocation, native DSPy owns one
`REPLHistory`. The interpreter owns Python execution state; it must not create a
second history, mirror DSPy entries, or reset the history between action
iterations. The next action receives the accumulated native history, including
prior reasoning, code, and output.

On completion, DSPy exposes the interaction list as
`Prediction.trajectory`. Fleet strictly normalizes each mapping into
`TrajectoryStep(index, reasoning, code, output)` without mutating the
`Prediction`. Missing fields are treated as empty strings only when the
trajectory entry is otherwise a valid mapping; malformed shapes fail the
prediction contract.

The declared outputs are validated through their Pydantic annotations by
`prediction_result()`. The result freezes JSON-compatible values, requires a
non-empty `answer`, preserves the schema ID/version, and rejects oversized or
publicly unsafe values. A valid prediction is therefore not yet a committed
Turn: `RunLifecycle.finish()` still owns commit and Artifact promotion.

## Termination modes

The normal path is a typed `SUBMIT(answer=...)`, represented in DSPy's
prediction trajectory as a final interaction. If the native RLM exhausts its
action budget without a typed submission, DSPy's extraction path may produce a
typed result from the accumulated REPL history. Fleet records that case when
`prediction.final_reasoning == "Extract forced final output"` as
`native_extraction_fallback`; it does not invent a second execution grammar.

The pinned JSON adapter is installed in the runner's DSPy context. Fleet does
not use provider-native token streaming as a second action protocol; complete
trajectory rows are reconciled with interpreter observations after the call.

## Key tests

- `tests/contracts/backend/test_dspy_rlm_constructor.py`
- `tests/contracts/backend/test_native_rlm_tracer.py`
- `tests/unit/backend/rlm/test_dspy_contract.py`
- `tests/unit/backend/rlm/test_trajectory_projection.py`

For the interpreter side of this seam, see
[interpreter contract](systems--rlm-runtime--interpreter-contract). For live and durable
projection, see [events and Tools](systems--rlm-runtime--events-and-tools).
