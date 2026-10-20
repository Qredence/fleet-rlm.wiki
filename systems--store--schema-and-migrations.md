# Schema and migrations

Active contributors: Zachary Bensalem

Fleet keeps its schema under the `fleet_lite_` prefix and evolves it with numbered, additive
migrations recorded in a ledger. Startup applies pending migrations once, under a transaction-scoped
advisory lock, before the API serves traffic. This page describes the current schema, the migration
mechanism, and the operational details that follow from it.

## Purpose

Additive numbered migrations let an existing database upgrade in place without a separate migration
tool. The ledger makes both upgrades and retries explicit: a version is either recorded or it is not,
and a partially applied migration cannot be silently skipped because each migration runs with its
ledger insert in one transaction.

## Directory layout

All of this lives in one file, `src/fleet_rlm/store/db.py`:

| Name | Role |
| --- | --- |
| `SCHEMA_STATEMENTS` | Migration 1: table creation |
| `_REVIEW_LABELS_TABLE` | Migration 2 table |
| `_SCHEMA_MIGRATIONS` | Ordered tuple of `(version, statements)` |
| `SCHEMA_VERSION` | Highest shipped version, derived from the tuple |
| `_SCHEMA_VERSION_TABLE` | Ledger DDL |
| `Store.initialize` | Locked application of pending migrations |
| `Store.open` | Migration pool construction from the migration DSN |
| `src/fleet_rlm/config.py` | `fleet_database_schema` and `fleet_database_migration_url` settings |
| `docs/reference/database.md` | Operator guidance |

## Tables

The current version is 4. Exact definitions follow.

### `fleet_lite_sessions`

