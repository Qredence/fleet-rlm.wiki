# Data models

The complete durable schema inventory: SQLAlchemy rows declared in
`src/fleet_rlm/persistence/models.py`, the constraints that make claim and
commit invariants database-enforced, the Alembic revision set under
`migrations/`, and the JSON codecs that serialize semantic payloads. For how
these tables are used (claim seam, recovery, outbox delivery), see
[systems/persistence](systems--persistence).

## Identity and tenancy

| Table | Row | Columns (besides `id` UUID PK, `created_at`) |
|---|---|---|
| `fleet_users` | `UserRow` | `external_subject` (varchar 255, unique, nullable) |
| `fleet_workspaces` | `WorkspaceRow` | `name` (varchar 255, default `"default"`) |

The local BYOK composition uses one deterministic process-local User and
Workspace; both still anchor every foreign key below.

## Sessions and turns

| Table | Row | Key columns | Constraints / indexes |
|---|---|---|---|
| `fleet_sessions` | `SessionRow` | `user_id`, `workspace_id` (FK, cascade), `status` (default `active`), `title`, `checkpoint_version` (int, default 0), `created_at`, `updated_at` | Index on `(workspace_id, updated_at)` |
| `fleet_turns` | `TurnRow` | `session_id` FK, `run_id` UUID, `sequence` int, `role` (`user`/`assistant`), `user_input_json`, `committed_turn_json`, `created_at` | Unique `(session_id, sequence)`; unique `(run_id, role)`; role-shape check: `user` rows carry `user_input_json` XOR `committed_turn_json`, `assistant` rows the inverse; index `(session_id, sequence)` |

`checkpoint_version` on the session increments once per committed Turn and is
replay-compared against Run base/commit values.

## Runs and claim state

| Table | Row | Key columns |
|---|---|---|
| `fleet_runs` | `RunRow` | `session_id` FK; `status` (`running`/`settling`/`completed`/`failed`/`cancelled`/`timeout`); `idempotency_key` (128); `input_fingerprint` (64-char SHA hex); `base_checkpoint_version`; `commit_checkpoint_version`; `claim_owner`, `claim_heartbeat_at`, `cancel_requested_at`; `failure_code`, `failure_public_message`, `failure_usage_json`; `terminal_intent`; `recovery_metadata_json`; `created_at`, `finished_at` |

Database-enforced invariants on `fleet_runs`:

- Status-shape check per phase: `running` needs claim owner + heartbeat and no
  commit checkpoint or failure code; `settling` additionally needs a failure
  code and terminal intent; `completed` needs a commit checkpoint and no claim;
  terminal states need a failure code and no claim.
- Partial unique index `uq_fleet_runs_one_running` on `session_id` where status
  is `running`/`settling`: one live Run per session.
- Partial unique index `uq_fleet_runs_live_idempotency` on
  `(session_id, idempotency_key)` while the Run is live or completed.
- Indexes: `(session_id, created_at)` history scan; `(status,
  claim_heartbeat_at)` recovery scan.

In-memory and SQL stores both travel through
`transition_claim()` using the pure policy in
`src/fleet_rlm/chat/run_claim.py`; see
[primitives/runs-and-claims](primitives--runs-and-claims).

## Bindings and file state

| Table | Row | Key columns | Constraints / indexes |
|---|---|---|---|
| `fleet_sandbox_bindings` | `SandboxBindingRow` | `session_id` (FK, cascade, unique), `sandbox_id`, `volume_id`, `workspace_id`, `volume_subpath`, `mount_path` (default `/home/daytona/fleet`), `provider_state` (default `missing`), `last_verified_at`, `created_at`, `updated_at` | One binding per session |
| `fleet_attachments` | `AttachmentRow` | `workspace_id`, `user_id` FKs; `filename`, `content_type`, `byte_size`, `checksum_sha256` (64 chars), `storage_ref` (private), `created_at` | `byte_size >= 0`; checksum length check |
| `fleet_artifacts` | `ArtifactRow` | `workspace_id`, `user_id`, `session_id`, `run_id` FKs; `kind` (default `text`), `title`, `media_type` (default `text/plain`), `byte_size`, `checksum_sha256`, `storage_ref`, `created_at` | same byte/checksum checks; written only inside the successful Turn commit |
| `fleet_skills` | `SkillRow` | `workspace_id` (nullable FK), `name`, `version`, `trust` (default `system`), `visibility`, `metadata_json`, `created_at` | Retained rows only; the active catalog is in memory |

