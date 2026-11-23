# Dependencies

Counts below are direct manifest entries, not transitive packages or lockfile totals. A dependency with extras counts as one entry. Host packages, frontend packages, and snapshot packages have separate install boundaries.

## Backend (Python 3.13)

`backend/pyproject.toml` requires Python `>=3.13,<3.14` and declares 10 project dependencies:

| Role | Count | Packages |
| --- | ---: | --- |
| HTTP and SSE | 2 | `fastapi[standard]>=0.165.0`, `httpx>=0.28.0` |
| Agent and sandbox | 2 | `dspy==3.5.0`, `daytona[v0-sdk]>=2.1.0,<3` |
| Postgres and migrations | 3 | `sqlalchemy[asyncio]>=2.1.9`, `alembic>=1.20.1`, `psycopg[binary]>=3.3.9` |
| Settings and skill metadata | 2 | `pydantic-settings>=2.16.3`, `pyyaml>=6.0.2` |
| Tracing and evaluation | 1 | `mlflow>=3.18.0` (installed as a dependency even when tracking is off) |

The `dev` group contains five entries: `pytest`, `pytest-asyncio`, `ruff`, `import-linter`, and `ty`. Hatchling is the separate build-system requirement. Use `backend/uv.lock` for resolved versions.

## Frontend (Vite SPA)

`frontend/package.json` declares 20 `dependencies` and eight `devDependencies`. The declared `dependencies` bucket also contains styling/CLI tooling; it is not a count of the modules shipped to browsers.

| Role | Count | Packages |
| --- | ---: | --- |
| App shell and routing | 4 | `react`, `react-dom`, `react-router`, `react-resizable-panels` |
| AI SDK and UI-message streaming | 2 | `ai`, `@ai-sdk/react` |
| Components, icons, type, and styles | 10 | `@base-ui/react`, `@fontsource-variable/geist`, `@shadcn/react`, `@tailwindcss/vite`, `class-variance-authority`, `cn`, `lucide-react`, `shadcn`, `tailwindcss`, `tw-animate-css` |
| Previews and formatted content | 4 | `pdfjs-dist`, `react-markdown`, `remark-gfm`, `shiki` |
| Development | 8 | `@types/node`, `@types/react`, `@types/react-dom`, `@vitejs/plugin-react`, `oxlint`, `typescript`, `vite`, `vitest` |

The manifest uses React 19, AI SDK 7 (`ai`) with the React adapter 4, Tailwind 4, and Vite 8. The local setup uses Node 22+ and pnpm; resolved versions are in `frontend/pnpm-lock.yaml`. The React adapter consumes the AI SDK v1 UI-message stream directly; the frontend does not implement a separate wire protocol.

## Daytona snapshot and external services

`backend/snapshot/Dockerfile` starts from `python:3.13-slim`, installs `uv`, then installs nine explicit Python packages: pinned `dspy==3.5.0`; numerical and tabular tools `numpy`, `pandas`, `pyarrow`, `scipy`; file tools `openpyxl`, `pypdf`; and graphics tools `pillow`, `matplotlib`. The image copies bundled Skills into read-only `/opt/skills`; it is separate from the backend environment.

The backend requires Neon Postgres 18, Daytona, and model providers for serving and decisions. MLflow tracking is optional and external to the API process. The local recipe in `docker-compose.yml` pins the MLflow server image to `v3.18.0`; this is separate from the backend's minimum package version. See [Configuration](reference--configuration), [Sandboxes](systems--sandboxes), and [Optimization](systems--optimization).

**Sources:** `backend/pyproject.toml`, `backend/uv.lock`, `frontend/package.json`, `frontend/pnpm-lock.yaml`, `backend/snapshot/Dockerfile`, `docker-compose.yml`, `README.md`.
