# Routes and signatures

Active contributors: Zachary Bensalem

## Purpose

This page collects the vocabulary that shapes every model call: the three route
values, the typed choice models that constrain decisions, the stopping rules that
both the task signature and the sandbox instructions use, and the DSPy signatures
themselves. All of it lives in `src/fleet_rlm/engine/signatures.py`, except the
choice-type constructor in `src/fleet_rlm/dspy_support.py`.

The reason it is one file is optimization. GEPA rewrites instruction text, and it
identifies predictors by their signature and field names. Renaming a field or
moving a signature changes the identity of the thing being optimized.

## Route

`Route` is a `StrEnum` with three values, and those values are simultaneously the
HTTP-facing vocabulary, the trace tag, and the gold-label vocabulary:

| Value | Program | Execution |
| --- | --- | --- |
| `direct` | `dspy.ChainOfThought(DirectAnswer)` | No code, no files, no Skills |
| `flex` | `dspy.Flex(FleetTask, tools=...)` | Daytona Python for one bounded workflow |
| `rlm` | `dspy.RLM(FleetTask, tools=..., sub_lm=...)` | Daytona Python plus child agents |

`parse_route(value)` normalizes anything route-shaped: a `Route`, a string, a
decision object with a `.value`, or `None`. It returns `None` when the value is
absent or not one of the three names, so a stored Turn or a label with a stale
route does not crash scoring. It never guesses a route.

Strict execution modes (`rlm`, `flex`) bypass triage entirely. Hybrid mode asks
`TurnTriage` to choose. In every mode, a Turn with a selected dataset context
cannot take `direct`. The routing logic itself is described in
[routing and programs](systems--engine--routing-and-programs).

## Choice types

`make_choice_type(options)` builds a DSPy `Choice` model from
`((value, description), ...)` pairs. It checks that the installed DSPy exposes
`Choice.__class_getitem__` and returns a validated Pydantic model subclass.

Two module-level types are built this way:

- `TRIAGE_ROUTE` with `direct`, `flex`, and `rlm`, each carrying its one-line
  description. `TRIAGE_CRITERIA` holds the longer definition, examples, and
  negative examples used by `Predict.set_criteria` on the triage predictor.
- `SKILL_RELEVANCE` with `relevant` and `not_relevant`. `SkillRelevance` uses it as
  its output field, so the model cannot answer with free text.

`item_decision(choices)` builds a fresh signature per call for the batched Jev
decision tool. Each supplied choice becomes both value and description, which makes
the model a closed classifier over the caller's labels.

Choice types matter for two reasons: they make an invalid decision a validation
error rather than a string that later parsing has to interpret, and they keep
confidence and backend metadata available on the decision object for traces.

## Signatures

| Signature | Inputs | Outputs | Used by |
| --- | --- | --- | --- |
| `TurnTriage` | `task`, `workspace_manifest`, `skills_catalog` | `route` (`TRIAGE_ROUTE`) | Hybrid routing |
| `SkillRelevance` | `task`, `skill_name`, `skill_description` | `relevance` (`SKILL_RELEVANCE`) | TypeSafe Jev Skill preload |
| `FleetTask` | `workspace_manifest`, `skills_catalog`, `memory_summary`, `session_history`, `execution_route`, `task`, `context` | `answer`, `learned_skill_note` | Both Flex and RLM |
| `DirectAnswer` | `memory_summary`, `session_history`, `task` | `answer` | Direct chain-of-thought |
| `ChildTask` | `subtask` | `findings` | Delegated child investigation |
| `AnswerJudge` | `task`, `expected_answer`, `candidate_answer` | `is_correct`, `is_safe`, `critique` | Evaluation with gold |
| `TurnJudge` | `task`, `candidate_answer` | `is_correct`, `is_safe`, `critique` | Evaluation without gold |
| `item_decision(choices)` | `item`, `question` | `decision` (generated choice type) | Batched Jev decisions |

### FleetTask

`FleetTask` is a class-based `dspy.Signature` because its docstring carries
instructions that GEPA can rewrite. The docstring includes the delegation guidance
("delegate independent subtasks together with `spawn_agents`", child inputs as
`files/...` paths), the exact submission form
`SUBMIT(answer=..., learned_skill_note=...)`, and `STOPPING_RULES`.

`context` is typed `Any` on purpose. It may be `None`, a `WorkspaceDataset`, or a
`_FlexDatasetInput` wrapper; the model is told to inspect data in Python rather
than guess. The remaining inputs are rendered text: a path manifest, the Stage-1
Skill catalog, the bounded memory summary, and rendered session history.