| Column | Type | Notes |
| --- | --- | --- |
| `session_id` | `TEXT PRIMARY KEY` | Validated Session key |
| `updated_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | Latest Turn or summary change |
| `memory_summary` | `TEXT NOT NULL DEFAULT ''` | Rolling summary of committed learned notes |
| `turns` | `JSONB NOT NULL DEFAULT '[]'` | Bounded array of Turn records, newest appended |

The Turn array is bounded by `_MAX_STORED_TURNS`, currently 200.

### `fleet_lite_vfs_files` (retired)

Migration 1 created a file-content table with `session_id`, `rel_path`, `sha256`, `content BYTEA`,
`metadata JSONB`, and `updated_at`, keyed by `(session_id, rel_path)`. Migration 4 renames it to
`fleet_lite_vfs_files_retired`. Fleet no longer reads or writes it. Rows are left for manual
recovery, and an operator can drop the table. This is the one place where the schema is not purely
additive; the rename preserves the data rather than deleting it.

### `fleet_lite_memories`

| Column | Type | Notes |
| --- | --- | --- |
| `session_id` | `TEXT` | Foreign key to sessions, cascade delete |
| `memory_id` | `TEXT` | Part of the primary key |
| `content` | `TEXT` | Up to 10,000 characters, enforced by the harness |
| `kind` | `TEXT DEFAULT 'observation'` | One of observation, preference, hypothesis, procedure |
| `sources` | `JSONB DEFAULT '{}'` | Workspace-relative source paths |
| `reviewed` | `BOOLEAN DEFAULT FALSE` | Whether a human approved it |
| `updated_at` | `TIMESTAMPTZ` | Used as a recency tie-breaker |

Primary key is `(session_id, memory_id)`. Retrieval uses `to_tsvector('english', content)` against
`websearch_to_tsquery`, ranked by `ts_rank_cd` then recency, limited to 20 rows.

### `fleet_lite_turns`

| Column | Type | Notes |
| --- | --- | --- |
| `session_id` | `TEXT` | Foreign key to sessions, cascade delete |
| `turn_id` | `TEXT` | Part of the primary key |
| `idempotency_key` | `TEXT` | Caller-supplied key |
| `task_sha256` | `TEXT` | Digest of the task text at claim time |
| `status` | `TEXT DEFAULT 'running'` | `running`, `completed`, or a failure status |
| `result` | `JSONB DEFAULT '{}'` | Terminal result, including the completion event |
| `updated_at` | `TIMESTAMPTZ` | Last status change |

Primary key is `(session_id, turn_id)`, with `UNIQUE(session_id, idempotency_key)`. The unique
constraint is what makes `claim_turn` idempotent: a second insert with the same key does nothing and
the method returns the prior attempt instead.

### `fleet_lite_replay_snapshots`

| Column | Type | Notes |
| --- | --- | --- |
| `session_id` | `TEXT` | Part of the composite key |
| `turn_id` | `TEXT` | Part of the composite key |
| `sha256` | `TEXT` | Digest of the stored bytes |
| `content` | `BYTEA` | Bounded replay payload, at most 16,000,000 bytes |
| `created_at` | `TIMESTAMPTZ` | Used for retention |

Primary key is `(session_id, turn_id)`, with a composite foreign key to `fleet_lite_turns` that
cascades on delete. Initialization deletes snapshots older than 30 days; review labels cascade with
them.

### `fleet_lite_runtime_settings`

| Column | Type | Notes |
| --- | --- | --- |
| `session_id` | `TEXT PRIMARY KEY` | Foreign key to sessions, cascade delete |
| `settings` | `JSONB DEFAULT '{}'` | Mode, models, and context descriptor |

Writes merge with `settings = existing || excluded`, so a mode update does not erase models and a
model update does not erase context. However, the routes deliberately write `mode` and `context`
together on context and mode changes, and `mode` plus `context` on mode changes, because they treat
the pair as one unit.

### `fleet_lite_review_labels`

| Column | Type | Notes |
| --- | --- | --- |
| `session_id`, `turn_id` | `TEXT` | Composite primary key and foreign key to replay snapshots |
| `task` | `TEXT` | Copied from the replay snapshot |
| `workspace_manifest` | `TEXT` | Copied from the snapshot |
| `context_files` | `JSONB` | Pre-execution path digests |
| `review_status` | `TEXT` | `approved` is the value evaluation reads |
| `source_group` | `TEXT` | Grouping key for train/dev splits |
| `expected_answer` | `TEXT NULL` | Gold answer |
| `expected_values` | `JSONB DEFAULT '[]'` | Gold values for list-shaped tasks |
| `route` | `TEXT NULL` | Optional expected route label |
| `critical` | `BOOLEAN DEFAULT FALSE` | Marks critical holdout material |
| `reviewer` | `TEXT` | Required non-empty reviewer name |
| `structured_expectations` | `JSONB DEFAULT '{}'` | Added by migration 3 |
| `updated_at` | `TIMESTAMPTZ` | Last edit |

The foreign key targets `fleet_lite_replay_snapshots`, so a label cannot exist without the immutable
replay it describes. `save_review_labels` also writes with an `EXISTS` guard on the snapshot digest,
so a changed snapshot cannot be silently relabelled.

### `fleet_lite_schema_migrations`

| Column | Type | Notes |
| --- | --- | --- |
| `version` | `INTEGER PRIMARY KEY` | Applied migration number |
| `applied_at` | `TIMESTAMPTZ DEFAULT NOW()` | Audit value |

This is the ledger. It is created by `initialize` before the version read.

## Migration list

| Version | Change |
| --- | --- |
| 1 | Create sessions, vfs_files, memories, turns, replay_snapshots, runtime_settings |
| 2 | Add `fleet_lite_review_labels` |
| 3 | Add `fleet_lite_review_labels.structured_expectations` |
| 4 | Rename `fleet_lite_vfs_files` to `fleet_lite_vfs_files_retired` |

Each entry in `_SCHEMA_MIGRATIONS` is a `(version, statements)` pair. `SCHEMA_VERSION` is computed
from the last entry, so adding an entry automatically raises the target version.

## How startup application works

`Store.initialize` is decorated with `_retry_once` and runs this sequence inside one transaction on
the migration pool:

```mermaid
sequenceDiagram
    participant App as api/app.py lifespan
    participant Store as Store.initialize
    participant DB as PostgreSQL

    App->>Store: to_thread(initialize)
    Store->>DB: BEGIN
    Store->>DB: CREATE SCHEMA IF NOT EXISTS (when non-public)
    Store->>DB: SET LOCAL search_path
    Store->>DB: pg_advisory_xact_lock(hashtextextended('fleet_lite_schema_migrations', 17))
    Store->>DB: CREATE TABLE IF NOT EXISTS fleet_lite_schema_migrations
    Store->>DB: SELECT MAX(version)
    alt database version newer than code
        Store-->>App: RuntimeError
    else pending migrations
        loop each pending version
            Store->>DB: migration statements
            Store->>DB: INSERT INTO fleet_lite_schema_migrations
        end
        Store->>DB: delete replay snapshots older than 30 days
        Store->>DB: COMMIT
    end
    App->>Store: close_migration_pool()