Blob bodies for Attachments and Artifacts live in the host data root or the
Daytona Volume; `storage_ref` stays server-private. See
[primitives/artifacts-and-attachments](primitives--artifacts-and-attachments).

## Memory promotion outbox

`fleet_memory_promotion_intents` (`MemoryPromotionIntentRow`, P23) is the
crash-recoverable outbox for autonomous Workspace Memory promotion. Rows are
inserted only inside the successful Turn commit transaction and pinned to
canonical v3 record bytes.

Columns: `run_id`, `session_id`, `workspace_id`, `user_id` FKs;
`candidate_ordinal`, `candidate_id` (12 chars), `category`, `learning`,
`byte_size` (0-3904), `supersedes_id` (nullable, 8 chars), `memory_id`
(8 chars), `record_text` (canonical bytes), `source` (only
`agent_candidate`), `status` (`pending`/`completing`/`completed`/`failed`),
`completion_reason`, `promoted_memory_id`, `attempts` (>= 0),
`last_attempt_at`, `next_attempt_at`, `last_error`, `claim_owner`,
`claim_heartbeat_at`, `created_at`, `completed_at`.
Constraints: unique `(run_id, candidate_id)`; index `(status,
next_attempt_at)` for due-claim scans; index on `run_id`.

## Alembic baseline rule

Alembic is the only schema-evolution path; `create_tables` in
`src/fleet_rlm/persistence/database.py` is restricted to explicit SQLite
test/offline helpers. Live startup requires the database at the single head
(`ensure_database_compatible` fails closed otherwise; remediation is
`uv run python scripts/db_init.py`). Run `alembic check` against an upgraded
empty database for drift detection.

`migrations/versions/` currently holds four revisions in order:

1. `019f5b3c96bd` canonical coordinated Turn baseline (all core tables)
2. `019f7950a1b2` add Turn settling recovery
3. `019f8c1d2e3f` add Run recovery-scan index
4. `019fa2e4b7c1` add memory promotion intents (head)

## JSON codecs and durable payloads

`src/fleet_rlm/persistence/repositories/run_codec.py` maps between ORM rows
and pure domain values. Persisted enums (`status`, `failure_code`,
`terminal_intent`) decode through closed literal sets and raise `RunStateError`
on unknown values, so corrupted rows fail loudly instead of degrading silently.

- User rows: `TurnInputCodec` (in `src/fleet_rlm/sessions/models.py`) encodes
  version-2 user input (`text`, `attachment_ids`) bound to the idempotency
  claim.
- Assistant rows: `CommittedTurnCodec` in
  `src/fleet_rlm/sessions/committed_turn.py` encodes the `CommittedTurn`
  aggregate (`schema_version = 1`, ordered `parts`, optional `trace_id`) with
  canonical band-order validation. Payload parts validate against the closed
  Pydantic `AssistantPart` discriminated union in
  `src/fleet_rlm/sessions/assistant_parts.py`: `step`, `reasoning`, `code`,
  `output`, `tool_call`, `skill`, `attachment`, `warning`, `status`,
  `artifact`, `usage`, `structured_result`, and `text` part types. Cancelled
  Runs encode a tombstone via `commit_cancelled_tombstone`.
- Memory v3 records (8-char ids) are the canonical rows of
  `memory/MEMORIES.md`; v1 rows derive an id from canonical text plus
  occurrence, and duplicate ids fail closed. Intent `record_text` pins these
  bytes exactly so outbox replays are idempotent.

Durable vocabulary details live in the primitives pages:
[primitives/sessions-and-turns](primitives--sessions-and-turns) and
[primitives/runtime-events](primitives--runtime-events).
