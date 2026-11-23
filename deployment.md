# Deployment

The PyPI release pipeline publishes a Python backend distribution. It does not deploy the FastAPI service, the Vite SPA, a Daytona Snapshot, or the supporting services. The repository does not establish an active production frontend host or an automatic application rollout.

## Continuous integration

`.circleci/config.yml` filters paths relative to `main` and passes flags to `.circleci/continue-config.yml`. On **pull requests and `main`**, both core jobs run regardless of path flags. For other triggers on other branches, `backend/` and `frontend/` changes select their respective jobs. Shared changes matching `.circleci/`, `Makefile`, `docker-compose.yml`, `.pre-commit-config.yaml`, or `.python-version` select both; if nothing matches, CI runs a skip-notice job.

| Job | Core gates |
| --- | --- |
| Backend (Python 3.13) | `uv sync --frozen`, Ruff lint and format check, import-linter, ty, pytest with `.circleci/fleet_ci_pytest.py`. |
| Frontend (Node 22.14) | `pnpm install --frozen-lockfile`, Oxlint, TypeScript type checking, Vitest, and production build. |

These jobs are not production smoke tests. Postgres fixture tests can skip without a migrated database, and live engine checks are opt-in. See [Testing](how-to-contribute--testing).

## PyPI release and canary

The separate `.circleci/deploy.yml` pipeline requires `main` and nonempty `release_version` and `release_sha`. The checked-in configuration does not establish that merging a version bump invokes this pipeline; `.github/PULL_REQUEST_TEMPLATE.md` makes automatic publication conditional on rollout activation.

1. **Prepare:** Check that `HEAD` and the CircleCI commit equal the requested SHA. `.circleci/pypi_release.py` accepts stable `X.Y.Z` only, checks the name and version in `backend/pyproject.toml`, and refuses a version that already exists on PyPI. Build wheel and sdist with Python 3.13, run `twine check`, record SHA-256 digests, and smoke-test the built wheel.
2. **Publish:** Require the validation webhook token before upload. The serialized publish job rechecks the digests, requires the restricted PyPI token, creates the `fleet-rlm-pypi` Smart Deployments plan (`fleet-rlm` component, `pypi` environment), uploads, and marks the release `RUNNING`. A failed upload after planning marks the release `FAILED`.
3. **Verify the public registry:** The canary has a 10-minute job-command timeout. `.circleci/pypi_release.py` checks that public filenames and digests exactly match the build manifest, then downloads and hashes the public wheel. `.circleci/smoke-wheel.sh` installs it in a fresh Python 3.13 environment, runs `uv pip check`, verifies the installed version, and inspects the imported app's OpenAPI schema for `/healthz`. It does not start the app or check a live database, Daytona, model, or frontend.
4. **Validate and respond:** Smart Deployments evaluates the `pypi_canary` signal for 20 minutes and fails on one triggered alert. A failed or cancelled canary submits that alert; if the webhook call fails, the job marks the release failed directly. Auto-rollback is disabled. If a published version is bad, inspect the job and registry evidence, move consumers back to a known-good version where appropriate, and decide whether to yank the bad version and publish a fixed version. Do not try to replace files under the same version.

## Hosting the application

Use [Getting started](overview--getting-started) to establish the local baseline, then configure the following for your hosting environment:

- **API and migrations:** Run the Python 3.13 ASGI app `fleet_rlm.api:app` behind HTTPS. Ship the checked-in Alembic configuration and revisions in `backend/` as part of deployment, not just the wheel smoke check. Migrate using `FLEET_DATABASE_DIRECT_URL` on the target Neon Postgres 18 branch; point workers at the corresponding pooled `FLEET_DATABASE_URL`. Account for each worker's connection pool and Turn concurrency settings. Use `/healthz` and `/readyz` for separate probes; readiness is not a provider check. See [Configuration](reference--configuration) and [Debugging](how-to-contribute--debugging).
- **Workspace, models, and tracing:** Configure the Daytona credential, Snapshot, target, and Volume, plus host-only LLM and TypeSafe credentials. Give replicas that must see the same installed skills a shared persistent `FLEET_SKILLS_DIR`. MLflow is external; `docker-compose.yml` is a local tracking setup, not a production stack. Deploy compatible compiled artifacts intentionally and pin the exact decision-model snapshot for calibrated gates. See [Tracing](how-to-monitor--tracing) and [Optimization](systems--optimization).
- **Static frontend:** Build with `pnpm build` from `frontend/` and serve `frontend/dist/`. `frontend/src/main.tsx` uses `HashRouter`: a link like `/#/sessions/<id>` sends only `/` to the server, so current app routes do not require a path-based SPA rewrite. Serve `index.html` at the entry URL. If the host needs an SPA fallback, scope it to frontend document routes; never rewrite `/api`, health probes, or missing asset requests to HTML.
- **Same-origin API and streaming:** The client in `frontend/src/lib/api.ts` uses relative `/api` URLs. Route those and any exposed `/healthz` and `/readyz` to the backend before the static fallback. The proxy in `frontend/vite.config.ts` is development-only. Forward authorization and the POST body; preserve `Content-Type: text/event-stream` and `x-vercel-ai-ui-message-stream: v1`, disable response buffering, and give streamed responses appropriate idle timeouts. Preserve disconnect handling so stopping in the browser can cancel the server-side Turn. Align upload limits with the application's limit and multipart overhead. See [SSE streaming](api--sse-streaming).

Before rolling out to users, verify the production-like route, probes, deep link, and incremental stream in staging. Keep application rollback separate from package rollback: retain a known-good backend/frontend pair and check migration compatibility before reverting binaries. Neither the PyPI canary nor Smart Deployments rolls back a hosted app or its database.
