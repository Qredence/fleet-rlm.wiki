# Routing and programs

Active contributors: Zachary Bensalem

`AdaptiveFleetEngine` chooses one of three execution programs for a Turn and then runs it. Routing
is optional: strict modes select a program directly, while the default hybrid mode asks a typed
predictor. All three programs share the same signature vocabulary and the same Turn budget and
deadline.

## Purpose

The route vocabulary is deliberately small. `direct` answers without code, `flex` runs one
programmable workflow, and `rlm` runs an iterative investigation. The triage prompt asks for the
least expensive route that can satisfy the request, not the most capable one. Both execution routes
can delegate to child agents; `rlm` does not guarantee delegation and `flex` is not deterministic.

## Route vocabulary

`Route` is a `StrEnum` in `src/fleet_rlm/engine/signatures.py`:

| Value | Program | Code execution | Typical use |
| --- | --- | --- | --- |
| `direct` | `DirectAnswer` via `dspy.ChainOfThought` | None | Greeting, explanation of a familiar concept |
| `flex` | `dspy.Flex` over `FleetTask` | Daytona Python | One bounded computation, table summary, Skill workflow |
| `rlm` | `dspy.RLM` over `FleetTask` | Daytona Python | Multi-part exploration, conflicting evidence, unfamiliar files |

The strings are wire names, trace tag values, persisted `route` values, and evaluation label values.
`parse_route(value)` accepts a decision object or a raw value, reads `.value` when present, strips
the string, and returns `None` for an absent or unknown label. Callers decide the fallback; routing
and scoring both treat an unknown label as absent rather than coercing it.

## Triage

Hybrid mode builds `TurnTriage`, a signature with three inputs:

- `task`
- `workspace_manifest`
- `skills_catalog`

Its output is `route`, a choice type over the three values. `TRIAGE_CRITERIA` supplies the
definitions used to set the predictor's criteria:

| Route | Definition | Examples | Excluded |
| --- | --- | --- | --- |
| `direct` | Self-contained answer needing no execution or workspace inspection | Greeting, explain a familiar concept | Computed results, file analysis, Skills, independent investigation |
| `flex` | Programmable workflow with known inputs and verifiable outputs | Compute a specified digit, summarize an attached table | Open-ended exploration where the next step depends on discoveries |
| `rlm` | Primary RLM for iterative exploration or decomposition | Investigate conflicting evidence, explore unfamiliar files | Not a route that guarantees delegation |

The predictor runs under `dspy.context(lm=route_lm)`. When a TypeSafe Jev model is configured,
`route_lm` is that model and the call costs one shared budget unit in category `routing`. Otherwise
the sub model wrapped in `SandboxLM` performs the call and charges the same category. The trace span
is `typesafe_route_selection`; a generative backend gets an LLM span, a typed backend gets a chain
span so the wrapper is not counted twice.

Routing evidence includes the raw choice, available confidence or probability, backend, and model.
Missing evidence is recorded as unavailable rather than invented. The trace attribute `fleet.routing`
stores the evidence, the effective route, and an `override_reason`, and the manager emits
`triage_decision` with a human-readable summary.

## Hybrid and strict modes

- `hybrid` (default): run triage, then apply policy overrides.
- `rlm`: skip triage; select `Route.RLM` with reason `session_mode`.
- `flex`: skip triage; select `Route.FLEX` with reason `session_mode`.

Strict modes bypass the predictor entirely but still emit `triage_decision`, so clients see the same
event shape. The mode comes from the Session runtime and can be overridden per call through the
`execution_mode` argument to `forward`; `run_turn` passes `runtime.execution_mode`.

Two policy overrides apply after triage:

1. **Unknown or missing label** selects `Route.RLM`.
2. **Dataset context with a direct label** selects `Route.RLM` with reason `selected_context`. A
   dataset requires inspection in Python, so the context-free direct path is not allowed.

