# TypeSafe skill selection

Active contributors: Zachary Bensalem

Skill preloading is optional and backend-dependent. When a TypeSafe Jev API key is configured, the
engine asks a typed classifier whether each catalog Skill applies to the task, then appends the full
instructions of up to three relevant Skills to the catalog. Without that key the catalog is used as
is. The path is deliberately failure-tolerant: a selection error degrades to the catalog instead of
failing the Turn.

## Purpose

A catalog entry carries a name and one sentence. That is enough for the model to call `use_skill`,
but it costs a round trip. Preloading the instructions of the two or three Skills that clearly match
removes that round trip for common tasks. The classifier exists to make that preload a measured
decision rather than a heuristic over keywords.

The mechanism is one predictor per Skill, batched within one Turn. It runs after routing so it can
skip the context-free route, and its decisions are recorded in the trace, the event stream, and the
budget breakdown.

## Configuration

| Setting | Default | Notes |
| --- | --- | --- |
| `FLEET_TYPESAFE_API_KEY` (or `TYPESAFE_API_KEY`) | unset | Credential is environment-only; selecting this backend requires it |
| `FLEET_TYPESAFE_MODEL` | `jev-1.14.0` | Surfaced in the TOML schema as `[decision] model` |

`FleetSettings.build_lms()` constructs `TypeSafe(typesafe_model, api_key=...)` only when the key is
present. If the key is set but the DSPy `typesafe` extra is not installed, startup raises
`RuntimeError("TypeSafe routing requires the DSPy 'typesafe' extra")`. With no key, the Jev LM is
`None`, and the engine uses the configured sub model for routing and skips Skill selection.

See [Configuration](reference--configuration) for the full precedence rules and the
environment-only credential list.

## Key abstractions

| Abstraction | Code | Role |
| --- | --- | --- |
| `SkillRelevance` | `src/fleet_rlm/engine/signatures.py` | Inputs `task`, `skill_name`, `skill_description`; output `relevance` |
| `SKILL_RELEVANCE` | `src/fleet_rlm/engine/signatures.py` | Choice of `relevant` and `not_relevant` with descriptions |
| `skill_selector` | `src/fleet_rlm/engine/programs.py` | `dspy.Predict(SkillRelevance)` held on `AdaptiveFleetEngine` |
| `_select_skills` | `src/fleet_rlm/engine/programs.py` | Batches decisions, preloads bodies, emits the event |
| `decision_usage` | `src/fleet_rlm/lm_usage.py` | Records reported token usage on the selection span |
| `decision_evidence` | `src/fleet_rlm/lm_usage.py` | Copies raw choice, probabilities, confidence, backend, model |

## How it works

```mermaid
sequenceDiagram
    participant E as AdaptiveFleetEngine
    participant C as skills_catalog
    participant J as TypeSafe Jev
    participant V as /workspace/skills
    participant T as Trace and events

    E->>E: _route() chooses direct, flex, or rlm
    alt route is direct, Jev missing, or catalog empty
        E-->>C: return catalog unchanged
    else selection applies
        E->>E: take first 20 catalog entries
        E->>E: consume_budget(len(entries), skill_selection)
        E->>J: batch SkillRelevance over entries
        J-->>E: decision per Skill
        E->>E: keep relevant, cap at 3
        loop each selected Skill
            E->>V: read skills/<name>/SKILL.md
            V-->>E: text, truncated to 20,000 characters
        end
        E->>T: span typesafe_skill_selection plus skill_selection event
        E-->>C: catalog plus preloaded_skill blocks
    end
```

The selector receives one `dspy.Example` per Skill with `task`, `skill_name`, and
`skill_description`, all marked as inputs. `batch` runs them with at most eight threads. Each
prediction's `relevance` is a Choice; the engine reads its `.value` and keeps `relevant` decisions in
catalog order, then slices to three.

Preloading reads the Skill's `SKILL.md` from the Session Volume through the sandbox manager, not from
the local disk. That keeps the preloaded text identical to what `use_skill` would return. The body is
truncated to 20,000 characters and any literal `</preloaded_skill>` is removed before wrapping:

```xml
<preloaded_skill name="tabular-analysis">
<full SKILL.md text, or its first 20,000 characters>
</preloaded_skill>
```

