# Hybrid routing

Active contributors: Zachary Bensalem

Hybrid routing chooses one of three execution routes for each Turn. It is the default Session
mode. The router is a DSPy predictor over the task, the workspace manifest, and the Skill catalog;
its typed label is the route that runs, with no later mapping step.

## Purpose

Most requests do not need the most expensive execution path. A greeting can be answered directly,
a single computation needs one bounded Python workflow, and an open-ended investigation needs the
iterative RLM loop. Hybrid routing picks the least expensive route that can plausibly satisfy the
request and records why.

Routing is a control decision, not a quality guarantee. A wrong route can still produce a correct
answer, and the recorded confidence of a generative router is self-reported rather than calibrated.

## Route vocabulary

| Route | Execution | Typical use |
| --- | --- | --- |
| `direct` | `dspy.ChainOfThought` over `DirectAnswer`; no code execution | Greetings, explanations from model knowledge |
| `flex` | `dspy.Flex` with Daytona Python and the delegation tools | One bounded Python or Skill workflow |
| `rlm` | `dspy.RLM` with Daytona Python, iteration, and optional child agents | Multi-part exploration where the next step depends on findings |

The `Route` `StrEnum` in `src/fleet_rlm/engine/signatures.py` is the single source of truth. Its
values are the wire names, trace values, persisted Turn field, and evaluation label. `parse_route`
accepts a decision object, stored string, trace value, or gold label and returns `None` when the
label is absent or unknown.

`TRIAGE_CRITERIA` supplies a definition, examples, and an explicit exclusion for each route. The
exclusions matter: `direct` is explicitly not for computed results, file analysis, Skills, or
independent investigation, and `rlm` is explicitly not a route that guarantees delegation.

## Modes

| Session mode | Behavior |
| --- | --- |
| `hybrid` (default) | Run `TurnTriage` and use its route, subject to the guards below |
| `rlm` | Enter the primary RLM without triage |
| `flex` | Enter Flex without triage |

Change the mode with `/mode hybrid`, `/mode rlm`, or `/mode flex`. The selection is persisted for
the Session and passed to the engine as `execution_mode`; a single request can also supply a mode
for that Turn. Strict modes bypass triage entirely, so they consume no routing budget unit.

## How it works

```mermaid
graph TD
    START[Turn starts] --> MODE{Session mode}
    MODE -->|rlm| RLM[Route rlm]
    MODE -->|flex| FLEX[Route flex]
    MODE -->|hybrid| JEV{TypeSafe backend configured}
    JEV -->|yes| TS[dspy Predict with TypeSafe LM]
    JEV -->|no| GEN[dspy Predict with generative sub LM]
    TS --> LABEL{Label parsed}
    GEN --> LABEL
    LABEL -->|direct| D[Route direct]
    LABEL -->|flex| FLEX
    LABEL -->|rlm| RLM
    LABEL -->|missing or unknown| FB[Fall back to rlm]
    TS -->|error| FB
    GEN -->|error| FB
    D --> CTX{Context selected}
    CTX -->|yes| OVER[Override to rlm, reason selected_context]
    CTX -->|no| EXEC[Execute route]
    OVER --> EXEC
    RLM --> EXEC
    FLEX --> EXEC
    FB --> EXEC
```

The triage call happens in `AdaptiveFleetEngine._route` in `src/fleet_rlm/engine/programs.py`:

1. Build the three inputs from the Turn: `task`, `workspace_manifest`, `skills_catalog`.
2. Run `TurnTriage` under a scoped `dspy.context`, using the TypeSafe Jev LM when configured and
   otherwise a budget-metered wrapper around the sub LM.
3. Read the typed `route` decision, retain its evidence, and parse the label.
4. Apply the fallback and context guards.
5. Emit the decision and attach it to the active trace span.

The triage choice type is `TRIAGE_ROUTE`, a typed choice whose descriptions restate the per-route
summary. Routing decides the route; Skill preloading runs afterward and never for `direct`.