```

Specific behaviors:

- The advisory lock is transaction-scoped and keyed by the constant string
  `fleet_lite_schema_migrations`, so two processes starting at once serialize instead of racing.
- If the stored maximum version is greater than `SCHEMA_VERSION`, initialization raises
  `RuntimeError` with both versions. An older binary refuses to run against a newer database rather
  than guessing at an unknown schema.
- If a pending version is not exactly `current_version + 1`, initialization raises
  `RuntimeError` naming the missing migration. Gaps are a deployment error.
- The ledger insert uses `ON CONFLICT DO NOTHING`, so a retried transaction that already recorded a
  version remains consistent.
- Replay retention runs in the same transaction as the final migration. It therefore happens once per
  startup, not on a timer. A snapshot can outlive its nominal 30-day expiry while the service is
  stopped.

## Migration DSN and schema selection

`FLEET_DATABASE_MIGRATION_URL` is optional. When unset, `Store.open` uses the runtime DSN and the
runtime pool for DDL. When set and different from the runtime DSN, `Store.open` creates a second pool
of size 1 with the same connection options and uses it for `initialize`. `close_migration_pool` closes
that pool and points `self.migration_pool` back at the runtime pool.

`src/fleet_rlm/api/app.py` calls `store.initialize()` and then, in a `finally`, calls
`store.close_migration_pool()` before the lifespan yields. The DDL pool is gone before the API starts
serving. The runtime pool remains for queries and Session leases, and it gets `search_path` set to the
selected schema through connection `options`.

`FLEET_DATABASE_SCHEMA` maps to `fleet_database_schema`. The code default is `public`. The checked-in
`config/fleet.toml` selects `fleet_rlm_lite` for the fresh application database. `config.py` validates
the name as a safe lowercase identifier and also checks that a separate migration DSN targets the same
database as the runtime DSN.

The database itself must already exist with appropriate permissions. Fleet creates the schema when the
role is allowed to, but it does not create the database.

## Durable reads without a lease

History and Turn status are read from the shared pool, not from the Session's dedicated lease
connection. This is deliberate: the API can report history or the status of a Turn for a Session whose
runtime this process does not own, and a read must not wait for or imply ownership.

```mermaid
graph TD
    H[GET /sessions/{id}/history] --> Pool[Store.history]
    T[GET /sessions/{id}/turns/{turn_id}] --> Pool2[Store.turn_status]
    Pool --> DB[(shared pool)]
    Pool2 --> DB
    Lease[Session lease connection] -.->|not used for these reads| DB
```

`Store.history` returns the stored `turns` array or an empty list. `Store.turn_status` returns
`turn_id`, `status`, `result`, and an ISO-formatted `updated_at`, or `None`. The route turns `None`
into a 404. Neither method takes the Session advisory lock or the in-process `turn_lock`.

## Operational notes

- Tables use the Lite prefix so they do not collide with legacy Fleet tables in a shared database.
- Default table privileges granted to the runtime role also apply to tables created by future
  migrations, which keeps additive changes working without a grant step.
- The default DSN contains development credentials; replace it for shared or production use and never
  commit it.
- Live database behavior is not covered by `make check`. Migration behavior against a real Postgres is
  exercised only by tests and authorized environment runs.
- The 30-day retention applies to replay payloads, not MLflow traces. An expired replay cannot become
  eligible for GEPA even if its MLflow trace and assessments remain.

## Entry points for modification

- Add a migration: append `(5, (...))` or similar to `_SCHEMA_MIGRATIONS` in
  `src/fleet_rlm/store/db.py`. Do not edit migrations 1 through 4.
- Change retention: `_REPLAY_RETENTION_DAYS` in `src/fleet_rlm/store/db.py`.
- Change the schema default: `fleet_database_schema` in `src/fleet_rlm/config.py` and
  `config/fleet.toml`.
- Change startup order: the lifespan in `src/fleet_rlm/api/app.py`.

## Key source files

| Path | Contents |
| --- | --- |
| `src/fleet_rlm/store/db.py` | Schema statements, migration tuple, `initialize`, DSN handling |
| `src/fleet_rlm/config.py` | Database URL, migration URL, and schema settings and validation |
| `src/fleet_rlm/api/app.py` | Startup and shutdown order for migrations and pools |
| `config/fleet.toml` | Checked-in schema selection |
| `docs/reference/database.md` | Role grants, Lakebase constraints, operational guidance |
| `tests/store/test_store.py` | Migration and Store tests |

## Related

- [Store](systems--store)
- [Session and workspace](systems--session-and-workspace)
- [Data models](reference--data-models)
- [Configuration](reference--configuration)
- [Architecture](overview--architecture)
