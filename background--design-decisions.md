# Design decisions

Fleet-RLM's architecture follows from a few constraints: recursive agents need isolated execution, durable history and files, and a single writer per session; model, database, and storage credentials must not enter the sandbox; and offline optimization must be able to evaluate candidates without touching serving state. This page traces the main decisions to the code that enforces them.

## Stateless turn execution with durable state in Postgres

A turn does not live in a long-running worker process that owns conversation state. Instead, `backend/src/fleet_rlm/http/chat.py` admits a root `Run`, `backend/src/fleet_rlm/http/turn.py` prepares everything from persisted state and object storage, and the worker commits the answer, history, and artifact manifest before signaling completion. This lets sessions be resumed on any worker and prevents partial answers from appearing as complete.

**Where enforced:** `backend/src/fleet_rlm/db/sessions.py` (`acquire_root_run`, `finish_run`), the partial unique index `uq_runs_one_running_root_per_session` in `backend/src/fleet_rlm/db/models.py`, stale-run reaping in `backend/src/fleet_rlm/api.py` startup and on conflict, and terminal-frame buffering in `TurnExecution`.

## Postgres owns locks and job admission

The database serializes concurrent actors rather than process-local locks: root turn admission per session, active optimization job per target, active promotion per target, and the project-before-session lock order. Short transactions and separate sessions for concurrent tasks keep contention low. Pooled connections serve runtime traffic, while migrations use the direct Neon endpoint.

**Where enforced:** `backend/src/fleet_rlm/db/core.py`, `backend/src/fleet_rlm/db/projects.py`, `backend/src/fleet_rlm/db/optimization.py`, and migrations `0003_fk_and_query_indexes.py` and later.

## Host-side credentials, sandboxed execution

The Daytona sandbox executes agent-authored Python but never receives database, storage, model, or provider credentials. The host builds providers, hydrates files, scans artifacts, and publishes objects. Provider keys are encrypted in Postgres, the OpenAI ChatGPT plan credentials live in owner-only host files, and secret scrubbing protects logs, traces, and evidence.

**Where enforced:** `backend/src/fleet_rlm/llm_registry.py`, `backend/src/fleet_rlm/chatgpt_plan.py`, `backend/src/fleet_rlm/config.py`, `backend/src/fleet_rlm/interpreter/sandbox.py`, `backend/src/fleet_rlm/storage.py`, `backend/src/fleet_rlm/activity.py`, `backend/src/fleet_rlm/tracing.py`, and `SECURITY.md`.

## Native DSPy RLM with standalone gates

The workspace agent is a native `dspy.RLM` built from `WorkspaceTask` in `backend/src/fleet_rlm/rlm.py`. Skill selection and memory decisions are standalone DSPy `Predict` gates using `Noul`, `Choice`, and `Score`, separate from the RLM program, so they can be calibrated and optimized independently. DSPy-reserved fields (`history`, `repl_entry`, `variables_info`, `iteration`) stay for DSPy itself.

**Where enforced:** `backend/src/fleet_rlm/rlm.py` (`build_program`, `WorkspaceAdapter`), `backend/src/fleet_rlm/skills.py`, `backend/src/fleet_rlm/memory.py`, and the import contracts in `backend/pyproject.toml`. The `WorkspaceAdapter` requests JSON on DeepSeek V4.1 Flash and XML elsewhere, with one corrective XML retry before output streams. DSPy 3.5.0 runs synchronous interpreter calls inside the async loop, so Fleet keeps an interpreter bridge rather than calling `aforward()` directly.

## Artifact publication is verified and bounded

Before a turn completes, the host scans changed workspace files within budget (10,000 entries, 2 GiB, 64 nested directories), checks file count, per-file and total byte limits, downloads and verifies bytes (size + SHA-256), stages them, and commits the manifest with the answer. A failed check rejects the publication instead of storing a partial batch. Object storage keeps inputs and artifacts available across sandbox replacement.

**Where enforced:** `backend/src/fleet_rlm/workspace_files.py`, `backend/src/fleet_rlm/http/turn_workspace.py`, `backend/src/fleet_rlm/storage.py`, and `config.ARTIFACT_LIMITS` in `backend/src/fleet_rlm/config.py`.

## Projects as versioned catalogs with explicit publication

Projects share files across sessions without letting a thread silently mutate another's results. Saves use a `request_id` idempotency key, an `expected_file_id` compare-and-set, a source reference, and a transfer receipt. A second transaction verifies bytes and advances the revision. Project files pin a revision per turn, track dependencies for freshness, and keep history after source sessions are deleted.

**Where enforced:** `backend/src/fleet_rlm/db/projects.py`, `backend/src/fleet_rlm/http/projects.py`, `backend/src/fleet_rlm/http/turn_workspace.py`, migrations `0016`–`0019`, and `docs/architecture.md`.

## Offline optimization isolated from serving

Optimization candidates are evaluated offline with the serving incumbent snapshotted at admission, compared on the same holdout, and promoted only when the incumbent is still current. File workers need no database; historical RLM and procedure memory fixtures require isolated Neon branches. Worker processes hold provider credentials and database URLs in separate private files, and the supervisor passes only the job file path. Promotion pins the calibrated decision model snapshot.

**Where enforced:** `backend/src/fleet_rlm/opt_spec.py`, `backend/src/fleet_rlm/opt_runner/`, `backend/src/fleet_rlm/optimize/`, `eval_qualification.py`, `backend/src/fleet_rlm/llm_registry.py`.

## Optional, asynchronous tracing

MLflow capture cannot block or fail a turn. When MLflow is unavailable or slow, turns run with `without_tracing()`; trace links resolve only after async delivery is verified; and external SDK spans are suppressed in interactive mode in favor of Fleet's sanitized spans.

**Where enforced:** `backend/src/fleet_rlm/tracing.py`, `backend/src/fleet_rlm/api.py` (`tracking_client`), `backend/src/fleet_rlm/http/chat.py` (`_run_turn`).

## Related pages

- [Migration context](background--migration-context)
- [Architecture](overview--architecture)
- [Persistence](systems--persistence)
- [Optimization](systems--optimization)
- [Security](security)
