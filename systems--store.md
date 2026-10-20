# Store

Active contributors: Zachary Bensalem

The Store is Fleet's only PostgreSQL access layer. It owns one psycopg connection pool, every SQL
statement the application runs, the numbered schema migrations, and the Turn commit transaction. The
module docstring states the split plainly: Postgres holds Sessions, Turns, memories, runtime settings,
review labels, and selected replay snapshots; workspace files live only on the Session's Daytona
Volume. That boundary matters when reasoning about restart behavior. A restart recovers history from
Postgres and files from the Volume, but not Python process memory.

`src/fleet_rlm/store/__init__.py` re-exports three names: `Store`, `IdempotencyConflictError`, and
`VolumePostgresHarness`. Nothing else in the package is meant to be imported by callers.

## Purpose

The Store exists so that no route, engine module, or sandbox module constructs SQL. Routes receive a
`Store` dependency, the Session harness wraps it, and evaluation code opens its own `Store`. Having one
file for statements makes the transaction boundaries visible: pooled reads and single-row writes are
autocommit, while schema bootstrap and `commit_turn` open an explicit `connection.transaction()`.

## Directory layout

| Path | Role |
| --- | --- |
| `src/fleet_rlm/store/__init__.py` | Public re-exports |
| `src/fleet_rlm/store/db.py` | Schema statements, migrations, `Store`, `VolumePostgresHarness`, Lakebase connection class |
| `src/fleet_rlm/workspace.py` | Session ID and workspace path validation used by the harness |
| `src/fleet_rlm/session.py` | Creates the `Store`, harness, and advisory-lock lease per Session |
| `tests/store/test_store.py` | Store behavior against a test database |
| `tests/store/test_history.py` | Stored history rendering |

There is no repository or model layer beyond these modules. `db.py` is the single place to change
persistence behavior.

## Key abstractions

### `Store`

`Store` wraps a runtime `psycopg_pool.ConnectionPool` and an optional migration pool. Its constructor
takes the pool, DSN, connection class, migration pool, schema name, and connection kwargs. The schema
must match `[a-z_][a-z0-9_]{0,62}` or construction raises `ValueError`; this is a guard against SQL
identifier injection because the schema name is interpolated with `psycopg.sql.Identifier`.

`Store.open()` builds the pools:

- Runtime pool: minimum 1, maximum 10 by default, named `fleet`.
- Migration pool: only when `migration_dsn` is set and differs from the runtime DSN; named
  `fleet-migrations`, always size 1.
- Connections are autocommit with `connect_timeout=30`.
- When the schema is not `public`, connections set `options=-c search_path=<schema>`.
- `max_lifetime` is 50 minutes and `max_idle` is 10 minutes, chosen below Lakebase's one-hour
  credential lifetime.
- `check=psycopg_pool.ConnectionPool.check_connection` discards a connection the server closed while
  idle instead of handing it to a caller.
- With `wait=False`, the first cold connect happens in the background so API startup is not blocked.

Pooled connections are autocommit. `initialize()` and `commit_turn()` use explicit transactions
because they must apply several statements atomically.

### `_retry_once`

Most public methods are wrapped with `_retry_once`, which catches `psycopg.OperationalError`, sleeps
0.5 seconds, and calls the method exactly once more. This is safe because each wrapped write is an
upsert, a conditional update, or a delete. `commit_turn` is conditional on the record's `turn_id`, so
a retry cannot append the same Turn twice. Methods that are not safely idempotent, notably
`commit_turn`, are not decorated.

### `IdempotencyConflictError`

A `ValueError` subclass raised by the harness when an idempotency key is reused for a different task.
The message is intended to be shown to the caller, and the API translates it to a client error rather
than a server fault.

### `VolumePostgresHarness`

A frozen-slots dataclass holding a `Store` and a `DaytonaSandboxManager`. It is the object the engine
and API routes use for Session state, and it fills in the Session ID from the sandbox manager so
callers do not pass one on every memory call. It adds validation and bounds that do not belong in raw
SQL:

- `ensure_session` and `turn_status` validate the Session or Turn ID first.
- `save_memory` limits content to 10,000 characters, restricts `kind` to `observation`, `preference`,
  `hypothesis`, or `procedure`, limits sources to 100 entries, and validates each source path.
- `memories` converts a free query into an OR-of-words search, truncated to 2,000 characters and 32
  terms.
- `load_context` renders at most 8 recent Turns into at most 16,000 characters.
- `commit_turn` enforces a 1,000,000-byte Turn record limit, checks that replay selection metadata
  matches the supplied snapshot and digest, validates every workspace path in the sandbox listing, and
  derives the `artifacts/` list from that listing rather than from model claims.
- `_valid_vfs_path` delegates to `_workspace_relative_path`.

### Schema statements and migrations

`SCHEMA_STATEMENTS` holds the first migration's `CREATE TABLE IF NOT EXISTS` statements.
`_SCHEMA_MIGRATIONS` is an ordered tuple of `(version, statements)`, and `SCHEMA_VERSION` is the last
entry's number. Details are on [Schema and migrations](systems--store--schema-and-migrations).

### Lakebase OAuth connection

`lakebase_connection_class(client, endpoint)` returns a `psycopg.Connection` subclass whose `connect`
mints a fresh Databricks database credential and passes it as the password. `Store.open` uses it when
`lakebase_endpoint` is set. Because credentials live at most an hour, both the pool lifetime and the
renewal path are deliberately shorter than that. This path requires importing `databricks.sdk` lazily,
so the dependency is only touched when configured.

