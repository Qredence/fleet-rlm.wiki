# Migration context

Fleet-RLM changed substantially between November and December 2026. This page explains what the migrations represent and what operators need to know when upgrading. The release notes are in `CHANGELOG.md`.

## The 0.14.0 stateless workspace cutover (Nov 2026)

Release 0.14.0 replaced the earlier single-host runtime, `fleet` CLI, and Textual TUI (0.13.0) with a stateless FastAPI backend in `backend/src/fleet_rlm/` and a React browser workspace. The new schema started from migrations `0001`–`0003`:

- `0001_initial_schema.py` creates `sessions`, `runs`, files, memories, and workspace settings on Postgres 18 with `uuidv7()`, JSONB records, and Postgres full-text search (vector extension created).
- `0002_workspace_settings.py` adds the singleton settings row for mutable overrides.
- `0003_fk_and_query_indexes.py` adds foreign-key and query indexes, including the single-writer partial unique index for running root runs.

Upgrading required a clean database cutover: a fresh Neon Postgres 18 database and dedicated workspace storage, because the layout replaced the 0.13.0 schema, CLI, and TUI.

## Daytona v2 and Neon Object Storage (Nov 2026)

Migration `0004_daytona_v2_cutover.py` accompanied PR #712. It clears sandbox bindings and file manifests while preserving conversations and memories. Operators were told to drain writes, archive workspace files, save a restore point, configure the Daytona v2 image and Neon Object Storage, apply Alembic through head, and re-upload retained files.

The related commits moved Daytona client and workspace filesystem operations into `fleet_rlm.interpreter`, enforced that only the interpreter imports `daytona`, and added artifact publication limits and manifest reconciliation. `0005_sandbox_cleanup.py` and `0006_workspace_recovery.py` added cleanup and pending-workspace recovery fields (for example `pending_sandbox_name`, `sandbox_needs_cleanup`, upload leases and object cleanup rows). Later commits (`#836`, Dec 2026) removed Daytona v0 compatibility entirely.

The rollout gates for the Daytona v2 side are recorded in `docs/daytona-v2-migration.md`.

## Turn lessons, titles, scopes, Skills, and optimization (Nov–Dec 2026)

- `0007_turn_lessons.py` — turn lesson/telemetry fields.
- `0008_optimization_jobs.py`, `0009_optimization_extensions.py` — optimization control plane tables, dataset storage, job progress, and active-target uniqueness.
- `0010_session_titles.py`, `0011_session_reasoning_override.py` — session title and per-session reasoning effort.
- `0012_procedure_memory_scope.py` — `project` scope for procedure memories alongside session/global.
- `0013_memory_evaluation_jobs.py`, `0014_skill_revision_evaluation.py` — report-only memory evaluation and Skill revision evaluation.
- `0015_installed_skills.py` — installed Skills stored in Postgres so all workers share the same bytes and SHA-256. Files written before this migration under `FLEET_SKILLS_DIR/.installed` are no longer read; import them once with `fleet-rlm import-installed-skills`.

## Project workspaces (Dec 2026)

Migrations `0016`–`0019` implement projects:

- `0016_projects.py` — `projects` table, optional `sessions.project_id` with an immutability trigger so membership never changes after creation; `ON DELETE RESTRICT` protects projects from accidental session deletion cascading.
- `0017_project_files.py` — `project_files` with versions, request IDs, digests, source references, dependency IDs, and an index for recovery of non-committed rows.
- `0018_project_policy.py` — `project_policy` versioning and project Skills policy (instructions, skill allowlist, default pins).
- `0019_project_context.py` — project context, search, and skill ownership fields.

Rolling upgrades that involve project publication require draining workers and confirming `uv run alembic current` through `0019_project_context`. Never downgrade across saved project data; restart workers on a schema-compatible build and retain tables and the bucket.

## CLI and module restructuring (Dec 2026)

- Commit `e3ed0a11a` (Dec 14) made sandboxes install packages with `uv` only (pip is disabled in the snapshot image).
- `0.16.0` shipped the `fleet-rlm` PyPI CLI (`init`, `sandbox`, `migrate`, `serve`) replacing `python -m fleet_rlm.maintenance` commands with `fleet-rlm import-installed-skills` and `fleet-rlm resume-session-deletes`. `backend/src/fleet_rlm/maintenance.py` now fails loudly if invoked as a module.
- Package splits (`#882`) moved `db`, `interpreter`, `opt_runner`, and `optimize` into subpackages; chat turn preparation was split into `backend/src/fleet_rlm/http/turn_common.py`, `backend/src/fleet_rlm/http/turn_context.py`, and `backend/src/fleet_rlm/http/turn_workspace.py` (`#887`).
- Native DSPy RLM backend and removal of provider environment-key fallback (`#879`) landed the same week.

## Related pages

- [Lore](lore)
- [Design decisions](background--design-decisions)
- [Deployment](deployment)
- [Persistence](systems--persistence)
- [Features: Project workspaces](features--project-workspaces)
