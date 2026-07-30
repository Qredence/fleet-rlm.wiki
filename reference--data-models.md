# Data models

This page lists the durable shapes of the backend: SQLAlchemy ORM rows, the migration baseline, the `CommittedTurn` part taxonomy, the `RuntimeEvent` union, and the result snapshot contract. Sources: `src/fleet_rlm/persistence/models.py`, `src/fleet_rlm/sessions/committed_turn.py`, `src/fleet_rlm/rlm/events.py`, `src/fleet_rlm/result_snapshot.py`, `migrations/versions/`. For engine, repository, and lifecycle behavior see [persistence internals](systems--persistence).

## ORM tables

All tables use UUID primary keys (client-generated `uuid4`), timezone-aware timestamps, and portable SQLAlchemy `JSON` columns. Foreign keys cascade on delete.

| Table | Class | Columns of note | Constraints |
| --- | --- | --- | --- |
| `fleet_users` | `UserRow` | `id`, `external_subject` (unique, nullable), `created_at` | unique `external_subject` |
| `fleet_workspaces` | `WorkspaceRow` | `id`, `name` (default `"default"`), `created_at` | none |
| `fleet_sessions` | `SessionRow` | `user_id` FK, `workspace_id` FK, `status` (default `active`), `title`, `checkpoint_version` | index on `(workspace_id, updated_at)` |
| `fleet_turns` | `TurnRow` | `session_id` FK, `run_id`, `sequence`, `role` (`user`/`assistant`), `user_input_json`, `committed_turn_json` | unique `(session_id, sequence)`; unique `(run_id, role)`; check: user rows carry input only, assistant rows carry committed turn only; index on `(session_id, sequence)` |
| `fleet_runs` | `RunRow` | `session_id` FK, `status`, `idempotency_key`, `input_fingerprint`, `base_checkpoint_version`, `commit_checkpoint_version`, `claim_owner`, `claim_heartbeat_at`, `cancel_requested_at`, `failure_code`, `failure_public_message`, `failure_usage_json`, `terminal_intent`, `recovery_metadata_json`, `finished_at` | status in `running/settling/completed/failed/cancelled/timeout`; fingerprint length 64; terminal shape check per status; partial unique index one live Run per session; partial unique idempotency index on `running/settling/completed`; recovery scan index on `(status, claim_heartbeat_at)` |
| `fleet_sandbox_bindings` | `SandboxBindingRow` | `session_id` FK (unique), `sandbox_id`, `workspace_id`, `volume_id`, `volume_subpath`, `mount_path`, `provider_state`, `last_verified_at` | unique `session_id` |
| `fleet_attachments` | `AttachmentRow` | `workspace_id` FK, `user_id` FK, `filename`, `content_type`, `byte_size`, `checksum_sha256`, `storage_ref` | `byte_size >= 0`; checksum length 64 |
| `fleet_artifacts` | `ArtifactRow` | `workspace_id` FK, `user_id` FK, `session_id` FK, `run_id` FK, `kind` (default `text`), `title`, `media_type`, `byte_size`, `checksum_sha256`, `storage_ref` | `byte_size >= 0`; checksum length 64 |
| `fleet_skills` | `SkillRow` | `workspace_id` FK (nullable), `name`, `version`, `trust`, `visibility`, `metadata_json` | retained row; active bundled catalog is in memory |

## Migration baseline

Alembic owns the live schema; `create_tables` is restricted to explicit SQLite test helpers.

| Revision | File | Change |
| --- | --- | --- |
| `019f5b3c96bd` | `migrations/versions/019f5b3c96bd_canonical_coordinated_turn_baseline.py` | Fresh canonical coordinated-Turn baseline for all tables above |
| `019f7950a1b2` | `migrations/versions/019f7950a1b2_add_turn_settling_recovery.py` | Adds the `settling` status and recovery fields for Turn settlement |
| `019f8c1d2e3f` | `migrations/versions/019f8c1d2e3f_add_run_recovery_scan_index.py` | Adds the `(status, claim_heartbeat_at)` recovery scan index |