## How it works

A representative read takes a pooled autocommit connection, executes one statement, and returns rows
as dictionaries through `dict_row` where shape matters. Timestamps are converted to ISO strings at
the Store boundary for turn status and memory rows so route schemas can serialize them directly.

A representative write is an `INSERT ... ON CONFLICT ... DO UPDATE`, which makes retry safe.

`commit_turn` is the one multi-statement unit. It runs in one transaction:

1. Ensure the Session row exists.
2. `SELECT ... FOR UPDATE` the Session row to serialize concurrent commits.
3. Append the Turn record to the bounded JSONB history with `_APPEND_TURN`, and optionally append a
   memory note capped at 10,000 characters and trimmed to the last 20,000 summary characters.
4. Validate and insert an optional immutable replay snapshot, then re-read its digest to detect a
   different snapshot already stored for that Turn.
5. Mark the Turn `completed` with the caller's result.

`_APPEND_TURN` appends the new JSONB array, then keeps the newest `max_turns` entries by ordinal. It
also refuses to append if a Turn with the same `turn_id` already exists. That guard is why
`commit_turn` rejects a record without a `turn_id`: without it, a connection retry could store the
Turn twice.

The API's request path through the Store is:

```mermaid
graph LR
    R[api/routes/*.py] --> D[deps.py StoreDep]
    D --> S[Store]
    S --> P[(PostgreSQL pool)]
    H[VolumePostgresHarness] --> S
    T[engine/turn.py] --> H
    T --> M[DaytonaSandboxManager]
    M --> V[(Daytona Volume)]
```

The harness is constructed inside `SessionRuntimeRegistry._build` at
`src/fleet_rlm/session.py`, so one harness exists per live Session runtime.

## Tables

All tables use the `fleet_lite_` prefix to coexist with legacy Fleet tables in the same database.

| Table | Purpose |
| --- | --- |
| `fleet_lite_sessions` | Session row: `session_id`, `updated_at`, `memory_summary`, bounded `turns` JSONB |
| `fleet_lite_vfs_files` | Original file-content table; renamed to `fleet_lite_vfs_files_retired` by migration 4 and no longer read or written |
| `fleet_lite_memories` | Reviewed or unreviewed memories with kind, sources, and update time |
| `fleet_lite_turns` | Turn intent and outcome keyed by `(session_id, turn_id)`, with a unique `(session_id, idempotency_key)` |
| `fleet_lite_replay_snapshots` | Selected immutable replay bytes and digest, keyed by `(session_id, turn_id)` |
| `fleet_lite_runtime_settings` | Per-Session JSONB settings for mode, models, and context |
| `fleet_lite_review_labels` | Human curation metadata joined to a replay snapshot |
| `fleet_lite_schema_migrations` | Migration ledger, one row per applied version |

## Integration points

- `src/fleet_rlm/api/app.py` opens the Store during lifespan, applies migrations in a worker thread,
  closes the migration pool before serving, and closes the Store after the Session registry.
- `src/fleet_rlm/cli.py` and `src/fleet_rlm/optimize/gepa.py` open Stores for evaluation and GEPA.
- `src/fleet_rlm/session.py` calls `acquire_session_lease`, `runtime_settings`, `save_runtime_settings`,
  and `ensure_session` while building a runtime.
- `src/fleet_rlm/engine/turn.py` claims a Turn, commits the Turn record, and finishes failed Turns
  through the harness.
- `src/fleet_rlm/replay.py` validates review labels before `save_review_labels` writes them.

## Entry points for modification

- Add a table or column: append a new numbered entry to `_SCHEMA_MIGRATIONS` in
  `src/fleet_rlm/store/db.py`. Never edit a shipped migration.
- Add a query: add a method to `Store`, wrap it with `_retry_once` only if the statement is
  idempotent, and add harness validation if the input comes from a model or caller.
- Change history bounds: `_SESSION_HISTORY_TURNS`, `_SESSION_HISTORY_CHARS`, `_MAX_STORED_TURNS`, and
  `_MAX_TURN_RECORD_BYTES` in `src/fleet_rlm/store/db.py`.
- Change connection behavior: `Store.open` and the pool constants at the top of `db.py`.

## Key source files

| Path | Contents |
| --- | --- |
| `src/fleet_rlm/store/db.py` | All SQL, migrations, `Store`, harness, Lakebase connection class |
| `src/fleet_rlm/store/__init__.py` | Public exports |
| `src/fleet_rlm/session.py` | Store use during runtime construction and lease acquisition |
| `src/fleet_rlm/engine/turn.py` | Turn intent, completion, and failure persistence |
| `src/fleet_rlm/api/app.py` | Store lifespan and migration application order |
| `docs/reference/database.md` | Operator-facing database and Lakebase guidance |
| `tests/store/test_store.py` | Store behavior tests |

## Related

- [Schema and migrations](systems--store--schema-and-migrations)
- [Session and workspace](systems--session-and-workspace)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Architecture](overview--architecture)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Sandbox lifecycle and leases](systems--sandbox--lifecycle-and-leases)
- [Session and Turn primitives](primitives--session-and-turn)
- [Data models](reference--data-models)
- [Configuration](reference--configuration)
