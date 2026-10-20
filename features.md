# Features

Active contributors: Zachary Bensalem

This section describes the capabilities a user or developer observes when running Fleet RLM Lite.
Each page covers behavior at the boundary between a subsystem and its caller: what the runtime
does, which evidence it records, and where the supporting implementation lives. Subsystem internals
are documented under [Systems](systems) and the shared vocabulary under
[Primitives](primitives).

## Purpose

The feature pages answer "what does this runtime actually do" without restating subsystem
internals. They are organized around behavior that crosses boundaries:

- Routing decides which execution path a single Turn takes.
- Code-driven reasoning is the loop that generates Python, runs it in Daytona, and iterates.
- Delegation lets a Turn farm out independent subtasks to isolated child sandboxes.
- Workspace files carry user attachments, datasets, and produced artifacts through that loop.
- Skills are surfaced progressively rather than pasted whole into every prompt.
- GEPA changes the program only through an explicit, gated optimization workflow.
- Observability ties a Turn to a trace, usage counters, and bounded evidence.

## Feature pages

| Page | Summary | Main systems |
| --- | --- | --- |
| [Hybrid routing](features--hybrid-routing) | Per-Turn triage selects `direct`, `flex`, or `rlm`, with strict modes and recorded decision evidence | [Engine](systems--engine), [Session and workspace](systems--session-and-workspace) |
| [Code-driven reasoning](features--code-driven-reasoning) | The RLM and Flex loop: generate Python, execute in Daytona, observe, iterate, submit | [Engine](systems--engine), [Sandbox](systems--sandbox) |
| [Child delegation](features--child-delegation) | `spawn_agent` and `spawn_agents` run isolated children with selected inputs and promoted artifacts | [Engine](systems--engine), [Sandbox](systems--sandbox) |
| [Workspace files](features--workspace-file-handling) | Attachments, context datasets, artifacts, digests, and download paths | [Session and workspace](systems--session-and-workspace), [Store](systems--store) |
| [Skill progressive disclosure](features--skills-progressive-disclosure) | A catalog in the prompt, full instructions only on use, with helpers and receipts | [Skills](systems--skills) |
| [GEPA self-improvement](features--gepa-self-improvement) | Curated replays and paired validation gate instruction and Flex-source changes | [Optimization](systems--optimization) |
| [Observability and traces](features--observability-and-traces) | MLflow destinations, trace identity, span taxonomy, usage accounting, redaction | [Engine](systems--engine), [Sandbox](systems--sandbox) |

## How features map to systems

```mermaid
graph TD
    U[User or operator] -->|request| API[api/ HTTP and SSE]
    U -->|slash commands| TUI[tui/ terminal client]
    API --> TURN[engine/turn.py Turn]
    TUI --> API
    TURN --> ROUTE[engine/programs.py routing]
    ROUTE --> DIRECT[direct answer]
    ROUTE --> FLEX[Flex program]
    ROUTE --> RLM[primary RLM]
    FLEX --> SB[sandbox/ Daytona execution]
    RLM --> SB
    RLM --> CH[engine/children.py delegation]
    CH --> SB
    SB --> VOL[Session Volume workspace]
    TURN --> STORE[store/ PostgreSQL state]
    TURN --> TRACE[MLflow traces]
    OPT[optimize/ GEPA] --> TURN
```

The Turn runner is the common path. Routing, reasoning, delegation, workspace I/O, and tracing all
happen inside one Turn. Skills are prepared before the program runs. GEPA sits outside serving and
changes the program only after an operator approval step.

## Boundaries worth knowing

Several properties are easy to misread from the feature names:

- Flex is not a deterministic workflow. It is a module whose Python source GEPA can rewrite.
- RLM does not imply delegation. Both execution routes can delegate, and neither must.
- Artifacts in the Session inventory are not a per-Turn output list. Use `artifact_changes` for
  what a specific Turn created, modified, retained, or deleted.
- Trace capture and the terminal activity stream apply different redaction rules. Neither is a
  complete data-loss-prevention boundary.
- `allowed_tools=[]` disables Fleet tool delegation, not Python or network access in Daytona.

## Key source files

| Path | Feature surface |
| --- | --- |
| `src/fleet_rlm/engine/programs.py` | Routing, program dispatch, Skill preload |
| `src/fleet_rlm/engine/signatures.py` | Route vocabulary, triage criteria, stopping rules |
| `src/fleet_rlm/engine/children.py` | `spawn_agent` and `spawn_agents` |
| `src/fleet_rlm/engine/turn.py` | Turn inputs, trace root, artifact changes, persistence |
| `src/fleet_rlm/sandbox/manager.py` | Sandboxes, budgets, child promotion, workspace I/O |
| `src/fleet_rlm/sandbox/interpreter.py` | Execution loop and submit guard |
| `src/fleet_rlm/workspace.py` | Workspace paths, dataset handle, sandbox helpers |
| `src/fleet_rlm/skills.py` | Skill validation, synchronization, catalog, helpers |
| `src/fleet_rlm/optimize/` | Datasets, metrics, GEPA, candidate approval |
| `src/fleet_rlm/observability.py` | Trace sanitization and MLflow setup |

## Related

- [Systems overview](systems)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Sandbox](systems--sandbox)
- [API](api)
- [Glossary](overview--glossary)
- [Architecture](overview--architecture)