The blocks are appended to the catalog with a newline, so the final `skills_catalog` input contains
the `<available_skills>` block followed by zero to three `<preloaded_skill>` blocks. A Skill whose
file cannot be read is silently skipped; it remains discoverable through `use_skill`.

## Budget and evidence

The engine calls `consume_budget(len(skills), category="skill_selection")` before the batch, so one
shared budget unit is charged per candidate Skill evaluated, not per Skill selected. The charge is
counted in `lm_calls`, which means it affects the efficiency term of `fleet_metric` and therefore
GEPA scores. A catalog of 20 entries costs 20 units even when nothing is relevant.

Evidence is recorded in three places:

1. The `typesafe_skill_selection` MLflow span carries the task, the candidate Skill names, the
   selected names, and the per-Skill decisions.
2. `decision_usage` attributes reported token counts to that span, and `decision_evidence` adds
   `raw_choice`, `probabilities`, `confidence`, `backend`, and `model` when the backend supplies them.
3. `sandbox_mgr.emit("skill_selection", selected=..., decisions=...)` sends the same selection to the
   terminal client, where the Turn card shows the preloaded names.

Missing evidence stays null. Confidence from a generative backend is recorded, not calibrated, and no
threshold is fitted at runtime.

Failure handling is intentionally blunt. Any exception other than a finished Turn is logged and the
catalog is returned unchanged. A TypeError from a backend that returns an unexpected object, a
timeout, or a malformed Choice therefore costs the preload, not the Turn. The event is not emitted in
that path, so a failed selection is visible by its absence rather than by a partial decision list.

## GEPA tunability

`skill_selector` is a named DSPy predictor on `AdaptiveFleetEngine`, so `tunable_components` includes
its instruction text and GEPA may rewrite it alongside triage, direct answer, and RLM predictors. The
`SkillRelevance` signature, its input and output fields, and the two Choice values are not changed by
GEPA. Selections affect the `skills_catalog` input of the downstream program, so a rewritten selector
instruction can change routes and answers indirectly.

Because every candidate Skill costs a budget unit, a selector instruction that reads the catalog more
narrowly does not reduce the charge. The cost is in the candidate count, not the verdict count.

## Integration points

- Routing happens first; see [Routing and programs](systems--engine--routing-and-programs).
- The catalog and preloaded blocks feed `FleetTask`; see [Engine](systems--engine).
- Selection decisions appear in `budget_breakdown["skill_selection"]`; see
  [Session and workspace](systems--session-and-workspace).
- Skill-use diagnostics in offline evaluation read sandbox helper receipts, not the selector; see
  [Evaluation and metrics](systems--optimization--evaluation-and-metrics).

## Entry points for modification

- Change the selector wording or Choice descriptions in `SkillRelevance` and `SKILL_RELEVANCE` in
  `src/fleet_rlm/engine/signatures.py`.
- Change the candidate cap or thread count in `_select_skills`.
- Change preload size or tag handling in `_select_skills`; keep the `</preloaded_skill>` scrubbing.
- Change the backend through `FLEET_TYPESAFE_MODEL` and the `[decision]` TOML table, not by editing
  the factory.

Any change to selection behavior should be compared with `tests/fixtures/triage_cases.json` style
evidence: same backend, same inputs, recorded probabilities, and no aggregate regression.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/engine/programs.py` | `_select_skills`, preload limits, event emission |
| `src/fleet_rlm/engine/signatures.py` | `SkillRelevance` and `SKILL_RELEVANCE` |
| `src/fleet_rlm/config.py` | `typesafe_model`, `typesafe_api_key`, `build_lms` |
| `src/fleet_rlm/lm_usage.py` | `decision_usage`, `decision_evidence`, `without_mlflow_dspy_callback` |
| `src/fleet_rlm/tui/render.py` | `skill_selection` event rendering |
| `src/fleet_rlm/optimize/gepa.py` | `tunable_components` enumeration |

## Related

- [Skills](systems--skills)
- [Bundled and user skills](systems--skills--bundled-and-user-skills)
- [Routing and programs](systems--engine--routing-and-programs)
- [Skills progressive disclosure](features--skills-progressive-disclosure)
- [Configuration](reference--configuration)
- [Evaluation and metrics](systems--optimization--evaluation-and-metrics)
