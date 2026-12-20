# Persistence

Active contributors: Zachary Bensalem

## Purpose

Postgres owns all durable Fleet-RLM state: projects, sessions and turns, file manifests, memories, installed skills, provider records, workspace settings, and optimization data. Private S3-compatible object storage owns the bytes those manifests point at. This page covers the schema, locking and transaction rules, the migration lifecycle, and how the two stores stay in agreement.

See [Architecture](overview--architecture) for the turn path and ownership boundary, [Sandboxes](systems--sandboxes) for workspace staging, and [Project workspaces](features--project-workspaces) for published project files.

## Directory layout

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/db/models.py` | SQLAlchemy models, check constraints, partial unique lock indexes, repository exceptions, `SESSION_WRITE_LOCK` |
| `backend/src/fleet_rlm/db/core.py` | Pooled engine and session factory, Alembic head check, `_lock_session`, `_require_active_root`, conflict translation |
| `backend/src/fleet_rlm/db/sessions.py` | Session creation, root admission, child runs, finalization, stale-run reaping, history and saved results |
| `backend/src/fleet_rlm/db/files.py` | Session file manifest upserts, shadowing rules, inline documents, object cleanup queue |
| `backend/src/fleet_rlm/db/projects.py` | Project catalog, publication receipts, revisions, freshness, cleanup claims, locking order |
| `backend/src/fleet_rlm/db/memories.py` | Fact and procedure memory queries, full-text search, approval and scope saves |
| `backend/src/fleet_rlm/db/providers.py` | Workspace settings singleton and provider records |
| `backend/src/fleet_rlm/db/skills.py` | Shared `installed_skills` writes and reads |
| `backend/src/fleet_rlm/db/optimization.py` | Datasets, job admission and progress, promotions and rollback |
| `backend/src/fleet_rlm/db/__init__.py` | Repository package exports used as `store` across the backend |
| `backend/alembic/versions/` | Nineteen migrations `0001_initial_schema` through `0019_project_context` |
| `backend/alembic/env.py` | Migration runner using the direct URL and `NullPool` |
| `backend/alembic.ini` | Alembic script location (`%(here)s/alembic`) |
| `backend/src/fleet_rlm/storage.py` | boto3 S3 adapter, verified transfers, multipart abort, session prefix deletion |
| `backend/src/fleet_rlm/workspace_files.py` | Sandbox-side staging, reconciliation and artifact scanning; manifests stay in Postgres |
| `backend/src/fleet_rlm/maintenance.py` | Operator tasks: skill import, session-delete resume, project cleanup |

## Key abstractions

| Abstraction | Meaning |
| --- | --- |
| `SessionFactory` | `async_sessionmaker[AsyncSession]`; every repository call opens its own short transaction |
| `Session` | A UI thread: project membership, sandbox binding, upload lease, history JSON, deleting flag |
| `Run` | One execution node; root, `subagent`, and `llm_query` rows share `root_run_id`, depth capped at 8 |
| `File` (table `files`) | Session manifest row: path, object key, SHA-256, size, `input` or `artifact`, origin run |
| `ObjectCleanup` | Durable queue of uncommitted multipart uploads and retired objects, keyed by `object_key` |
| `Project` / `ProjectFile` | Project catalog with a monotonic `revision`, plus save receipts and immutable version rows |
| `Memory` | Approved or pending fact/procedure row with scope, optional project ownership, generated `search_tsv` |
| `WorkspaceSettings` | Singleton row (`id = 1`) holding nonsecret model overrides in `overrides_json` |
| `LLMProvider` | Provider record with dialect and mode checks; API keys stored as Fernet ciphertext |
| `InstalledSkill` | Shared `SKILL.md` keyed by name, bounded to 64 KiB with a SHA-256 pattern check |
| `OptimizationJob` / `OptimizationPromotion` | Durable job state with heartbeats, and the active promotion per target |
| `ObjectStorage` | Host-only S3 wrapper verifying size and digest on upload, copy, and download |
| `check_schema_revision` | Startup guard failing when installed Alembic heads differ from packaged heads |

## How it works

### Schema and ownership

Fourteen tables group into projects, sessions and runs, workspace and knowledge, and optimization. Surrogate keys use Postgres 18 `uuidv7()` server defaults, except `project_files.id`, which the host picks before reserving an object key; `project_skills`, `workspace_object_cleanup`, `workspace_settings`, and `installed_skills` use composite or fixed keys. Runs also reference `root_run_id` and `parent_run_id` within `runs`. The diagram shows main columns and foreign-key actions; full field detail is in [Data models](reference--data-models).

```mermaid
erDiagram
    projects ||--o{ project_skills : "cascade"
    projects ||--o{ project_files : "restrict"
    projects ||--o{ sessions : "restrict"
    projects ||--o{ memories : "cascade"
    sessions ||--o{ runs : "cascade"
    sessions ||--o{ files : "cascade"
    sessions ||--o{ workspace_object_cleanup : "cascade"
    sessions ||--o{ memories : "cascade"
    runs ||--o{ files : "origin_run_id SET NULL"
    runs ||--o{ memories : "source_run_id cascade"
    optimization_datasets ||--o{ optimization_jobs : "dataset_id SET NULL"
    memories ||--o{ optimization_jobs : "memory_id cascade"
    llm_providers ||--o{ optimization_jobs : "decision provider SET NULL"
    llm_providers ||--o{ optimization_promotions : "decision provider SET NULL"
    optimization_jobs ||--o{ optimization_promotions : "restrict"

    projects {
        uuid id PK
        bigint revision
        bigint policy_version
        jsonb skill_allowlist
    }
    project_files {
        uuid id PK
        uuid project_id FK
        text path
        uuid request_id
        text object_key UK
        text state
        bigint revision
    }
    sessions {
        uuid id PK
        uuid project_id FK
        text daytona_sandbox_id
        bool deleting
        jsonb history_json
    }
    runs {
        uuid id PK
        uuid session_id FK
        uuid root_run_id
        smallint depth
        text kind
        text status
        jsonb ui_parts
    }
    files {
        uuid id PK
        text path
        char sha256
        text kind
    }
    workspace_object_cleanup {
        text object_key PK
    }
    memories {
        uuid id PK
        bool approved
    }
    installed_skills {
        text name PK
        char sha256
    }
    workspace_settings {
        smallint id PK
    }
    llm_providers {
        uuid id PK
        text name UK
        text dialect
        text api_key_ciphertext
    }
    optimization_jobs {
        uuid id PK
        text target
        text status
    }
    optimization_promotions {
        uuid id PK
        text target
        bool active
    }
```

Constraints carry behavior the repositories rely on:

- Check constraints bound run depth (`0..8`), kinds, statuses, file kinds, provider dialects and modes, memory scope literals, and project instruction size (`<= 2048` octets). The `project_files` constraint requires a positive revision for committed rows and a null revision for staging and abandoned rows.
- Unique constraints enforce one path per session (`uq_files_session_path`), one receipt per request and one version per project revision, one memory per source run, unique provider and dataset names, and unique project object keys.
- Partial unique indexes fence concurrency: `uq_runs_one_running_root_per_session` on `runs(session_id)` where `parent_run_id IS NULL AND status = 'running'`, `uq_optimization_jobs_one_active_per_target` for queued or running jobs, and `uq_optimization_promotions_one_active_per_target` where `active = true`. Query-only partial indexes cover newest-first project heads (`idx_project_heads`), non-committed recovery rows (`idx_project_recovery`), and session root listings.
- JSONB columns hold `history_json`, `ui_parts`, frozen `settings_snapshot` and `project_policy`, provider model caches, workspace overrides, and optimization config, progress, and reports. `skill_allowlist` uses `none_as_null=True`: `NULL` inherits every available skill, `[]` disables skills.
- Two migration triggers complete the ownership model: `immutable_project` rejects any change to `sessions.project_id`, and `retain_project_memories` detaches project memories (`session_id` and `source_run_id` set to null) before a session delete cascades, keeping shared knowledge with its historical origin IDs.
- Generated columns are persisted: `memories.search_tsv` is `to_tsvector('english', content)` with a GIN index, so search needs no separate maintenance.

### Connection and migration lifecycle

`create_db` builds one pooled async engine per process (`prepare_threshold=None`, pool size `FLEET_DB_POOL_SIZE` default 2, overflow 5, pre-ping, 300-second recycle, `hide_parameters=True`) and an `async_sessionmaker` with `expire_on_commit=False`. Runtime code uses the pooled URL; Alembic runs through `FLEET_DATABASE_DIRECT_URL` with `NullPool` in `backend/alembic/env.py`. Repositories open a session only for their transaction, so connections are released before model calls, object copies, sandbox work, and stream waits.

On startup, `lifespan` in `backend/src/fleet_rlm/api.py` calls `check_schema_revision` first. It loads the packaged Alembic heads, reads current database heads through `MigrationContext`, and raises with remediation text on mismatch. A database behind the wheel is not served; `fleet-rlm migrate` upgrades to `head` through `alembic_config_path`, which checks the packaged wheel layout before `backend/alembic.ini`. Startup then reaps stale runs and optimization jobs and opens clients; shutdown disposes the engine. See [Deployment](deployment) for the migration sequence.

Migration history splits into foundations (`0001`–`0003`), sandbox cutover and workspace recovery (`0004`–`0006`), memories and optimization (`0007`–`0014`), installed skills (`0015`), and projects (`0016`–`0019`). Some steps apply data transforms, such as title backfill in `0010_session_titles` and project-memory backfill in `0019_project_context`. Downgrades exist for most steps but are not a path for saved project data: the runbook directs restarts on compatible builds and keeping tables and bucket.

### Locking and transaction patterns

Every mutation uses a short `db.begin()` block:

- Mutations lock the `Session` before its root `Run`. `SESSION_WRITE_LOCK` (`{"key_share": True}`) lets foreign-key checks by child inserts proceed while blocking conflicting session writes. `_lock_session` selects the session `FOR UPDATE` and rejects missing or `deleting` rows with `SessionNotFoundError`; `_require_active_root` confirms the caller's `run_id` is that session's running root.
- Project operations lock the project before the session. `lock_member` reads the session's project id, takes the project row share lock, locks the session, then rechecks membership. `save_or_update_memory` locks the project before the thread for the same reason. `create_child_run` locks the root run before its parent with read locks, so siblings proceed while finalization or reaping serializes with admission.
- `acquire_root_run` admits a root in one transaction: lock membership, refuse an active upload lease, derive the initial title from the first prompt, freeze project policy and revision, run the optional `admit` callback while the project lock is held, and insert the run with one server-generated UUIDv7 shared by the row and `root_run_id`. Conflicts on the root lock index are translated by `_on_conflict` into `TurnConflictError`.
- `finish_run` locks the session, updates only a still-running row, and returns `False` for a late retry. A failed root sweeps running children in the same update and can store each child's snapshot. The transaction writes `history_json`, the final manifest through `_publish_files`, `project_inputs`, and `sandbox_needs_cleanup` for a retired sandbox. `transcript_value` replaces NUL characters with a visible marker first, because Postgres text and JSONB reject U+0000. Turn finalization holds terminal frames until this commit returns; a rejected commit sends no answer frame.
- `reap_stale_runs` fails expired running runs and the running descendants of expired roots in one transaction, marking their sessions for sandbox cleanup. `reap_stale_optimization_jobs` fails active jobs whose coalesced `heartbeat_at`, `started_at`, and `created_at` fall behind the stale window.
- Provider and object calls never run inside a transaction. Session deletion marks `deleting = true` under the session lock; `release_deleting_session` then removes the sandbox, pending sandbox name, discarded objects, and session prefix outside SQL before deleting the row, so a provider failure leaves the row marked and retryable. Uploads commit an upload lease (`upload_key`, `upload_started_at`, five-minute `_UPLOAD_LEASE`) and reserve sandbox names (`pending_sandbox_name`) before the provider request. Replaying `POST /api/sessions/{id}/files` after a worker crash is refused by the lease rather than overwriting a live upload.
- Optimization admission uses the partial unique indexes plus a transaction-scoped advisory lock for RLM promotion transitions, locks the decision provider, dataset, and pending evaluation memory, and checks incumbent identity. Job progress and outcomes update only while the row is active, returning the cancellation flag or `None` when ownership is lost.

### Bytes, manifests, and cleanup

Postgres never stores file bodies. `backend/src/fleet_rlm/storage.py` writes objects under deterministic prefixes: `sessions/{session_id}/{uuid4hex}`, `projects/{project_id}/objects/{file_id}`, `optimizations/artifacts/{job_id}/{target}.json`, and `optimizations/datasets/{dataset_id}.jsonl`. Each multipart upload hashes the local file first, stores the SHA-256 as object metadata, and verifies readback bytes. Callers with a session or run pass a `register` callback that records the upload ID in `workspace_object_cleanup` before any data is written, so a failed or cancelled write remains recoverable; without a callback, a failed upload is deleted inline. `download` and `copy_verified` re-check length and SHA-256, raising `StorageIntegrityError` on mismatch. `_transfer` shields the blocking SDK call from cancellation, waiting for settlement so callers keep files and leases alive.

A file record and an object differ in lifetime. `upsert_file_record` and `_publish_files` mark replaced or shadowed objects in `workspace_object_cleanup`, delete shadowed manifest rows, upsert incoming rows, and drop cleanup entries whose keys are now referenced. `list_discarded_objects` returns queue rows no manifest references whose upload lease was released or replaced, or whose originating run is no longer running. `_reclaim_discarded_objects` in `backend/src/fleet_rlm/http/dependencies.py` aborts and deletes each one, then removes the queue rows. A session delete removes everything under the session prefix and aborts stray multipart uploads.

Project publication adds a two-transaction receipt protocol in `backend/src/fleet_rlm/db/projects.py`:

```mermaid
stateDiagram-v2
    [*] --> staging: reserve (project FOR UPDATE, head check, retry_at = now + 5 min)
    staging --> committed: publish (project lock, source and head recheck, revision += 1)
    staging --> abandoned: abandon or expired lease on reserve replay
    abandoned --> abandoned: claim_cleanup (delete object outside SQL)
    committed --> [*]
```

`reserve` is idempotent per `request_id`: `request_digest` rejects a reused ID with different contents, and an expired staging receipt becomes abandoned and reports 410. `publish` revalidates source, path head, and lease before assigning the next project revision. `claim_cleanup` claims due tombstones with `FOR UPDATE SKIP LOCKED`, holds a ten-minute `CLEANUP_LEASE` for final deletes, and revisits rows until the one-hour `LATE_COPY_WINDOW` ends. `finish_cleanup` retires succeeded deletes with a sentinel `retry_at`; `retry_cleanup` reschedules failures. `fleet-rlm cleanup-project-files` drives this loop.

Freshness is derived, not stored. `catalog` pins a project revision and returns each path's newest committed version at or below the pin. `freshness` loads dependency rows up to eight hops and returns `source` for a person's upload with no dependencies, `current` when every ancestor is still its path's head at the pin, `stale` when an ancestor path moved, and `unknown` for missing or cyclic lineage. `search_context` is one SQL statement over visible heads, completed sibling exchanges, and approved project memories.

`inline-message-{run_id}.txt` paths hold long prompts saved as workspace inputs; the `INLINE_DOCUMENT_PREFIX` namespace is rejected on upload and cannot be published to a project.

Memories keep scope rules: facts with no source run live in a session, project, or globally; approved procedures keep their source run while carrying `procedure_scope`. `search_memories` and `recall_procedures` filter before ranking, use a GIN index on generated `search_tsv`, and rank approved project procedures above qualified global ones.

## Integration points

- Turn admission and finalization: `backend/src/fleet_rlm/http/chat.py` calls `acquire_root_run` and reaps a stale root before retrying; `backend/src/fleet_rlm/http/turn.py` commits answers, histories, manifests, and child snapshots through `finish_run` before releasing terminal frames or `[DONE]`. See [SSE streaming](api--sse-streaming).
- Workspace files: `backend/src/fleet_rlm/http/workspace.py` uploads through `register_object_write` and `upsert_file_record`; `backend/src/fleet_rlm/http/turn_workspace.py` hydrates from manifests and publishes sandbox artifacts. Staging scripts live in [Sandboxes](systems--sandboxes).
- Projects: `backend/src/fleet_rlm/http/projects.py` calls `reserve`, `publish`, `abandon`, and cleanup helpers, and exposes revision-pinned catalog reads with freshness. See [Project workspaces](features--project-workspaces).
- Providers: `backend/src/fleet_rlm/http/providers.py` encrypts keys with `llm_registry` before writing `LLMProvider.api_key_ciphertext` and relies on `delete_llm_provider` reference checks. See [Security](security).
- Optimization: `backend/src/fleet_rlm/opt_runner/` and `backend/src/fleet_rlm/http/optimizations.py` use the job, promotion, and dataset repositories; file workers receive fixtures without database credentials. See [Optimization](systems--optimization).
- Operations: `backend/src/fleet_rlm/api.py` lifespan, `backend/src/fleet_rlm/maintenance.py` commands, and `backend/src/fleet_rlm/cli.py` (`migrate`, `import-installed-skills`, `resume-session-deletes`, `cleanup-project-files`) call the same repositories. Monitoring signals are collected in [Logging](how-to-monitor--logging).

## Key source files

| File | What it defines |
| --- | --- |
| `backend/src/fleet_rlm/db/models.py` | All tables, constraints, lock partial indexes, exceptions, `SESSION_WRITE_LOCK`, `upload_is_active` |
| `backend/src/fleet_rlm/db/core.py` | `create_db`, `check_schema_revision`, `_lock_session`, `_require_active_root`, `_on_conflict` |
| `backend/src/fleet_rlm/db/sessions.py` | `create_session`, `acquire_root_run`, `create_child_run`, `finish_run`, `reap_stale_runs`, history queries |
| `backend/src/fleet_rlm/db/files.py` | `_publish_files`, `upsert_file_record`, `register_object_write`, `list_discarded_objects`, `replaced_file_paths` |
| `backend/src/fleet_rlm/db/projects.py` | `lock_active_project`, `lock_member`, `reserve`, `publish`, `abandon`, `claim_cleanup`, `catalog`, `freshness`, `search_context` |
| `backend/src/fleet_rlm/db/memories.py` | `list_memories`, `search_memories`, `recall_procedures`, `save_or_update_memory` |
| `backend/src/fleet_rlm/db/providers.py` | Workspace overrides merge, `lock_model_providers`, provider CRUD with reference guards |
| `backend/src/fleet_rlm/db/skills.py` | `install_skill` idempotent write, `list_installed_skills` |
| `backend/src/fleet_rlm/db/optimization.py` | Dataset, job, promotion, rollback repositories and stale reaping |
| `backend/src/fleet_rlm/storage.py` | `ObjectStorage` put/copy/download/reclaim/delete, verified reads, private temp files |
| `backend/alembic/env.py` | Direct-URL migration runner with `NullPool` |
| `backend/alembic/versions/0001_initial_schema.py` | Foundation tables and the root lock partial index |
| `backend/alembic/versions/0017_project_files.py` | Project receipts, head and recovery indexes, run pins, file origins |
| `backend/alembic/versions/0019_project_context.py` | Project memories, retention trigger, `project_skills`, `search_text` |

## Entry points for modification

- **Adding a table or column.** Add the model in `backend/src/fleet_rlm/db/models.py` with explicit constraints and indexes, write the next Alembic migration in `backend/alembic/versions/` with the previous revision as `down_revision`, implement repository functions in the matching `backend/src/fleet_rlm/db/` module, and export them from `backend/src/fleet_rlm/db/__init__.py`. Update `backend/tests/test_projects.py` or `backend/tests/test_phase1_locking.py` for locking behavior, and `backend/tests/test_optimization_db_schema.py` when optimization tables change. Apply the migration before starting the API so `check_schema_revision` passes.
- **Adding locking or a concurrency fence.** Prefer a partial unique index plus `_on_conflict` translation over ad-hoc checks. Follow the existing order (project, then session, then root run) and document any new order in a test that races two transactions.
- **Changing object layout or cleanup.** Update key helpers and verification in `backend/src/fleet_rlm/storage.py`, the cleanup queue logic in `backend/src/fleet_rlm/db/files.py` (session objects) or `backend/src/fleet_rlm/db/projects.py` (project tombstones), and the operator path in `backend/src/fleet_rlm/maintenance.py`. The runbook section for project publication assumes the lease and late-copy windows.
- **Changing migrations or startup.** `backend/alembic/env.py` and `backend/src/fleet_rlm/db/core.py` must resolve the same config path and head set. Update `docs/runbooks/operating-fleet-rlm.md` and [Deployment](deployment) when revision names or ordering change. Field-level detail belongs in [Data models](reference--data-models).
