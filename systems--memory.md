# Memory

Active contributors: Zachary Bensalem

## Purpose

Fleet keeps durable facts and procedures across turns. After a completed root turn, a background consolidation job judges whether the turn is worth saving, picks an action and scope, and distills one grounded sentence. It also stores procedure drafts refined from saved turn telemetry. Approved memories are retrieved before the next turn and supplied to the RLM as `memories`. Standalone DSPy gates decide worth-saving, action, scope, and procedure scope; the host handles persistence, approval, and project isolation.

## Directory layout

- `backend/src/fleet_rlm/memory.py` — DSPy signatures, gates, consolidation, turn refinement, evidence extraction.
- `backend/src/fleet_rlm/db/memories.py` — memory listing, search, procedure recall, save/update.
- `backend/src/fleet_rlm/db/models.py` — `Memory` model and constraints.
- `backend/src/fleet_rlm/http/workspace.py` — `/memories`, `/memories/{id}/evaluate`, `PATCH`/`DELETE`, and turn refine route.
- `backend/src/fleet_rlm/http/memory_evaluations.py` — procedure benchmark jobs and evidence qualification.
- `backend/src/fleet_rlm/http/turn_context.py` — per-turn retrieval, evidence, and consolidation orchestration.
- `backend/skills/workflows/evaluate-memory/` — benchmark workflow (`SKILL.md`, `evaluate.py`, `web-truncation-v1.jsonl`).

## Key abstractions

| Abstraction | Location | Responsibility |
| --- | --- | --- |
| `MemoryGate` | `backend/src/fleet_rlm/memory.py` | Signature producing `worth_saving` (Noul), `action` (Choice insert/update/skip), and `scope` (Choice global/session). |
| `DistillMemory` | `backend/src/fleet_rlm/memory.py` | Signature producing grounded content and optional `supersedes_id`. |
| `MemoryCandidate` | `backend/src/fleet_rlm/memory.py` | Consolidation result: action, scope, worth flag, probability, approval, content, supersedes ID. |
| `ProcedureScopeGate` | `backend/src/fleet_rlm/memory.py` | Signature recommending `session` or `global` recall scope for a procedure. |
| `RefineTurn` | `backend/src/fleet_rlm/memory.py` | Signature drafting a grounded procedure from a saved turn's measured observations. |
| `refinement_evidence` | `backend/src/fleet_rlm/memory.py` | Summarizes saved Activity parts into skill names and counts. |
| `consolidate_memory` | `backend/src/fleet_rlm/memory.py` | Runs the gate and distill predictor and yields a candidate. |
| `save_or_update_memory` | `backend/src/fleet_rlm/db/memories.py` | Inserts or in-place updates a memory with scope and project locks. |
| `search_memories` | `backend/src/fleet_rlm/db/memories.py` | Ranks fact memories by full-text search within allowed scopes. |
| `recall_procedures` | `backend/src/fleet_rlm/db/memories.py` | Returns approved procedures: session, then project, then global. |
| `memory_evaluations` | `backend/src/fleet_rlm/http/memory_evaluations.py` | Prepares, admits, and qualifies procedure benchmark jobs. |

## How it works

```mermaid
sequenceDiagram
    participant U as User turn
    participant TC as turn_context.py
    participant DB as db/memories.py
    participant M as memory.py
    participant BG as Background task

    U->>TC: route skills, retrieve memories
    TC->>DB: search_memories(prompt)
    TC->>DB: recall_procedures(prompt, selected skills)
    DB-->>TC: facts and approved procedures
    TC-->>U: memories supplied to RLM
    U->>TC: turn completes and publishes
    TC->>BG: _consolidate(answer, memories)
    BG->>M: consolidate_memory(gate, distill)
    BG->>DB: save_or_update_memory(candidate)
```

### Retrieval before a turn

`_retrieve_turn_memories` in `backend/src/fleet_rlm/http/turn_context.py` runs after skill routing and before the RLM call. It calls `search_memories(session_id, prompt, include_global=project_id is None, project_id)`, which matches non-procedure memories whose scope is global, the current session, or the current project. Project turns exclude legacy global facts because those were never reviewed for sharing into a project. Search first uses `websearch_to_tsquery` ranking, then a relaxed OR query requiring overlapping lexemes when fewer than the limit match.

