# Data models

Two model families matter: Pydantic schemas at the HTTP boundary and the persisted shapes in
PostgreSQL. Workspace bytes are not here; they live on the Session's Daytona Volume.

Active contributors: Zachary Bensalem

## Request models

All request bodies inherit `_Request`, which forbids unknown fields, so a typo is a 422 instead of a
silently ignored option (`src/fleet_rlm/api/schemas.py`).

| Model | Fields |
| --- | --- |
| `TurnRequest` | `task` (1..MAX_TASK_CHARS), optional `idempotency_key` (max 128), `record_replay` (default false) |
| `ModeRequest` | `mode` in `rlm|flex|hybrid` |
| `WorkspaceWriteRequest` | exactly one of `content` or `content_base64`, bounded |
| `ContextRequest` | `path`, optional `description` |
| `MemoryRequest` | `content`, `kind` in `observation|preference|hypothesis|procedure`, `sources` map, `reviewed` |
| `ModelRequest` | `role` in `root|sub`, `model` matching `openai/<catalog>.<schema>.<service>` |

## Response models

| Model | Purpose |
| --- | --- |
| `Health`, `MlflowHealth`, `MlflowTraceLocation` | Status, version, effective non-secret MLflow destination for reuse checks |
| `SessionSummary`, `Sessions` | Session listing with update time and Turn count |
| `SessionConfig`, `Limits`, `ModelSelection`, `Mode` | Effective mode, models, context, configuration, and limits |
| `History`, `TurnStatus` | Stored Turn records and one Turn's durable status/result |
| `Memories`, `MemorySaved`, `Deleted` | Memory retrieval, save acknowledgement, deletion |
| `Files`, `FileStat`, `FileWritten`, `ContextSelected`, `Attached` | Workspace listing, digests, writes, context selection, uploads |
| `Catalog`, `Exported`, `Pushed`, `Models` | Skill catalog XML, Skill export/push results, discoverable models |
| `Status` | Plain acknowledgement, such as cleared context |

## Persisted tables

All tables keep the `fleet_lite_` prefix (`src/fleet_rlm/store/db.py`).

| Table | Key columns | Holds |
| --- | --- | --- |
| `fleet_lite_sessions` | `session_id` PK, `updated_at`, `memory_summary`, `turns` JSONB | Session row and a JSON Turn list |
| `fleet_lite_vfs_files` | (`session_id`, `rel_path`) PK, `sha256`, `content` BYTEA, `metadata` | Legacy file-content rows; the current runtime keeps workspace bytes on the Volume |
| `fleet_lite_memories` | (`session_id`, `memory_id`) PK, `content`, `kind`, `sources`, `reviewed` | Reviewed, source-backed memories |
| `fleet_lite_turns` | (`session_id`, `turn_id`) PK, `idempotency_key` UNIQUE per session, `task_sha256`, `status`, `result` JSONB | Turn intent and durable outcome |
| `fleet_lite_replay_snapshots` | (`session_id`, `turn_id`) PK, `sha256`, `content` BYTEA | Immutable replay capture |
| `fleet_lite_runtime_settings` | `session_id` PK, `settings` JSONB | Persisted mode/model/context selections |
| `fleet_lite_schema_migrations` | `version` PK, `applied_at` | Migration ledger |
| `fleet_lite_review_labels` | `session_id`, `turn_id`, task/manifest, `review_status`, `source_group`, `expected_answer`, `expected_values`, `route`, `critical`, `reviewer` | Reviewed gold for replay examples |

The `fleet_lite_vfs_files` table is additive legacy compatibility; the active workspace byte store is
the Daytona Volume. Confirm current read/write paths in
[Store](systems--store) before relying on either.

## Turn result shape

`fleet_lite_turns.result` is JSONB and carries the outcome fields the API returns: answer, route,
optional learned note, artifacts, trace ID when tracing is configured, and host-recorded counters
(`lm_calls`, `sandbox_errors`, `submit_rejections`, `budget_breakdown`). Historical rows may lack
counters; missing values remain unknown.

## SSE envelope

Events share a versioned envelope (`version`, `session_id`, `turn_id`, agent/parent/sandbox IDs,
monotonic `seq`, timestamp, `payload`) plus flat payload fields kept for compatibility. See
[SSE streaming](api--sse-streaming) for the event catalog.

## Related

- [Sessions and turns](primitives--session-and-turn)
- [Artifacts and evidence](primitives--artifacts-and-evidence)
- [Schema and migrations](systems--store--schema-and-migrations)
- [Endpoints](api--endpoints)
