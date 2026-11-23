# Persistence

**Active contributors:** Zachary BENSALEM

Neon Postgres 18 stores the state a stateless worker needs to resume a Session on the next request. Five tables (`sessions`, `runs`, `files`, `memories`, and `workspace_settings`) hold Session metadata and DSPy history, the Run tree and saved UI parts, the File Manifest, Memory, and editable Deployment Settings. File bytes live on the Daytona Volume, not in Postgres. See [Data models](reference--data-models) for the schema and [Sandboxes](systems--sandboxes) for the Volume boundary.

## How a Root Run locks a Session

`acquire_root_run()` inserts a `running` Root Run in a short transaction. It generates a single Postgres `uuidv7()` for both the row ID and `root_run_id`. The partial unique index `uq_runs_one_running_root_per_session` covers `session_id` only where `parent_run_id IS NULL AND status = 'running'`. That committed row, not a held database connection or a process-local mutex, prevents a second Turn across workers. Other Sessions and child Runs are outside the index's conflict scope.

Only a violation of that named index is translated to `TurnConflictError`. On conflict the API attempts a Session-scoped stale-run sweep, retries admission once if it reaped anything, and otherwise returns HTTP 409. It also sweeps on worker startup. Expiry is measured from `created_at` (default 900 seconds), not from a heartbeat; the sweep fails expired Runs and still-running descendants of expired Root Runs in one transaction.

Child creation takes shared row locks on the Root Run and then the immediate parent, verifies that both are still running, and inserts the child with the parent's Session and incremented depth. Siblings can start concurrently; these locks serialize insertion with terminal updates and stale reaping. Session edits and deletion take a row lock on the Session and reject a running Root Run; that lock also serializes with the foreign-key check on a competing root insert. See [Turns](features--turns) for the request flow.

## Transaction boundaries

- Runtime traffic uses pooled `FLEET_DATABASE_URL` with psycopg `prepare_threshold=None`, compatible with PgBouncer transaction pooling. The SSE path opens and closes short-lived sessions via the session factory rather than holding an injected database session while waiting for Daytona, a model, or the stream.
- `finish_run()` updates only a still-`running` row, so late retries cannot overwrite a terminal result. Root finalization commits the answer, UI parts, and updated DSPy history together; the status change releases the index lock. On failure or cancellation the API terminalizes still-running children in a separate transaction before finishing the root.
- Artifact metadata is upserted separately before successful Root Run finalization; it is not part of the root/history transaction. The API defers new Artifact announcements and the successful finish frame until persistence succeeds. The browser reloads saved UI parts rather than replaying Python.
- The Settings override row is a singleton (`id = 1`); patching locks the row while merging overrides. The API allowlists editable keys and leaves credentials and other environment-managed values out of the stored JSON.

## Migrations and verification

Run `uv run alembic upgrade head` from `backend/` against the intended Neon branch. Alembic uses the **direct** `FLEET_DATABASE_DIRECT_URL` and `NullPool`, not the runtime pool. The first revision creates the base tables, the Root Run lock, and the Memory full-text index; the second adds workspace settings; the third adds indexes for Session and parent lookups. Postgres 18 supplies `uuidv7()`; Memory search currently uses a generated English `tsvector` and GIN index rather than vector similarity.

The tracked persistence layer has one storage module and four Alembic Python files (one runner and three revisions). Its dedicated integration suite is one file, with additional API coverage shared across systems. Database integration checks require a migrated Postgres 18 branch; without the configured database, those checks skip.

| Path | What to look for |
| --- | --- |
| `backend/src/fleet_rlm/db.py` | Models, engine and session factory, Run admission, terminal commits, and stale reaping |
| `backend/src/fleet_rlm/api.py` | Request boundaries, Session mutations, and terminal frame delivery |
| `backend/alembic/env.py` | Direct connection and migration transaction |
| `backend/alembic/versions/0001_initial_schema.py` | Base tables, Root Run lock, and Memory search index |
| `backend/alembic/versions/0002_workspace_settings.py` | Singleton Settings table |
| `backend/alembic/versions/0003_fk_and_query_indexes.py` | Additional Session and parent indexes |
| `backend/tests/test_phase1_locking.py` | Competing roots, concurrent children, expiry, Sandbox binding, and repository operations |
| `backend/tests/test_phase3_api.py` | HTTP conflicts, lazy reaping, and no held database connections across Daytona I/O |
