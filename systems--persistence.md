# Persistence

Fleet RLM stores Sessions, Turns, Runs, Sandbox bindings, Attachments, Artifacts, and Skills in PostgreSQL (SQLite for offline tests) through SQLAlchemy async models and repositories. Alembic owns all live schema; `create_all` exists only as an explicit test and local-development helper.

## Purpose

The persistence layer gives the Turn pipeline a durable source of truth for session history, run claims, and committed output. Repositories expose narrow domain operations to `chat/`, `sessions/`, `files/`, and `artifacts/`; routes never touch the database directly.

## Key abstractions

- **Engine and sessions**: `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/database.py` builds the async engine. `normalize_database_url` accepts `postgres://`, `postgresql://`, and `sqlite://` URLs and upgrades them to the async drivers (`postgresql+asyncpg`, `sqlite+aiosqlite`). It also strips `channel_binding` and converts `sslmode` to asyncpg's `ssl` option, since libpq-style parameters are not accepted by asyncpg.
- **Postgres pool policy**, asyncpg engines get `pool_pre_ping=True` and `pool_recycle=1800` seconds. This covers Lakebase Postgres endpoints that suspend when idle and enforce short connection lifetimes; SQLite keeps SQLAlchemy defaults.
- **Rows**: `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/models.py` declares nine portable-JSON tables with UUID primary keys: `UserRow`, `WorkspaceRow`, `SessionRow`, `TurnRow`, `RunRow`, `SandboxBindingRow`, `AttachmentRow`, `ArtifactRow`, and the retained `SkillRow` (the active bundled Skill catalog is in memory).
- **Repositories**: `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/repositories/` holds `turns.py`, `session_catalog.py`, `attachments.py`, and `artifacts.py`, each pairing a SQLAlchemy implementation with an in-memory twin for tests.

## Invariants in the Turn and Run tables

`TurnRow` and `RunRow` encode lifecycle rules as database constraints, not just application code.

- `TurnRow` has a check constraint (`ck_fleet_turns_role_shape`) requiring that a `user` row carries `user_input_json` and no `committed_turn_json`, and an `assistant` row the reverse. Unique constraints pin `(session_id, sequence)` and `(run_id, role)`.
- `RunRow` constrains status to `running`, `settling`, `completed`, `failed`, `cancelled`, `timeout`, and enforces per-status column shape (`ck_fleet_runs_terminal_shape`): for example `running` rows must have a live claim owner and heartbeat and no commit checkpoint, while terminal failure rows must carry a `failure_code` and no claim owner.
- Two partial unique indexes on `RunRow` enforce one live Run per session: `uq_fleet_runs_live_idempotency` on `(session_id, idempotency_key)` over `running`, `settling`, `completed` statuses, and `uq_fleet_runs_one_running` on `session_id` over `running` and `settling`. A recovery-scan index `ix_fleet_runs_recovery_scan` on `(status, claim_heartbeat_at)` supports stale-claim sweeps.

## Shared claim transitions

Both Turn state stores: `InMemoryTurnStateStore` and `SqlAlchemyTurnStateStore` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/repositories/turns.py`, share the pure `transition_claim` operation from `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/chat/turn_claim.py`. `TurnLifecycleService` translates lifecycle outcomes into typed Claim commands; the stores apply identical policy to either the row or the in-memory map, keeping test and live behavior aligned.

## Alembic discipline

Alembic owns live schema evolution through one canonical baseline plus small follow-up migrations:

- `019f5b3c96bd_canonical_coordinated_turn_baseline`
- `019f7950a1b2_add_turn_settling_recovery`
- `019f8c1d2e3f_add_run_recovery_scan_index`

Configuration lives in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/alembic.ini` (`script_location = migrations`). `ensure_database_compatible` in `database.py` fail-closes on startup when the reachable database is not at the Alembic head, with the single remediation message `run uv run python scripts/db_init.py`. `scripts/db_init.py` upgrades a fresh `FLEET_DATABASE_URL` database; `alembic check` detects model-vs-migration drift.

## SQLite versus PostgreSQL rule

`create_tables` in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/database.py` calls `Base.metadata.create_all` and is restricted to explicit SQLite test and offline helpers. Live PostgreSQL never gets `create_all`; if the `alembic_version` table is missing, compatibility checks raise `DatabaseCompatibilityError` instead of silently creating tables.

## Integration points

- Composition in `composition/` wires the engine and repositories at startup after `ensure_database_compatible` passes.
- The session and turn history pages depend on `SqlAlchemySessionCatalog` cursor pagination (`after_sequence`).

## Entry points for modification

- New column or constraint: edit `models.py`, add an Alembic migration under `migrations/versions/`, verify with `alembic check` against an upgraded empty database.
- New repository capability: extend the matching module in `repositories/` and keep the in-memory twin in sync.

## Key source files

- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/database.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/models.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/repositories/turns.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/persistence/repositories/session_catalog.py`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/migrations/versions/`
- `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/scripts/db_init.py`

## See also

- [Data models](reference--data-models)
- [Turn pipeline](turn-pipeline/index.md)
- [Sessions and history](systems--sessions-history)
