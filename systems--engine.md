# Engine

Active contributors: Zachary Bensalem

The engine subsystem turns one user request into one executed Turn. It owns the route vocabulary,
the DSPy signatures that define model inputs and outputs, the `AdaptiveFleetEngine` program, the
Turn runner that claims and commits work, and the child-agent delegation tools. It does not own
Daytona lifecycle, PostgreSQL statements, or HTTP transport; those live in adjacent subsystems and
are reached through the Session runtime.

## Purpose

The engine has four responsibilities:

1. Decide how a Turn should run: `direct` (a language-model answer), `flex` (a rewritten DSPy
   pipeline with Python execution), or `rlm` (an iterative recursive language model).
2. Define, in one place, every DSPy signature and the shared stopping rules that GEPA tunes.
3. Execute the selected program with the workspace manifest, Skill catalog, memory summary, Session
   history, task, and optional dataset context.
4. Delegate subtasks to child agents and collect their findings and artifacts.

Turn lifecycle, persistence, and event reporting are covered on
[Turn pipeline](systems--engine--turn-pipeline). Route selection and the three programs are covered on
[Routing and programs](systems--engine--routing-and-programs). Child agents are covered on
[Delegation](systems--engine--delegation).

## Directory layout

```text
src/fleet_rlm/engine/
├── __init__.py          package marker
├── signatures.py        Route, parse_route, TRIAGE_CRITERIA, STOPPING_RULES, all signatures
├── programs.py          AdaptiveFleetEngine: triage, direct CoT, Flex, primary RLM, Skill preload
├── children.py          ChildAgents: spawn_agent, spawn_agents, turn_is_over
└── turn.py              run_turn: claim, prepare, run, persist, report
```

The engine imports from `src/fleet_rlm/sandbox/`, `src/fleet_rlm/store/`, `src/fleet_rlm/optimize/`,
`src/fleet_rlm/dspy_support.py`, `src/fleet_rlm/lm_usage.py`, `src/fleet_rlm/observability.py`, and
`src/fleet_rlm/workspace.py`. It is imported by `src/fleet_rlm/session.py`, which builds one engine
per Session runtime.

## Key abstractions

| Abstraction | Code | Role |
| --- | --- | --- |
| `Route` | `src/fleet_rlm/engine/signatures.py` | `StrEnum` with `direct`, `flex`, `rlm`; values are wire, trace, and label names |
| `parse_route` | `src/fleet_rlm/engine/signatures.py` | Accepts a decision object, stored value, trace value, or gold label; returns `None` when unknown |
| `TurnTriage` | `src/fleet_rlm/engine/signatures.py` | Typed predictor over task, workspace manifest, and Skill catalog |
| `TRIAGE_CRITERIA` | `src/fleet_rlm/engine/signatures.py` | Per-route definitions, examples, and exclusions injected into the triage prompt |
| `FleetTask` | `src/fleet_rlm/engine/signatures.py` | Signature shared by Flex and the primary RLM |
| `STOPPING_RULES` | `src/fleet_rlm/engine/signatures.py` | One instruction block used by `FleetTask` and by sandbox execution instructions |
| `DirectAnswer` | `src/fleet_rlm/engine/signatures.py` | `ChainOfThought` signature for the context-free route |
| `SkillRelevance` | `src/fleet_rlm/engine/signatures.py` | Per-Skill typed `relevant` / `not_relevant` decision |
| `AdaptiveFleetEngine` | `src/fleet_rlm/engine/programs.py` | `dspy.Module` holding triage, direct CoT, Flex, RLM, Skill selector, and `ChildAgents` |
| `ChildAgents` | `src/fleet_rlm/engine/children.py` | Host tools `spawn_agent` and `spawn_agents` |
| `run_turn` | `src/fleet_rlm/engine/turn.py` | Worker-thread function that runs one Turn end to end |

## How the pieces relate