`recall_procedures(session_id, query, selected_skill_names, project_id)` returns at most two approved procedures. It strips pinned skill mentions from the query, prefers current-session procedures matching selected skills, then session procedures with no skill, then project procedures for the allowing project, then global procedures matched to the task. Global procedures still point at a live source session. If `skill-creator` is selected, `task_memories` is widened with `list_approved_session_memories` so the agent can review this session's approved facts.

`_record_memory_evidence` records supplied memory IDs, scope, kind, skill, and match counts in Activity while protecting memory text from redaction drift. The turn passes approved procedures as `Approved procedure\n<content>` and factual memories through `memory_fact()` into `agent.WorkspaceInputs.memories`. `memory_fact` also strips legacy status labels from stored text.

### Consolidation after a turn

`TurnExecution` schedules `_consolidate` as a background task only when publication committed and the turn completed. `_consolidate` uses `runtime.memory_semaphore` to bound concurrent consolidation (sized to the worker concurrency) and gives admission one second and execution thirty seconds. It runs under a `fleet.memory.consolidate` trace when tracing is configured.

`_consolidate_memory` resolves effective settings and active promoted artifacts. It uses the promoted memory decision LM if present, otherwise the request's decision LM. It searches up to three related memories, including pending ones, with `include_global=not project`. Project turns only add session-scoped memories to the merged list, so project turns revise facts in that project rather than global ones. Budgeted turns stop before the gate when `memory_gate` is disallowed.

`consolidate_memory` calls `MemoryGate` with a 2000-character task and 4000-character answer preview and up to three existing memories. If `FLEET_MEMORY_GATE_PATH` exists, `gate.load(path)` loads calibrated state. The gate runs as a standalone `dspy.Predict` with `resolve_decision_lm`. A Noul `worth_saving` false value or a `skip` action returns a skip candidate. Otherwise `DistillMemory` runs with the submodel and action/scope inputs. Empty distilled content also becomes a skip.

Auto-approval is based on the gate probability: `approved = probability is not None and probability >= 0.90`. An update is allowed only when `DistillMemory.supersedes_id` names an existing memory in the same scope and either the new candidate is auto-approved or the target is still pending. Only then is `supersedes_id` kept; otherwise the action becomes `insert`. Approved memories are therefore overwritten in place only by high-confidence updates, while pending candidates can be refined in place to avoid duplicate review items. The turn's `on_save` callback calls `store.save_or_update_memory`.

Persistence in `save_or_update_memory` locks the project first for project memories, then locks the session, and inserts or updates a memory only when its scope keys match. Inserted memories default to unapproved unless the candidate is auto-approved. `LookupError` for a project memory update outside the source session is logged and skipped rather than failing the background task.

### Scopes, kinds, and approval

Memories are stored in `memories` (`backend/src/fleet_rlm/db/models.py`). Columns include `session_id`, `project_id`, `source_run_id`, `origin_session_id`, `origin_run_id`, `skill_name`, `procedure_scope`, `suggested_scope`, `content`, `approved`, a generated English `search_tsv`, and `created_at`. Constraints enforce one memory per `source_run_id` and restrict `procedure_scope` to `session`, `project`, or `global`.

A memory is a procedure when `source_run_id` or `origin_run_id` is set; otherwise it is a fact. Fact scope is derived: `session_id` and `project_id` both null means global, `project_id` set means project, otherwise session. Procedures have an explicit `procedure_scope`; a pending procedure stays session-scoped, and a project or global procedure requires `approved = True`. `list_memories` implements these filters, including a kind filter and scope filter (`global` requires an approved global procedure or a sessionless fact, and no project). Deleted sessions are excluded and their rows cascade.

### Turn refinement and procedure benchmarks

`POST /api/sessions/{session_id}/runs/{run_id}/refine` accepts completed root runs and saves one pending procedure per source run (`backend/src/fleet_rlm/http/workspace.py`). `refinement_evidence` reads saved Activity parts (RLM completion counters, selected skills, web-call outcomes, Python errors) and `refine_turn` calls `RefineTurn` with the task, selected skills, and observations. Drafts are grounded: content must be nonempty, `evidence_ref` must name an observation key, and `skill_name` must be a selected skill; failures raise `UngroundedMemoryError`. The endpoint runs `recommend_procedure_scope`, a standalone `dspy.Predict(ProcedureScopeGate)` on the request decision LM with a five-second cap, and stores its recommendation as `suggested_scope`; a failed recommendation defaults to `session`. The saved procedure is pending and the reviewer chooses its scope and approval.