`learned_skill_note` may be an empty string. The instructions state that explicitly
so the model does not delay submission to invent a note.

### DirectAnswer, ChildTask

These are compact `make_signature` strings, not classes, because neither needs
long instructions. `DirectAnswer` deliberately has no catalog, manifest, or context
field: it cannot inspect the workspace, which is why datasets block this route.
`ChildTask` takes only a subtask and returns findings; a child's tools and limits
are passed outside the signature.

### AnswerJudge and TurnJudge

Both return the same three outputs and instruct the model to judge correctness and
safety separately. `AnswerJudge` compares against `expected_answer` and tells the
judge to ignore formatting, stated rounding, and extra explanation, while treating
unsupported facts and swapped value associations as incorrect. `TurnJudge` has no
gold answer, so it must work arithmetic itself and marks an answer incorrect when
unsure. Neither judge is a FleetTask input; gold stays on the scoring side.

## STOPPING_RULES

`STOPPING_RULES` is a single module-level string. It is imported by the sandbox
execution instructions as well as embedded in `FleetTask`, so the host prompt and
the in-sandbox guidance cannot drift apart. It encodes:

- Submit once the answer and one supporting check agree.
- Reuse computed variables; do not start a second independent implementation for
  reassurance.
- A self-consistency check on the same value counts as the supporting check;
  describe it honestly rather than as independent verification.
- Learned notes and memory are unreviewed hints, never a known reference value.
- Copy figures, strings, and syntax from sandbox output; print precision
  parameters that a note retains.
- Keep the final submission short and omit a note when it is unnecessary.

These are behavioral rules, not validation. The sandbox's `SUBMIT` grounding guard
enforces the part that can be checked mechanically; see
[interpreter and bridge](systems--sandbox--interpreter-and-bridge).

## Field stability for GEPA

The module docstring states the contract: "GEPA tunes these instructions; keep
field names stable." In practice this means:

- A field name is part of the signature identity used by candidate artifacts and
  serialized programs. Renaming `memory_summary` changes the predictor's shape.
- Input order is part of how trace inputs map back to gold examples. The dataset
  loader names `workspace_manifest`, `skills_catalog`, `memory_summary`,
  `session_history`, and `task` explicitly when rebuilding examples.
- Adding a required input to `FleetTask` means every replay snapshot, example, and
  candidate must supply it, so additions need a versioning story rather than a
  silent edit.
- `fleet_metric` reads outputs by name (`answer`, `lm_calls`, `sandbox_errors`,
  `submit_rejections`, `budget_breakdown`, `execution_evidence`), so output names
  are equally load-bearing.

Changing instruction text is expected and is what optimization does. Changing the
field set is an interface change and needs matching changes in datasets, traces,
and candidate validation.

## How a Turn moves through the signatures

```mermaid
graph TD
    A[Turn task] --> B{mode strict?}
    B -- rlm --> F[FleetTask under RLM]
    B -- flex --> G[FleetTask under Flex]
    B -- hybrid --> C[TurnTriage]
    C -->|direct| D[DirectAnswer]
    C -->|flex| E[SkillRelevance] --> G
    C -->|rlm| H[SkillRelevance] --> F
    F --> I[ChildTask via spawn tools]
    G --> I
    F --> J[answer, learned_skill_note]
    G --> J
    D --> K[answer]
```

Judges run after the fact over stored or traced answers, not inside the Turn.

## Key source files

| Path | Role |
| --- | --- |
| `src/fleet_rlm/engine/signatures.py` | `Route`, `parse_route`, choice types, all signatures, `STOPPING_RULES` |
| `src/fleet_rlm/dspy_support.py` | `make_choice_type`, pinned DSPy adapter internals |
| `src/fleet_rlm/engine/programs.py` | Predictors built from these signatures, Skill selection, routing |
| `src/fleet_rlm/engine/delegation.py` | `ChildTask` use and spawn tools |
| `src/fleet_rlm/optimize/scorers.py` | Judges and `fleet_metric` |
| `src/fleet_rlm/optimize/dataset.py` | Field names used when rebuilding examples |

## Related

- [Turn pipeline](systems--engine--turn-pipeline)
- [Routing and programs](systems--engine--routing-and-programs)
- [Delegation](systems--engine--delegation)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
- [Sessions and turns](primitives--session-and-turn)
- [Evaluation reference](systems--optimization--evaluation-and-metrics)