Routing exceptions are caught unless the Turn is already over. The engine logs a redacted, bounded
error, selects `Route.RLM` with reason `routing_error`, and continues. The redaction removes the
active API key from the message. Deadline, cancellation, and shared-budget exhaustion are not
routing errors; they propagate and end the Turn.

## The three programs

```mermaid
graph TD
    START[Turn inputs] --> MODE{execution mode}
    MODE -->|rlm| RLM[dspy.RLM over FleetTask]
    MODE -->|flex| FLEX[dspy.Flex over FleetTask]
    MODE -->|hybrid| TRI[TurnTriage]
    TRI -->|direct| DIRECT[DirectAnswer ChainOfThought]
    TRI -->|flex| FLEX
    TRI -->|rlm| RLM
    TRI -->|error or unknown| RLM
    DATASET[Dataset selected] -->|forbids direct| RLM
    DIRECT --> ANSWER[answer + route]
    FLEX --> ANSWER
    RLM --> ANSWER
```

### Direct

`DirectAnswer` is `memory_summary, session_history, task -> answer`. The engine runs it as a
`dspy.ChainOfThought` on the metered root model and returns a prediction with an empty
`learned_skill_note` and `route="direct"`. No sandbox code runs and Skill selection is skipped.

### Flex

`dspy.Flex` is constructed with the `FleetTask` signature, the two delegation tools, and the
sandbox manager's interpreter factory. Flex rewrites module source rather than only instructions;
its initial module wraps an RLM when tools are supplied. Flex receives the selected dataset as
`context.flex_input()`. Execution uses the metered root model with `FleetRLMChatAdapter`.

### RLM

The primary `dspy.RLM` uses `FleetTask`, the same delegation tools and interpreter factory, the
metered sub model for recursive queries, `max_iters=16`, and the manager's shared `max_llm_calls`
limit. It executes under the metered root model and `FleetRLMChatAdapter`. The RLM can call
`spawn_agent` or `spawn_agents` from generated Python; the host bridge runs those tools on the
server. Delegation semantics are on [Delegation](systems--engine--delegation).

Both execution programs return `answer` and `learned_skill_note`; the engine normalizes them into a
prediction carrying the route string. `AdaptiveFleetEngine.forward` then attaches host evidence and
host usage. A candidate cannot supply its own execution receipts.

## FleetTask

`FleetTask` is the shared contract for Flex and RLM. Field names are stable because GEPA tunes the
instructions around them.

| Direction | Field | Meaning |
| --- | --- | --- |
| Input | `workspace_manifest` | Files available in this Session's `/workspace` |
| Input | `skills_catalog` | Stage-1 available Skills catalog |
| Input | `memory_summary` | Bounded learned notes and reviewed memories; shared notes are unverified hints |
| Input | `session_history` | Recent committed Turns from this Session |
| Input | `execution_route` | The triage-selected route: `flex` or `rlm` |
| Input | `task` | User request |
| Input | `context` | Dataset handle or bounded context |
| Output | `answer` | Answer grounded in verified sandbox work |
| Output | `learned_skill_note` | Optional concise reusable observation; empty is valid |

The signature docstring tells the program to prefer `spawn_agents` for independent subtasks, pass
child inputs as `files/...` paths, and submit with keyword arguments. It embeds `STOPPING_RULES`.

## Stopping rules

`STOPPING_RULES` is one string in `src/fleet_rlm/engine/signatures.py`, reused by `FleetTask` and by
the sandbox execution instructions. It asks the model to:

- SUBMIT once the answer and one supporting check agree.
- Reuse computed variables instead of recomputing.
- Run another method only when a check failed, results disagree, or the task asks for verification.
- Copy figures and strings from sandbox output rather than rewriting them.
- Treat a self-consistency check on the same value as sufficient.
- Treat learned notes and memory as unreviewed hints, never a known reference.
- Import dependencies explicitly.
- Plan one target computation and its check per code block.
- Print separate elapsed times when comparing methods.
- Keep the final submission short and not delay it to write a note.