### Fallback behavior

An exception during triage, a missing label, or an unparseable label routes to `rlm` with
`override_reason` set to `routing_error` or absent respectively. The RLM path is bounded by the
shared Turn budget and deadline, so a routing failure does not become an unbounded retry.

A selected context dataset blocks the context-free route. When `context` is not `None` and triage
returns `direct`, the effective route becomes `rlm` and `override_reason` is `selected_context`.
The engine emits a summary that says so rather than silently changing the route.

### Decision evidence

`decision_evidence` in `src/fleet_rlm/dspy_support.py` preserves what the backend actually
reported:

| Field | Meaning |
| --- | --- |
| `raw_choice` | The label the decision object carried, before route parsing |
| `probabilities` | Per-choice probabilities when the backend reports finite numeric values |
| `confidence` | Backend-reported confidence when it is finite; otherwise `null` |
| `backend` | `typesafe` or `generative` |
| `model` | The LM identifier, or `unknown` |

Missing evidence stays unavailable. Fleet does not synthesize a probability distribution or
calibrate generative confidence. A generative model's stated confidence is not demonstrated
calibration and should not be compared directly with TypeSafe probabilities.

The routing record combines that evidence with `effective_route` and `override_reason`. It is set
as the `fleet.routing` attribute on the current span, and emitted as a `triage_decision` stream
event with `mode`, `route`, `summary`, and `evidence`. The persisted Turn stores the effective
`route`; the trace keeps both the raw choice and the override reason.

### Budget accounting

Hybrid triage consumes one `routing` budget unit, whether the backend is TypeSafe or the metered
generative sub LM. Strict modes consume nothing for routing. The `budget_breakdown` in the Turn
result separates `routing` from `skill_selection` and `generation_query`.

## Integration points

- The route vocabulary is shared with evaluation labels and the `route_correctness` scorer, so
  changing a route value affects evaluation data.
- Skill preloading checks `route is Route.DIRECT` and skips selection for direct answers.
- GEPA can tune the `triage` predictor's instructions as an ordinary DSPy component. Structured
  criteria and unchanged inputs are compared with `tests/fixtures/triage_cases.json`.
- Strict mode is a deterministic invariant: no triage call, no routing evidence beyond the
  session-mode reason.

## Entry points for modification

- Change the route descriptions or exclusions in `TRIAGE_CRITERIA`.
- Change the triage inputs or output description in `TurnTriage`.
- Change fallback or guard behavior in `AdaptiveFleetEngine._route`.
- Change how evidence is read in `decision_evidence`.

Adding a route requires updating the `Route` enum, the triage choice type, criteria, execution
dispatch, persisted records, and evaluation labels together.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/engine/signatures.py` | `Route`, `parse_route`, `TRIAGE_ROUTE`, `TRIAGE_CRITERIA`, `TurnTriage` |
| `src/fleet_rlm/engine/programs.py` | `AdaptiveFleetEngine._route` and program dispatch |
| `src/fleet_rlm/dspy_support.py` | `decision_evidence` |
| `src/fleet_rlm/engine/turn.py` | Persists the effective route and trace attributes |
| `src/fleet_rlm/api/events.py` | Streams `triage_decision` to clients |
| `src/fleet_rlm/tui/commands.py` | `/mode` command |
| `tests/engine/test_programs.py` | Routing fallback and context override tests |
| `tests/engine/test_route_vocabulary.py` | Route parsing contract |
| `tests/fixtures/triage_cases.json` | Developer-reviewed routing cases |

## Related

- [Routing and programs](systems--engine--routing-and-programs)
- [Engine](systems--engine)
- [Code-driven reasoning](features--code-driven-reasoning)
- [Skills progressive disclosure](features--skills-progressive-disclosure)
- [Routes and signatures](primitives--routes-and-signatures)
- [SSE streaming](api--sse-streaming)
- [Glossary](overview--glossary)
