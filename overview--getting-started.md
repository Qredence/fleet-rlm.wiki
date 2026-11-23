# Getting started

Run FastAPI and Vite side by side for local development. A live Turn needs a Postgres branch, a Daytona Volume and Snapshot, and model credentials.

## Set up the services

Install Python 3.13 with `uv`, Node 22 or newer with `pnpm`, and Docker only if you want the local MLflow server. Provision a Neon Postgres 18 branch with pooled and direct endpoints and a Daytona Snapshot built from `backend/snapshot/Dockerfile`.

From the repository root:

```bash
cp backend/.env.example backend/.env
```

Set both database URLs, `FLEET_DAYTONA_API_KEY`, `FLEET_DAYTONA_VOLUME_ID`, `FLEET_LLM_MODEL`, `FLEET_SUB_LLM_MODEL`, `FLEET_LLM_API_KEY`, and `TYPESAFE_API_KEY`. Check the configured Snapshot name and clear legacy `DAYTONA_API_URL` and `DAYTONA_V2_API_URL` shell overrides when using the Daytona 2.x SDK. Keep real values out of Git.

```bash
(cd backend && uv sync --python 3.13 && uv run alembic upgrade head)
(cd frontend && pnpm install)
```

## Open the workspace

Run `make dev-backend` and `make dev-frontend` in separate terminals. Open `http://localhost:5173`; `frontend/vite.config.ts` forwards API and health requests to port 8000. If the backend requires a bearer token, enter it in **Settings → General → API Bearer Token**. The browser stores it for the tab session.

Create a Session and send a simple prompt before adding a file. If the server is reachable but a Turn cannot start, use [Debugging](how-to-contribute--debugging) to separate readiness, model, and Sandbox problems. To enable traces, run `make mlflow` and set `FLEET_MLFLOW_TRACKING_URI=http://127.0.0.1:5001` before starting FastAPI.

`make check` runs both package check suites; `pnpm build` from `frontend/` creates the static frontend. See [Configuration](reference--configuration) for the boundary between environment variables and settings editable in the browser.
