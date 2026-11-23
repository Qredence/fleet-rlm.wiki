# Tooling

| Tool | Role | Source |
| --- | --- | --- |
| `uv`, Python 3.13, Hatchling | Resolve and run the backend; build the `fleet-rlm` distribution. | `backend/pyproject.toml`, `backend/uv.lock` |
| Ruff, import-linter, ty | Check backend lint and formatting, dependency layers, and types. | `backend/pyproject.toml`, `Makefile` |
| pytest, pytest-asyncio | Run Python checks and ASGI tests; see [Testing](how-to-contribute--testing) for database and provider boundaries. | `backend/tests/`, `.circleci/fleet_ci_pytest.py` |
| Alembic, SQLAlchemy, psycopg | Migrate via the direct endpoint; run the app via the pooled endpoint with `prepare_threshold=None`. | `backend/alembic/env.py`, `backend/alembic/versions/`, `backend/src/fleet_rlm/db.py` |
| pnpm, Vite, Oxlint, TypeScript, Vitest | Install frontend dependencies, serve development traffic, lint, type-check, test, and build `frontend/dist/`. | `frontend/package.json`, `frontend/pnpm-lock.yaml`, `frontend/vite.config.ts` |
| Docker Compose, MLflow 3.18 | Run the optional external tracking server. The Compose file binds host port 5001 to container port 5000 and persists SQLite and artifacts in a named volume. It does not start the API or SPA. | `docker-compose.yml`, `Makefile` |
| CircleCI | Install frozen dependencies, run core gates, and separately validate a package release. | `.circleci/config.yml`, `.circleci/continue-config.yml`, `.circleci/deploy.yml` |

To format Python, use `uv run ruff format` from `backend/`; use `uv run ruff format --check .` to verify without rewriting. Run `uv run lint-imports` when moving code between backend modules. In `frontend/`, `pnpm build` runs `tsc -b` before Vite; `pnpm typecheck` checks both the app and Vite config without emitting. `pnpm preview` previews a build locally, not a production proxy.

`backend/snapshot/Dockerfile` is the **Daytona execution image**, built with `backend/` as its context. Do not treat it as an API image or pass backend LLM/database secrets into it. See [Configuration](reference--configuration) and [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the host/runtime boundary.
