# Glossary

Terms used throughout the Fleet RLM Lite codebase and this wiki. Where a term has a precise
implementation, the defining file is cited.

## Core runtime

**Turn** — One user request executed end to end: claim, prepare, run, persist, report. The unit of
work, budgeting, persistence, and evaluation. Implemented in `src/fleet_rlm/engine/turn.py`.

**Session** — A durable, named conversation and workspace. Holds turn history, files, reviewed
memory, and mode/model selections across restarts. Identified by a URL-safe `session_id`.
See `src/fleet_rlm/session.py`.

**SessionRuntime** — The live server-side object for a Session: a Daytona sandbox manager, the
PostgreSQL harness, the Skill manager, and the DSPy engine. Owned by the registry and guarded by an
advisory lease.

**Namespace** — One Daytona `code_interpreter` context inside a sandbox; a separate worker process
with its own Python state. The root Turn uses one namespace; child agents get their own.

**Turn intent / outcome** — The persisted record written before execution (idempotency key, task
digest) and the durable result committed after. Completed retries replay the recorded outcome.

**Idempotency key** — Client-supplied string that lets a retried request recover the original
outcome instead of rerunning side effects. Reuse with a different task raises
`IdempotencyConflictError`.

## Routes and programs

**Route** — The execution path vocabulary: `direct`, `flex`, `rlm`. Defined as the `Route` StrEnum in
`src/fleet_rlm/engine/signatures.py`. The values are wire, trace, and label names.

**Hybrid triage** — The default `hybrid` mode where `TurnTriage` (a DSPy predictor) chooses the route
per Turn. Routing errors or unknown labels fall back to `rlm`.

**RLM (Recursive Language Model)** — DSPy's iterative loop that generates Python, observes results,
and continues until it submits. Fleet's primary RLM is `dspy.RLM` over the `FleetTask` signature.

**Flex** — DSPy's module-source-rewriting program. Fleet's Flex initially wraps an RLM because tools
are supplied. A GEPA candidate may replace that implementation with different Python control flow.
Flex is not "the deterministic route."

**Direct** — Chain-of-thought answering with no code execution (`DirectAnswer` signature). A selected
dataset prevents this context-free route.

**FleetTask** — The shared DSPy signature for Flex and RLM Turns: inputs are workspace manifest,
skills catalog, memory summary, session history, route, task, and context; outputs are `answer` and
`learned_skill_note`. Defined in `src/fleet_rlm/engine/signatures.py`.

**STOPPING_RULES** — The shared instruction block telling the model when to submit, how to support a
check, and how to write learned notes. One copy lives in `src/fleet_rlm/engine/signatures.py`.

**AdaptiveFleetEngine** — The top-level `dspy.Module` in `src/fleet_rlm/engine/programs.py` that
holds triage, direct, Flex, RLM, and child-agent wiring.

## Execution

**Daytona** — The external sandbox provider that executes generated Python. Fleet pins
`daytona==0.224.0`.

**Sandbox** — One Daytona workspace for a Session (the root), or one per child agent. Root and
children share a Session Volume mounted at distinct subpaths.

**DaytonaSandboxManager** — `src/fleet_rlm/sandbox/manager.py`. Owns sandbox creation, resume,
budgets, child allocation, workspace file transfer, and learned-note writes.

**DaytonaInterpreter** — `src/fleet_rlm/sandbox/interpreter.py`. DSPy's `CodeInterpreter` backed by a
sandbox namespace, including host-tool dispatch and the ungrounded-SUBMIT guard.

**`run_code`** — The single transport call that executes one cell in a namespace, bounded by the
remaining Turn deadline.

**FLEET_RESULT / FLEET_CALL** — Marker lines on sandbox stdout. Results are captured per execution
and returned in one `FLEET_RESULT` line; each host-tool call is one locked `FLEET_CALL` line the host
answers via `fs.upload_file`.

**Ungrounded submit** — A `SUBMIT` whose figures appear as literals in the submitting code but were
never shown by an execution or input. Rejected up to twice per namespace, then accepted and flagged.

