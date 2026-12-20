# Development workflow

Fleet-RLM is a two-package repository: `backend/` (Python, uv) and `frontend/` (TypeScript, pnpm), verified together by root `make` targets. This page walks through the loop from checkout to merged pull request.

## Set up

```bash
# backend
(cd backend && uv sync --locked --python 3.13)

# frontend
(cd frontend && pnpm install --frozen-lockfile)

# local services (separate terminals)
make dev-backend     # uvicorn on 127.0.0.1:8000
make dev-frontend    # Vite on 127.0.0.1:5173
make mlflow          # optional, MLflow on 127.0.0.1:5001
```

Before running migrations, copy `backend/.env.example` to `backend/.env` and configure the database URLs, object storage, Daytona, and model settings (see [Getting started](overview--getting-started)).

## Make a change

1. Check `git status --short` to see existing work in the tree. Do not revert or overwrite unrelated changes.
2. Find the owning module for your change (see [Architecture](overview--architecture)). Respect import boundaries declared in `backend/pyproject.toml` and enforced by `lint-imports`.
3. Implement the simplest complete change, and remove superseded code as part of the same change.
4. Add or extend tests near the code you touched (`backend/tests/`, `backend/src/**/*.test.*`, `backend/src/**/*.test.tsx`).
5. Run focused checks, then the applicable root checks.

## Verify

| Change | Command |
| --- | --- |
| Backend code | `make check-backend` (ruff check, ruff format --check, lint-imports, ty check, pytest) |
| Frontend code | `make check-frontend` (pnpm lint, typecheck, test, build) |
| Documentation only | `make check-hygiene` and `git diff --check` |
| Backend and frontend | `make check` |

`make check-hygiene` runs `scripts/check_hygiene.py`, which compares the working tree against its merge base (`origin/main`, or `FLEET_HYGIENE_BASE` when set). It checks per-function cyclomatic complexity, module ownership for third-party imports, Markdown links in tracked docs, and that `scripts/` passes ruff. `git diff --check` catches trailing whitespace and conflict markers.

## Pull request process

The `.github/PULL_REQUEST_TEMPLATE.md` template and CircleCI define the shared expectations:

- CircleCI's setup job (`path-filtering/filter` in `.circleci/config.yml`) marks `run-backend`, `run-frontend`, or `run-all` from the changed paths. Pull requests and `main` always run the `required-ci` workflow: `backend-check`, `backend-py314`, and `frontend-check` (see `.circleci/continue-config.yml`).
- `backend-check` runs ruff, import-linter, ty, pytest, `make check-hygiene` against the merge base, and builds and smoke-tests the wheel (`smoke-wheel.sh`).
- `frontend-check` runs `pnpm lint`, `pnpm typecheck`, `pnpm test`, and `pnpm build` on Node 26.13.1.
- The `neon-smoke` workflow runs only on pushes and manual triggers on `main`, using the `neon-ci` context to create a disposable Neon branch, migrate, test, and clean up.

Keep commits focused and messages descriptive. Recent history uses imperative subjects with a scope where helpful and PR numbers in merge titles.

## Related pages

- [Testing](how-to-contribute--testing)
- [Tooling](how-to-contribute--tooling)
- [Debugging](how-to-contribute--debugging)
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
- [Deployment](deployment)