```mermaid
graph TD
    RT[session.py SessionRuntime] --> TURN[turn.py run_turn]
    TURN -->|prepare inputs| SK[session.py SkillManager]
    TURN -->|claim and commit| ST[store/db.py]
    TURN -->|forward| ENG[programs.py AdaptiveFleetEngine]
    ENG --> TRI[TurnTriage]
    ENG --> SEL[SkillRelevance selector]
    ENG --> DIR[DirectAnswer ChainOfThought]
    ENG --> FLX[dspy.Flex]
    ENG --> RLM[dspy.RLM]
    FLX --> CH[children.py ChildAgents]
    RLM --> CH
    FLX --> INT[sandbox/interpreter.py]
    RLM --> INT
    CH --> INT
```

`AdaptiveFleetEngine.forward` wraps `_run_turn` with usage callbacks, then replaces any
candidate-supplied execution evidence with host observations and attaches host-owned Turn usage.
Scoring and GEPA read those host values, not the program's own claims. The engine also reloads an
approved compiled program at the start of each Turn and checks dataset revisions before execution.

## Entry points for modification

- **Change routing behavior**: edit `TRIAGE_CRITERIA` and `TurnTriage` in
  `src/fleet_rlm/engine/signatures.py`, then the `_route` method in
  `src/fleet_rlm/engine/programs.py`.
- **Change the task contract**: edit `FleetTask` field names or `STOPPING_RULES` in
  `src/fleet_rlm/engine/signatures.py`. Field names are part of the GEPA-tuned contract; changing
  them invalidates compiled programs and evaluation expectations.
- **Change the Turn lifecycle**: edit `run_turn`, `_prepare_inputs`, or the commit record assembly in
  `src/fleet_rlm/engine/turn.py`.
- **Change delegation**: edit `src/fleet_rlm/engine/children.py` for tool semantics. Sandbox copy,
  promotion, and limits are enforced in `src/fleet_rlm/sandbox/manager.py`.
- **Change input assembly**: the manifest, reviewed memories, shared notes, Skill catalog, and
  Session history are assembled in `_prepare_inputs` in `src/fleet_rlm/engine/turn.py`.
- **Add a route**: `Route` values appear in the triage choice type, the decision summary table, the
  trace attribute `fleet.routing`, persisted Turn records, and evaluation labels. Update all of them
  together; the current vocabulary is fixed by the runtime invariant.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/engine/signatures.py` | Route vocabulary, triage criteria, stopping rules, every signature |
| `src/fleet_rlm/engine/programs.py` | `AdaptiveFleetEngine`, routing, Skill selection, program execution |
| `src/fleet_rlm/engine/children.py` | `spawn_agent`, `spawn_agents`, failure mapping |
| `src/fleet_rlm/engine/turn.py` | `run_turn`, input preparation, Turn commit and report |
| `src/fleet_rlm/session.py` | Session runtime that owns the engine and lease |
| `src/fleet_rlm/sandbox/manager.py` | Sandbox tree, budgets, child copies, artifact promotion |
| `src/fleet_rlm/store/db.py` | Turn claim, commit transaction, history append |
| `src/fleet_rlm/lm_usage.py` | Per-call usage attribution used by engine and evaluation |
| `tests/engine/test_programs.py` | Routing fallback, dataset revision, compiled-program behavior |
| `tests/engine/test_route_vocabulary.py` | Route parsing and vocabulary |
| `tests/engine/test_signatures.py` | Signature field contract |

## Related

- [Turn pipeline](systems--engine--turn-pipeline)
- [Routing and programs](systems--engine--routing-and-programs)
- [Delegation](systems--engine--delegation)
- [Architecture](overview--architecture)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Sandbox](systems--sandbox)
- [Skills](systems--skills)
- [Hybrid routing](features--hybrid-routing)
- [Code-driven reasoning](features--code-driven-reasoning)
- [Child delegation](features--child-delegation)
- [Routes and signatures](primitives--routes-and-signatures)
- [Session and turn](primitives--session-and-turn)