**Budget unit** — One metered model invocation counted against `max_llm_calls_per_turn`, including
routing and Skill-selection decisions. Reported as `lm_calls` with a `budget_breakdown`.

## Workspace and data

**Workspace** — The per-Session file tree on the Daytona Volume. Supported areas: `files`,
`artifacts`, `memory`, `skills`, `buffers`, `sessions`.

**WorkspaceDataset** — A content-addressed handle to a large input file. Serializes through DSPy's
`SandboxSerializable` contract; the model receives path, size, digest, and a bounded preview, never
the whole file eagerly. See `src/fleet_rlm/workspace.py`.

**Artifact** — A file under `artifacts/` produced by a Turn, promoted with provenance evidence.
`artifact_changes` compares pre-Turn digests with post-Turn evidence (created/modified/retained/deleted).

**Attachment** — A user-uploaded file placed under `files/` via `POST /sessions/{id}/attach`, limited
by `FLEET_MAX_UPLOAD_BYTES` (25 MB default).

**Learned note** — A short, unreviewed, redacted Markdown summary written per committed Turn to the
shared `/learned` Volume subpath. Later Sessions see recent notes as hints to verify. Notes are not
Skills.

**Memory** — Reviewed, source-backed observations stored in Postgres (`fleet_lite_memories`). Only
`reviewed` memories are included as Turn evidence.

**Replay snapshot** — An immutable capture of a Turn's inputs (conversation, memory, dataset handle,
Skill catalog, config, file bytes up to 8 MB) used as a GEPA example. Captured only when
`record_replay` is set; eligible only after explicit labeling.

## Skills

**Skill** — A validated `SKILL.md` bundle (plus optional scripts/resources) that teaches a workflow.
Bundled Skills ship in `src/fleet_rlm/bundled_skills/`; user Skills live in `.fleet/skills/`.

**Progressive disclosure** — Two-stage Skill exposure: a catalog of names/descriptions in the
prompt, full `SKILL.md` content only on use. An optional TypeSafe Jev selector preloads up to three
relevant skills after routing.

**`.agents/skills/`** — Developer guidance for coding agents. Never synchronized as user Skills.

## Evaluation and optimization

**`fleet_metric`** — The shared metric for GEPA and evaluation in
`src/fleet_rlm/optimize/scorers.py`. Takes five positional arguments and returns
`dspy.Prediction(score, feedback, objective_scores)`.

**Gold label** — Reviewed expectations attached to a trace: `expected_answer`, `expected_values`,
`route`, `critical`, `structured_expectations`. Written by `fleet eval label`.

**GEPA** — DSPy's reflective optimizer (`dspy.GEPA`). Fleet uses it to tune instructions and Flex
source code, not model weights. Run via `fleet optimize`.

**Candidate** — A compiled program plus manifest produced by GEPA. Saved separately from the active
pointer; installation requires explicit approval that rechecks incumbent, configuration, code, and
dependency identities.

**Source group** — The lineage used to split examples into train/dev/holdout. Defaults to the trace's
session ID. Critical source groups are reserved for holdout.

**Critical holdout** — Examples marked `--critical` that must score full quality in every validation
pass. A dataset without critical holdout cases cannot produce an approvable candidate.

**ReAnchor** — A reflection adapter reported as skipped in the current runtime because no compatible
calibration client exists.

## Infrastructure terms

**Store** — `src/fleet_rlm/store/db.py`: every SQL statement Fleet runs plus migration ledger and
Turn commits, over one psycopg pool.

**Migration ledger** — The table that records applied numbered additive migrations; startup applies
pending ones under a transaction lock.

**Advisory lease** — A PostgreSQL session advisory lock giving one worker ownership of a Session
runtime, released on close or database disconnect.

**Jev** — The TypeSafe decision backend (`[decision] model = "jev-1.14.0"`) used for typed routing
and Skill relevance when configured.

**Turn card** — The Textual widget that renders a live Turn in the fullscreen TUI; the non-TTY Rich
fallback renders the same events as plain panels.

## Related

- [Architecture](overview--architecture)
- [Routes and signatures](primitives--routes-and-signatures)
- [Sessions and turns](primitives--session-and-turn)