Because the same block reaches sandbox instructions, a change affects both the DSPy prompt and the
runtime guidance.

## Skill preloading after routing

Routing runs first, then `_select_skills` decides whether to preload Skill bodies:

1. Parse `<skill name="...">description</skill>` entries from the catalog, capped at 20.
2. Skip when no Jev model is configured, the route is `direct`, or the catalog is empty.
3. Charge `len(skills)` budget units in category `skill_selection`.
4. Run `SkillRelevance` for each Skill in a batch (`num_threads=min(8, len(skills))`) on the Jev
   model, with decision usage recorded on the `typesafe_skill_selection` span.
5. Select up to 3 Skills marked `relevant`.
6. Read `<skill>/SKILL.md` from the workspace, truncate each body to 20,000 characters, and append
   `<preloaded_skill name="...">` blocks after the catalog.
7. Emit `skill_selection` with selected names and per-Skill decisions.

Selection is optional. An exception returns the catalog unchanged unless the Turn is over.
Unreadable Skill files are skipped. Other Skills remain available through the catalog and the
`list_skills` / `use_skill` helpers, so preloading is an optimization, not the only discovery path.

## Budget and configuration interaction

The shared Turn budget is `max_llm_calls_per_turn` (default 150), covering generation queries,
routing, Skill selection, and child agents. `budget_breakdown` keeps per-category counters. A routing
call consumes one unit; Skill selection consumes one unit per catalog Skill evaluated. Exhaustion is
terminal for the Turn, not a routing failure.

An approved compiled program is reloaded from `CompiledProgramFile` at the start of each Turn. If
the artifact is invalid, the running program is left unchanged rather than replaced with a partial
one. Dataset handles carry a workspace path, size, and digest; the engine stats the remote file and
rejects a Turn whose selected revision changed.

## Entry points for modification

- Change route values, triage text, or the task contract in `src/fleet_rlm/engine/signatures.py`.
- Change selection policy, overrides, budget categories, or program construction in
  `src/fleet_rlm/engine/programs.py`.
- Change Skill preload limits in `programs.py` (`_MAX_SELECTABLE_SKILLS`,
  `_MAX_PRELOADED_SKILLS`, `_MAX_PRELOADED_SKILL_CHARS`).
- Change budget defaults in `src/fleet_rlm/sandbox/manager.py` and expose them through
  `src/fleet_rlm/config.py`.
- Any change to trained fields or instructions requires re-running evaluation and GEPA; see
  [Evaluation](systems--optimization--evaluation-and-metrics).

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/engine/signatures.py` | `Route`, `parse_route`, `TRIAGE_CRITERIA`, `TurnTriage`, `FleetTask`, `DirectAnswer`, `STOPPING_RULES` |
| `src/fleet_rlm/engine/programs.py` | `AdaptiveFleetEngine`, routing, Skill selection, program dispatch |
| `src/fleet_rlm/engine/children.py` | Delegation tools available to Flex and RLM |
| `src/fleet_rlm/sandbox/interpreter.py` | Interpreter factory and SUBMIT grounding |
| `src/fleet_rlm/dspy_support.py` | `FleetRLMChatAdapter`, decision evidence, choice types |
| `src/fleet_rlm/workspace.py` | `WorkspaceDataset` revisions and Flex input |
| `src/fleet_rlm/optimize/artifacts.py` | Compiled program reload and identity |
| `tests/engine/test_programs.py` | Routing fallback, dataset revision, compiled program |
| `tests/engine/test_route_vocabulary.py` | Route parsing |
| `tests/engine/test_signatures.py` | Signature fields |

## Related

- [Engine](systems--engine)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Delegation](systems--engine--delegation)
- [Hybrid routing](features--hybrid-routing)
- [Code-driven reasoning](features--code-driven-reasoning)
- [Routes and signatures](primitives--routes-and-signatures)
- [Skills](systems--skills)
- [Configuration](reference--configuration)
- [Evaluation](systems--optimization--evaluation-and-metrics)
