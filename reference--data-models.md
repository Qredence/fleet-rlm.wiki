# Data models

Fleet-RLM stores durable state in Postgres 18. Definitions live in `backend/src/fleet_rlm/db/models.py`; schema changes are in `backend/alembic/versions/` (revisions `0001`–`0019`). All primary keys use `uuidv7()` except string-keyed tables. Timestamps are `timestamptz` with `now()` defaults. The diagram shows the main relationships.

```mermaid
erDiagram
    projects ||--o{ sessions : "groups"
    projects ||--o{ project_files : "versions"
    projects ||--o{ project_skills : "owns"
    projects ||--o{ memories : "scopes project"
    sessions ||--o{ runs : "executes"
    sessions ||--o{ files : "manifests"
    sessions ||--o{ memories : "origin"
    sessions ||--o{ workspace_object_cleanup : "retires"
    runs ||--o{ runs : "parent of"
    runs ||--o{ files : "origin_run"
    runs ||--o{ memories : "source_run"
    llm_providers ||--o{ optimization_jobs : "decision_provider"
    llm_providers ||--o{ optimization_promotions : "decision_provider"
    optimization_datasets ||--o{ optimization_jobs : "dataset"
    optimization_jobs ||--o{ optimization_promotions : "promotes"
```

## Sessions and runs

**`sessions`** (`Session`) — durable conversation thread.

- `id` UUIDv7 PK; `project_id` FK to `projects` (`ON DELETE RESTRICT`, immutable via trigger from migration 0016); `title`; `daytona_sandbox_id` (unique text); `pending_sandbox_name`; `sandbox_needs_cleanup`; `deleting`; `upload_key`; `upload_started_at` (five-minute upload lease); `history_json` JSONB default `{"messages": []}`; `model_override`; `reasoning_override` JSONB; `created_at`; `updated_at`.
- Upload lease: `upload_is_active` in `backend/src/fleet_rlm/db/models.py` compares `upload_started_at` with a 5-minute window.

**`runs`** (`Run`) — execution nodes in a turn's recursion tree.

- `id`; `session_id` FK cascade; `parent_run_id` self-FK cascade; `root_run_id`; `depth` smallint (check `BETWEEN 0 AND 8`); `kind` in `root|subagent|llm_query`; `prompt`; `answer`; `ui_parts` JSONB replayable message parts; `status` running|completed|failed|cancelled; `error`; timestamps.
- Project fields: `project_revision` (≥0 when set), `project_inputs` JSONB, `project_policy` JSONB; `settings_snapshot` JSONB freezes non-secret overrides at admission.
- Indexes: `uq_runs_one_running_root_per_session` partial unique index on `session_id` where `parent_run_id IS NULL AND status = 'running'`; `idx_runs_root_tree`; `idx_runs_session_roots` root runs newest first; `idx_runs_session_id`; `idx_runs_parent_run_id` partial.

## Files and cleanup

**`files`** (`File`) — session file manifest.

- Unique `(session_id, path)`; `kind` in `input|artifact`; `object_key`; `sha256` (CHAR(64)); `size_bytes`; `origin_run_id` FK to `runs` (`ON DELETE SET NULL`); `created_at`. `File.version` is a derived SHA-256 of `object_key` (opaque version token used by project saves).
- `StagedFile` TypedDict (`path`, `object_key`, `sha256`, `size_bytes`, `kind`) is the staged artifact shape.

**`workspace_object_cleanup`** (`ObjectCleanup`) — uncommitted multipart writes or objects retired by a manifest change. PK `object_key`; `session_id` FK cascade indexed; optional `upload_id`, `run_id`.

## Memories, settings, Skills

**`memories`** (`Memory`) — approved or pending facts and procedures.

- `id`; `session_id` FK cascade; `source_run_id` FK cascade with unique constraint `uq_memories_source_run_id` (one memory per source run); `skill_name`; `procedure_scope` nullable in `session|project|global`; `suggested_scope`; `content`; `approved` default false; `search_tsv` computed `to_tsvector('english', content)` with GIN index; `created_at`.
- Project fields added with project context: `project_id` FK cascade, `origin_session_id`, `origin_run_id` (preserve provenance after thread deletion).

**`workspace_settings`** (`WorkspaceSettings`) — singleton row (`id = 1`, check constraint). `overrides_json` JSONB; `updated_at`. Mutable model and limit overrides only; infrastructure settings stay in environment variables.

