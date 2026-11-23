# Development Workflow

## Set up a workspace

Follow [Getting started](overview--getting-started) and [Configuration](reference--configuration) for credentials and service setup. Use Python 3.13 with `uv` and Node 22 with `pnpm` (CircleCI uses Node 22.14). From the repo root, install from the lockfiles:

```sh
(cd backend && uv sync --python 3.13 --frozen)
(cd frontend && pnpm install --frozen-lockfile)
```

For a running app, configure `backend/.env` from `backend/.env.example` or inject the same settings into the backend process. Use a dedicated development Neon Postgres 18 branch. Point `FLEET_DATABASE_URL` at the pooled endpoint and `FLEET_DATABASE_DIRECT_URL` at the direct endpoint on that same branch. From the repo root, run `(cd backend && uv run alembic upgrade head)` after confirming the migration target. `backend/alembic/env.py` uses the direct URL with `NullPool`; the application uses the pooled URL defined in `backend/src/fleet_rlm/db.py`.

In separate terminals from the root:

```sh
make dev-backend    # FastAPI on port 8000, with reload
make dev-frontend   # Vite on port 5173
```

Open `http://localhost:5173`. `frontend/vite.config.ts` forwards `/api`, `/healthz`, and `/readyz` to the backend. If the backend requires a bearer token, set it in **Settings → General → API Bearer Token**. Optionally run `make mlflow` for a local tracking server and set `FLEET_MLFLOW_TRACKING_URI` to `http://127.0.0.1:5001` before starting the backend.

## Make and review a change

1. Identify the affected contract: database transaction, domain event, HTTP response, or UI state. Follow [Patterns and conventions](how-to-contribute--patterns-and-conventions) before crossing a module boundary.
2. Add coverage at that boundary. For a stream change, check persisted UI parts and terminal behavior as well as the incremental frames. See [SSE streaming](api--sse-streaming).
3. Run the applicable checks from `Makefile`: `make check-backend`, `make check-frontend`, or both via `make check`. Read [Testing](how-to-contribute--testing) before invoking the backend suite: a configured database can make it run live integration tests, and the CI wrapper stubs a Jev decision that bare pytest does not.
4. Run `git diff --check`. In the pull request, describe the problem, new behavior, contract impact, and the exact checks and results. Explicitly name what was not validated (for example, Daytona or Neon). The template mentions `make check-docs` **when available**; the current `Makefile` does not define it.
5. Choose exactly one release label (`release:feature`, `release:fix`, `release:breaking`, `release:maintenance`, or `release:none`). Include a user-facing note unless using `release:none`, and give migration instructions for a breaking change. See `.github/PULL_REQUEST_TEMPLATE.md` and [Deployment](deployment) for the distinction between merging a change and publishing a package.