## CommittedTurn parts

`CommittedTurn` (`schema_version = 1`) is the sole durable semantic result of a successful Run, stored in `fleet_turns.committed_turn_json` via `CommittedTurnCodec`. Parts must be in canonical band order: execution parts, then artifacts, then usage, then at most one structured result, then exactly one final text part. Optional aggregate field `trace_id`.

| Part | Type tag | Key fields |
| --- | --- | --- |
| `StepPart` | `step` | `state` (`started`/`finished`), `step` >= 1, `duration_ms` |
| `ReasoningPart` | `reasoning` | `text`, optional `step` |
| `CodePart` | `code` | `code`, optional `step` |
| `OutputPart` | `output` | `output`, optional `step` |
| `ToolCallPart` | `tool_call` | `tool_call_id`, `tool_name`, `state` (`completed`/`failed`), `input`, `output`, `error` (failed requires error; completed forbids it) |
| `SkillPart` | `skill` | `skill_id`, `name`, `phase` (`activated`/`loaded`), `version`, `trust` (activated requires it; loaded forbids it), `affordances` |
| `AttachmentPart` | `attachment` | `attachment_id`, `phase` (`selected`/`read`), `filename`, `byte_size` |
| `WarningPart` | `warning` | `message`, optional `code` |
| `ArtifactPart` | `artifact` | `artifact_id`, `kind` (`text`/`markdown`/`json`), `title`, `media_type`, `byte_size`, `checksum_sha256` (64 lowercase hex) |
| `UsagePart` | `usage` | validated `RLMUsage`; exactly one per Turn |
| `StructuredResultPart` | `structured_result` | `schema_id`, `schema_version`, `value`; at most one per Turn |
| `TextPart` | `text` | non-blank final `text`; exactly one, always last |

## RuntimeEvent union

`RuntimeEvent` is an immutable envelope (`schema_version = 1`, `event_id`, `run_id`, `session_id`, `sequence`, `timestamp`) wrapping one of 23 closed detail kinds in `src/fleet_rlm/rlm/events.py`. The `EventRecorder` enforces strictly increasing sequences and exactly one terminal detail.

| Category | Kinds |
| --- | --- |
| Run lifecycle | `run.started`, `run.completed`, `run.failed`, `run.cancelled`, `run.timed_out` (the last four are terminal) |
| Status and steps | `status`, `step.started`, `step.finished` |
| RLM observation | `rlm.reasoning`, `rlm.code`, `rlm.output` |
| Tool activity | `tool.started`, `tool.completed`, `tool.failed` |
| Skills and attachments | `skill.activated`, `skill.loaded`, `attachment.read` |
| Result content | `artifact.created`, `usage`, `structured.result`, `text.delta`, `text.completed` |
| Diagnostic | `warning` |

`RunFailed.code` is one of `preparation_failed`, `execution_failed`, `commit_failed`, `protocol_error`, `unavailable`, with a closed set of public messages.

## Result snapshot schema

`encode_result_snapshot` in `src/fleet_rlm/result_snapshot.py` produces the private commit-gated `result.json` derivative, written only by the Daytona environment through a `ResultSnapshotSink`. Schema version 1 fields: `session_id`, `run_id`, `contract_id`, `contract_version` (from the signature `PredictionResult`), `outputs`, and validated `usage`. Encoding is deterministic UTF-8 JSON (sorted keys, no NaN). It is not an Artifact and not an API resource.

## API DTOs

Request and response DTOs for the HTTP surface live in `src/fleet_rlm/api/schemas.py`; the wire contract is generated into `openapi.yaml` by `make api-sync`. See [REST endpoints](api--rest-endpoints) and [the SSE stream](api--sse-stream).

## Related pages

- [Persistence internals](systems--persistence)
- [Configuration reference](reference--configuration)
- [Glossary](overview--glossary)