`POST /api/memories/{memory_id}/evaluate` starts an isolated benchmark job through `memory_evaluations.start` (`backend/src/fleet_rlm/http/memory_evaluations.py`). It is available only for pending procedures covered by the benchmark: `source_run_id` set, `skill_name == "web-research"`, and a saved `web_open` `truncated` outcome on the source run. `snapshot` requires a bundled and available web-research skill, captures a fingerprint over the benchmark files, host web tools, skill, agent, skills, interpreter, storage, and memory modules, and records model state for the root and sub models. Jobs use `opt_runner.JobAdmissionError` admission with target `procedure_memory`. Reports qualify only when the report `scope` is `global`, its fingerprint matches the current snapshot, and either the current or proposed version has a `qualified` result. `PATCH` to set `procedure_scope` global requires that qualification when the memory is covered; applying a proposal (`use_proposal_from`) requires a pending memory, matching current content, and a qualifying proposal. A failed lookup rolls back the edit so it stays retryable.

### API surface

`backend/src/fleet_rlm/http/workspace.py` exposes:

- `GET /api/memories` with filters `session_id`, `project_id`, `approved`, `memory_id`, `kind`, `scope`, `q`, `before_id`, and `limit` (capped at 100 for search). Each view includes evaluation availability, the latest evaluation job ID, and the effective project ID.
- `POST /api/memories/{memory_id}/evaluate` returning `{"job_id": ...}`.
- `PATCH /api/memories/{memory_id}` for content, approval, procedure scope, proposal application, and edit through the evaluation gate.
- `DELETE /api/memories/{memory_id}`.
- `POST /api/sessions/{session_id}/runs/{run_id}/refine`.

The [memory feature page](systems--memory) covers the browser flow. The evaluate-memory workflow instructions live in `backend/skills/workflows/evaluate-memory/SKILL.md` and describe the GEPA rewrite prompt used by the benchmark job.

## Integration points

- [Agent runtime](systems--agent-runtime): memories reach the RLM as `memories` inputs.
- [Persistence](systems--persistence): `memories` table, scope constraints, and locking order.
- [Skills](systems--skills): selected skills drive procedure recall and procedure `skill_name`.
- [Optimization](systems--optimization): promotion of calibrated memory gates and benchmark jobs.
- [Memory feature](systems--memory): user-facing review page.
- [Project workspaces](features--project-workspaces): project facts and procedures.
- [Configuration](reference--configuration): `FLEET_MEMORY_GATE_PATH`, `FLEET_DECISION_MODEL`.

## Key source files

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/memory.py` | Gates, consolidation, refinement, evidence extraction, fact cleanup. |
| `backend/src/fleet_rlm/db/memories.py` | Listing, search, procedure recall, save/update. |
| `backend/src/fleet_rlm/db/models.py` | `Memory` model, constraints, indexes. |
| `backend/src/fleet_rlm/http/turn_context.py` | Retrieval, evidence recording, consolidation scheduling. |
| `backend/src/fleet_rlm/http/workspace.py` | Memory routes, edit rules, refinement endpoint. |
| `backend/src/fleet_rlm/http/memory_evaluations.py` | Benchmark snapshot, admission, report qualification. |
| `backend/src/fleet_rlm/http/turn.py` | Schedules consolidation after committed turns. |
| `backend/skills/workflows/evaluate-memory/SKILL.md` | Benchmark rewrite instructions. |
| `backend/skills/workflows/evaluate-memory/evaluate.py` | Benchmark runner. |

## Entry points for modification

- Change gate inputs, approval thresholds, or merge rules in `backend/src/fleet_rlm/memory.py`; keep Noul, Choice, and Score decisions in standalone `dspy.Predict` gates.
- Change search, recall ordering, or locking in `backend/src/fleet_rlm/db/memories.py`.
- Change retrieval or consolidation timing in `backend/src/fleet_rlm/http/turn_context.py` and `backend/src/fleet_rlm/http/turn.py`.
- Change memory review and approval rules in `backend/src/fleet_rlm/http/workspace.py` and `backend/src/fleet_rlm/http/memory_evaluations.py`.
- Change the benchmark task, workflow, or qualification evidence in `backend/skills/workflows/evaluate-memory/` and `backend/src/fleet_rlm/http/memory_evaluations.py`.