**`installed_skills`** (`InstalledSkill`) — installed `SKILL.md` bytes shared across workers. PK `name`; `markdown`; `sha256` (64-hex check); `markdown` length 1–65536 bytes; `created_at`.

## Projects

**`projects`** (`Project`) — shared workspace container. `id`; `name`; `revision` BIGINT ≥0; `created_at`; `archived_at`; `instructions` (≤2048 bytes check); `skill_allowlist` JSONB nullable (null inherits every available Skill, `[]` disables); `default_pins` JSONB default `[]`; `policy_version` ≥0.

**`project_skills`** (`ProjectSkill`) — project-owned Skills. Composite PK `(project_id, name)`; `project_id` FK cascade; `markdown`.

**`project_files`** (`ProjectFile`) — versioned project files. Unique `(project_id, request_id)`; unique `(project_id, revision)`; check `size_bytes >= 0`; check `sha256` 64-hop hex; check state invariants (`committed` requires `revision IS NOT NULL AND revision > 0`; `staging`/`abandoned` require null revision); `id`; `project_id` FK restrict; `path`; `request_id`; `request_digest` CHAR(64); `expected_file_id`; `object_key` unique; `sha256`; `size_bytes`; `source_kind`; `source_session_id`; `source_file_id`; `source_run_id`; `source_version`; `dependency_ids` JSONB nullable; `created_at`; `search_text` (deferred) plus `revision`, `state`, and recovery index `idx_project_recovery` on `retry_at` for non-committed rows.

## Providers and optimization

**`llm_providers`** (`LLMProvider`) — encrypted provider registry. `id`; unique `name` (non-empty check); `dialect` in `openai|openai_compatible|anthropic|gemini|openrouter|xai|groq|deepseek|ollama|vllm|typesafe`; `api_mode` in `auto|chat|responses`; `base_url`; `api_key_ciphertext`; `api_key_hint`; `default_model`; `cached_models_json`; `last_tested_at`; timestamps.

**`optimization_datasets`** (`OptimizationDataset`) — uploaded or bundled datasets. Unique `name`; `target` in `rlm|skills|memory`; `storage_backend` in `neon|daytona_volume`; `storage_volume`; `object_key`; `sha256`; `size_bytes`; `row_count`; `summary_json` JSONB.

**`optimization_jobs`** (`OptimizationJob`) — jobs across targets. `target` in `rlm|skills|memory|procedure_memory|skill_revision`; `status` queued|running|completed|failed|cancelled; `dataset_source` builtin|custom|db; `memory_id` FK cascade; `program_kind`; `stage`; `dataset_name`; `dataset_id`; `decision_provider_id` FK set null; `config_json`; `progress_json`; `report_json`; `log_tail`; `saved`; `baseline_score`/`optimized_score`; split sizes; artifact fields (`artifact_object_key`, `artifact_sha256`, `artifact_size_bytes`); `resolved_decision_model`; MLflow fields; `cancel_requested`; `error`; timestamps/heartbeat.
- Partial unique index `uq_optimization_jobs_one_active_per_target` on `target` where status in queued/running, fencing one active job per target. Additional indexes by created time and target, and decision provider.

**`optimization_promotions`** (`OptimizationPromotion`) — active artifact per target. `target` in `rlm|skills|memory`; `job_id` FK restrict; artifact fields; `resolved_decision_model`; `decision_provider_id` FK set null; `program_kind` (default `rlm`); `active`; `promoted_at`; `rolled_back_at`. Partial unique index `uq_optimization_promotions_one_active_per_target` where `active = true`.

## Repository error types

`backend/src/fleet_rlm/db/models.py` defines domain error classes used by HTTP handlers: `SessionNotFoundError`, `TurnConflictError`, `UploadConflictError`, `InstalledSkillConflictError`, `OptimizationConflictError`, `OptimizationJobBusyError`, `StaleRlmIncumbentError`, `MemoryEvaluationConflictError`.

## Migrations

See [Persistence](systems--persistence) for locking and transaction patterns and [Migration context](background--migration-context) for the migration history. Apply with `uv run --locked --env-file .env alembic upgrade head` in `backend/`.

## Related pages

- [Persistence](systems--persistence)
- [Security](security)
- [Project workspaces](features--project-workspaces)
- [Optimization](systems--optimization)
- [Reference: Configuration](reference--configuration)
