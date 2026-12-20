# Tooling

Fleet-RLM uses uv for Python, pnpm for JavaScript, Make targets at the repository root, CircleCI for CI, and a pre-commit configuration for local hygiene. This page lists what each tool does and how it is wired.

## Make targets (`Makefile`)

| Target | Runs |
| --- | --- |
| `make check` | `check-backend` then `check-frontend` |
| `make check-hygiene` | `uv run --locked --project backend python scripts/check_hygiene.py` |
| `make check-backend` | hygiene, then in `backend/`: `ruff check .`, `ruff format --check .`, `lint-imports`, `ty check`, `pytest` |
| `make check-frontend` | in `frontend/`: `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build` |
| `make dev-backend` | uvicorn `fleet_rlm.api:app` on 127.0.0.1:8000 with `--reload`, `--timeout-graceful-shutdown 15`, loading `.env` and unsetting `DAYTONA_V2_API_URL` |
| `make dev-frontend` | `pnpm dev --port 5173 --strictPort` |
| `make mlflow` | `docker compose up -d mlflow` |
| `make daytona-image-context REV=<commit> OUT=<tar>` | archive committed sandbox build inputs for a Daytona image build |

## Python tooling (`backend/`)

- **uv** with `uv.lock`; `.python-version` pins 3.13.13; supports 3.13 and 3.14.
- **ruff** (`0.17.x`) checks `E`, `F`, `I`, `B`, `UP` plus async, bugbear, pyupgrade, and ruff-specific selections; line length 100; target `py313`. Scripts are linted with the same config.
- **ty** type checker (`error-on-warning = true`) over `src` and `alembic`.
- **import-linter** enforces module layers and independence from `[tool.importlinter]` in `backend/pyproject.toml`: HTTP routers independent, backend dependency layers, only `interpreter` imports `daytona`, only `storage` imports `boto3`, FastAPI only in HTTP, `optimize` never imports HTTP/UI stream, `ui_stream` protected to `http.chat` and `http.turn`.
- **hatchling** builds the wheel. The wheel packages `backend/src/fleet_rlm`, `skills` as `fleet_rlm/bundled_skills`, `eval_datasets` as `fleet_rlm/eval_datasets`, plus `alembic`, `alembic.ini`, and `snapshot` files.
- **Alembic** migrations in `backend/alembic/versions/` (0001–0019).

## Frontend tooling (`frontend/`)

- **Node 26.13.1** (`.node-version`) and **pnpm 12.23.0**.
- **Vite 8** with `@vitejs/plugin-react` and `@tailwindcss/vite`; dev proxy forwards `/api`, `/healthz`, `/readyz` to `http://127.0.0.1:8000` and sets `x-accel-buffering: no` for SSE responses.
- **TypeScript 7** strict config (`tsconfig.app.json`: `strict`, `noUnusedLocals`, `noUnusedParameters`, `verbatimModuleSyntax`, `erasableSyntaxOnly`, `noFallthroughCasesInSwitch`, `@/*` path alias).
- **oxlint** plus two custom scripts:
  - `frontend/check-lint.mjs` counts complexity diagnostics and design violations against the merge base (`origin/main` / `HEAD^` on main / `FLEET_HYGIENE_BASE`), failing new violations only.
  - `frontend/check-design.mjs` enforces the design policy: no fixed JSX `style` values, no literal palette colors or arbitrary numeric typography in classes, no `transition-all`, and no direct imports of covered Base UI primitives in product code.
- **Vitest 5** (Node default, jsdom for opted-in DOM tests) and **Playwright** (`frontend/playwright.config.ts`, `pnpm e2e`) against a live stack.
- **shadcn / Base UI** wrappers in `frontend/src/components/ui/`; shared config in `frontend/components.json`.

## Preview, lint, and hygiene

- **pre-commit** (`.pre-commit-config.yaml`): general hooks (large files, case conflicts, merge conflicts, EOF/whitespace, YAML/TOML checks), ruff check and format (including scripts), and `ty check` for backend changes. Full backend checks are a manual stage.
- **`scripts/check_hygiene.py`** (run by `make check-hygiene` and CI):
  - detects new functions whose cyclomatic complexity exceeds their merge-base limit (default 10) using ruff's `C901`;
  - checks third-party import ownership: `fastapi` belongs in `backend/src/fleet_rlm/api.py` or `backend/src/fleet_rlm/http/`, `daytona` in `backend/src/fleet_rlm/interpreter/`, `boto3`/`botocore` in `backend/src/fleet_rlm/storage.py` (per `scripts/check_hygiene.py` `OWNERS`);
  - validates relative links in tracked README, AGENTS, GLOSSARY, frontend README, and `docs/*.md`;
  - runs ruff on `scripts/`.
- **`make daytona-image-context`** archives `backend/snapshot/Dockerfile`, `backend/snapshot/requirements.lock`, and `backend/skills` from a commit for `daytona image build`.

## CircleCI (`.circleci/`)

- **`config.yml`** runs a `path-filtering/filter` setup workflow that maps changed paths to `run-backend`, `run-frontend`, or `run-all` booleans and hands off to `continue-config.yml` (base revision `main`).
- **`continue-config.yml`** defines `backend-check`, `backend-py314`, `neon-smoke`, `frontend-check`, and `skip-notice`, and four workflows: `neon-smoke` (push/manual on `main` with the `neon-ci` context), `required-ci` (pull requests and `main`), path-filtered `backend`/`frontend` on other branches, and `skip-notice`.
- **`deploy.yml`** is the PyPI release pipeline: preflight against `backend/pyproject.toml` and PyPI, build and twine-check distributions, sha256 sums, wheel smoke (`smoke-wheel.sh`), Smart Deployments validation (`pypi_release.py`), publish with twine, and a PyPI canary that downloads the published wheel, checks digests, and smoke-tests it.
- **`neon-smoke.sh`** provisions a disposable Neon branch, runs migrations and Postgres tests, and deletes the branch in teardown.

## Scripts

- `scripts/check_hygiene.py` — repository contract checks described above.
- `scripts/neon/rehearse_roles.py` and `scripts/neon/fleet_roles.sql` — Neon role provisioning rehearsal (migrator vs runtime permissions and contention).
- `scripts/offline_transfer.py`, `scripts/project_reuse_cases.py`, `scripts/fleet_workflow_baseline.py`, `scripts/workflow_http.py`, `scripts/workflow_evidence.py` — offline project workflows and staging live baselines.
- `scripts/long_context_*.py`, `scripts/oolong_*.py`, `scripts/*_skill_cases.py`, `scripts/diagnostics/*.py` — evaluation and diagnostic harnesses (see `docs/evaluation.md` and `scripts/diagnostics/README.md`).

## Related pages

- [Development workflow](how-to-contribute--development-workflow)
- [Testing](how-to-contribute--testing)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Deployment](deployment)
- [Reference: Configuration](reference--configuration)
