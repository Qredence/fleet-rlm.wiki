# Getting started

This page covers the prerequisites, install steps, migrations, and local run commands for developing Fleet-RLM. For operator procedures (provider setup, sandbox image rollout, offline optimization, Neon roles), see the [operating runbook](deployment).

## Prerequisites

- Python 3.13 or 3.14 and `uv` (repository pins `3.13.13` in `.python-version`)
- Node.js `26.13.1` from `.node-version` and pnpm `12.23.0`
- A Neon Postgres 18 branch with TLS and channel binding, providing a pooled URL and a direct URL to the same database
- A private S3-compatible object storage bucket on the same branch
- A Daytona v2 API key and a built sandbox image
- LLM credentials (a primary model, sub-model, and decision model) and optionally a TypeSafe key

## Install and migrate

Run from the repository root:

```bash
(cd backend && uv sync --locked --python 3.13 && \
  uv run --locked --env-file .env alembic upgrade head)
(cd frontend && pnpm install --frozen-lockfile)
```

Copy `backend/.env.example` to `backend/.env` and fill in:

- `FLEET_DATABASE_URL` (pooled) and `FLEET_DATABASE_DIRECT_URL` (direct)
- `FLEET_S3_BUCKET`, `FLEET_S3_ENDPOINT_URL`, region and access keys
- `FLEET_DAYTONA_API_KEY` and `FLEET_DAYTONA_IMAGE`
- `FLEET_LLM_MODEL`, `FLEET_SUB_LLM_MODEL`, `FLEET_LLM_API_KEY`
- Optional `TAVILY_API_KEY` for web research

## Run locally

Start both servers in separate terminals from the repository root:

```bash
make dev-backend    # FastAPI on 127.0.0.1:8000 (uvicorn --reload)
make dev-frontend   # Vite on 127.0.0.1:5173
```

Open `http://localhost:5173`. Vite proxies `/api`, `/healthz`, and `/readyz` to the backend and preserves unbuffered SSE. The app has no user login by default on loopback; for a shared deployment set `FLEET_SHARED_DEPLOYMENT=true` and distinct bearer tokens.

## Run only the API from PyPI

The `fleet-rlm` wheel includes the backend, migrations, bundled Skills, and sandbox image inputs, but not the frontend:

```bash
uv venv && uv pip install fleet-rlm
uv run fleet-rlm init      # guided setup of ./.env, checking each service
uv run fleet-rlm sandbox   # build Daytona image + dataset volume
uv run fleet-rlm migrate   # alembic upgrade head
uv run fleet-rlm serve     # API on 127.0.0.1:8000
```

## Optional local tracing

```bash
make mlflow   # docker compose up -d mlflow (127.0.0.1:5001)
# then set FLEET_MLFLOW_TRACKING_URI=http://127.0.0.1:5001 in backend/.env
```

## Verify changes

| Change | Command |
| --- | --- |
| Documentation | `make check-hygiene` and `git diff --check` |
| Backend | `make check-backend` (ruff check/format, lint-imports, ty, pytest) |
| Frontend | `make check-frontend` (pnpm lint, typecheck, test, build) |
| Both | `make check` |

The backend also has an opt-in live suite gated by environment variables used for staging rollout checks. See [Testing](how-to-contribute--testing) for details.

## Troubleshooting startup

- **Schema revision mismatch.** The backend calls `store.check_schema_revision` on startup and refuses to start when the database head differs from the installed migrations. Run `fleet-rlm migrate` with the same `.env`.
- **Daytona v2 URL set.** `make dev-backend` unsets `DAYTONA_V2_API_URL`; if starting uvicorn directly, unset it too.
- **Chat body too large.** The default request limit is 1 MiB; set `FLEET_CHAT_MAX_BODY_BYTES=3145728` for larger inline prompts.
- **Provider admin 403.** On shared deployments or loopback with a workspace token, provider routes require `FLEET_PROVIDER_ADMIN_TOKEN`.

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Tooling](how-to-contribute--tooling)
- [Configuration](reference--configuration)
- [Deployment](deployment)
