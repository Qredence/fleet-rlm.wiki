# Glossary

Fleet-RLM uses domain terms for its execution model. The definitions here follow `GLOSSARY.md` in the repository root and the implementation terms found in the code.

## Sessions and workspaces

- **Project.** A collection of Sessions sharing versioned files, approved knowledge, and project policy (`backend/src/fleet_rlm/db/models.py`, `Project`). A Turn reads file versions at its pinned project revision.
- **Session.** A durable, user-owned conversation thread binding history, runs, files, and optional model override (`Session` in `backend/src/fleet_rlm/db/models.py`). The UI calls a Session a *thread*.
- **Workspace.** The isolated file environment belonging to a Session, split into uploaded inputs and generated artifacts.
- **Input file.** A user-uploaded file stored for inspection and analysis without mutation.
- **Artifact.** An output file the agent creates in the workspace during a Turn and surfaces for download.
- **File manifest.** The authoritative inventory of inputs and artifacts with content digests and sizes (`files` table).
- **Sandbox.** An isolated remote Daytona compute environment where agent-authored Python executes.
- **Snapshot.** The pre-built, immutable sandbox image containing pinned Python packages and read-only Skills (`backend/snapshot/Dockerfile`).
- **Deployment settings.** Global runtime defaults and workspace-wide overrides in the `workspace_settings` table, distinct from read-only environment configuration.

## Execution and recursion

- **Turn.** A single user prompt and its streamed assistant response in a Session, guarded by a single-writer lock so only one Turn runs per Session.
- **Run.** One recorded execution node in a Turn's recursive tree: Root Run, Subagent Run, or Sub-LM Query (`runs` table).
- **Root run.** The top-level Run that owns the session lock and commits final history.
- **Subagent run.** A child Run delegated into a fresh execution context and interpreter within the same workspace and depth limit.
- **Sub-LM query.** A direct single-step or batched model call from inside a Run.
- **Execution context.** The ephemeral Python interpreter state created fresh per Run and discarded afterward.
- **Working context.** The inputs and recent observations visible to the RLM when choosing its next action. Older observations can be shortened or dropped while Python variables remain.
- **Verified project file.** A specific file revision whose bytes Fleet checked and staged for the Run.
- **Reasoning trace.** Recorded model calls, action summaries, tool results, and execution events for a Run; can contain truncated observations.
- **Episode history.** Bounded, replayable multi-turn conversation memory on a Session.
- **Call budget.** The shared upper bound on Sub-LM Queries and Subagent Runs across a Root Run tree (`ModelCallBudget` in `backend/src/fleet_rlm/dispatch.py`).
- **Recursion depth.** Nesting level of a Run, zero for the Root Run, capped by `FLEET_RLM_MAX_DEPTH`.

## Skills and memory

- **Skill.** A read-only package of domain instructions (`SKILL.md`) and optional resources loaded per Turn. Bundled copies live in `backend/skills/`; installs live in the `installed_skills` table; project Skills live in `project_skills`.
- **Skill selection.** The per-Turn step scoring eligible Skills with standalone DSPy predictors (`backend/src/fleet_rlm/skills.py`).
- **Pinned skill.** A Skill explicitly requested by the user (leading `@name`, composer pin, or API `pinned_skills`), bypassing automatic selection.
- **Memory.** A concise durable fact or procedure distilled from a completed Turn and retrievable after approval (`memories` table).
- **Memory scope.** Visibility boundary: `session`, `project`, or `global`.
- **Memory consolidation.** The asynchronous post-Turn process that judges whether a Turn produced durable knowledge, distills it, auto-approves high-confidence facts, or queues review.

## Optimization

- **Compiled program.** A versioned, read-only prompt and reasoning state produced offline by optimizing the workspace agent and verified on a holdout split.
- **Calibrated gate.** A versioned threshold configuration for Skill Selection or MemoryGate, tied to a pinned decision-model snapshot.
- **Holdout split.** A disjoint evaluation subset withheld from training to verify generalization before saving.
- **Promotion.** Activation of a qualified candidate (program or gate) as the serving incumbent (`optimization_promotions` table).

## Additional implementation terms

- **Decision model.** A DSPy LM used by standalone gates (Noul, Choice, Score) for Skill selection and memory decisions, configured by `FLEET_DECISION_MODEL`.
- **Workspace adapter.** Fleet's custom DSPy adapter that requests JSON actions on DeepSeek V4.1 Flash and XML elsewhere (`WorkspaceAdapter` in `backend/src/fleet_rlm/rlm.py`).
- **Inline document.** A large chat message body saved to object storage as a workspace file (`files/inline-message-*.txt`).
- **Freshness.** Project file dependency state: `source`, `current`, `stale`, or `unknown`.
- **Activity.** Structured, redacted turn evidence streamed to the browser and readable from a run trace endpoint (`backend/src/fleet_rlm/activity.py`).

## Related pages

- [Architecture](overview--architecture)
- [Persistence](systems--persistence)
- [Agent runtime](systems--agent-runtime)
- [Memory](systems--memory)
