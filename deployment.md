# Deployment

Fleet-RLM ships as a Python wheel (`fleet-rlm`) with a FastAPI backend, migrations, bundled Skills, and sandbox image inputs, plus a separate static React frontend. The sandbox runs from a prebuilt Daytona snapshot image. This page covers the deployment surfaces, the release pipeline, shared deployments, and rollback considerations. Detailed operator steps live in `docs/runbooks/operating-fleet-rlm.md`.

## Surfaces

| Piece | Artifact | Notes |
| --- | --- | --- |
| Backend API | `fleet_rlm-*.whl` on PyPI (hatchling build from `backend/pyproject.toml`) | Includes `fleet_rlm`, `fleet_rlm.bundled_skills`, `fleet_rlm.eval_datasets`, `fleet_rlm.alembic`, `alembic.ini`, and `snapshot/` inputs |
| Frontend | Static Vite build (`frontend/dist/`) | Not included in the wheel; serve separately and set `FLEET_CORS_ORIGINS` to its origin |
| Postgres schema | Alembic revisions `0001`–`0019` | Postgres 18 (Neon) with TLS and channel binding; pooled URL at runtime, direct URL for migrations |
| Object storage | Private S3-compatible bucket | Same Neon branch as the database; `FLEET_S3_*` |
| Sandbox image | Daytona image built from `backend/snapshot/Dockerfile` and `requirements.lock` | Named `fleet-rlm-<version>` by `fleet-rlm sandbox`; set `FLEET_DAYTONA_IMAGE` |
| Dataset volume | Daytona volume `fleet-eval-datasets` (configurable) | Legacy optimizer datasets; new uploads use Neon Object Storage |

## Run the backend from PyPI

```bash
uv venv && uv pip install fleet-rlm
uv run fleet-rlm init      # guided ./.env setup with live checks per step
uv run fleet-rlm sandbox   # build/reuse the Daytona image + dataset volume
uv run fleet-rlm migrate   # alembic upgrade head
uv run fleet-rlm serve     # uvicorn on 127.0.0.1:8000
```

`serve` loads `./.env` into the environment (variables already set win), removes `DAYTONA_V2_API_URL` if present, offers an interactive update check (`FLEET_NO_UPDATE_CHECK=1` disables it), and starts the app. `make dev-backend` does the equivalent from a checkout with `--reload`.

## Shared deployment configuration

- Serve over HTTPS behind a reverse proxy that preserves the public host and scheme. Set Uvicorn `--forwarded-allow-ips` to trusted ingress peers and keep `--timeout-graceful-shutdown 15`.
- Set `FLEET_SHARED_DEPLOYMENT=true`, `FLEET_API_BEARER_TOKEN` (workspace access), and a distinct `FLEET_PROVIDER_ADMIN_TOKEN` (provider administration). Startup validation rejects missing or equal tokens; ChatGPT plan mode is rejected in shared deployments.
- Set `FLEET_CREDENTIALS_ENCRYPTION_KEY` identically on every worker and back it up with the database; provider keys are encrypted with Fernet. Changing a passphrase requires re-entering stored keys.
- Tune worker capacity with `FLEET_MAX_CONCURRENT_TURNS_PER_WORKER` (default 16) and review Daytona limits against expected concurrent cold sessions.
- Keep health probes (`/healthz`, `/readyz`) on internal ingress where possible; they are unauthenticated.

## Sandbox image rollout

Build the image from a committed revision using `make daytona-image-context` or the Daytona CLI (see `docs/runbooks/operating-fleet-rlm.md#build-and-roll-out-the-sandbox-image`):

```bash
revision=$(git rev-parse HEAD)
context=$(mktemp -d)/fleet-daytona-context.tar
make daytona-image-context REV="$revision" OUT="$context"
printf '%s\n' '{"cpu_arch":"amd64"}' | daytona image build "fleet-rlm-$(git rev-parse --short=12 "$revision")" \
  --region "$FLEET_DAYTONA_REGION" --dockerfile backend/snapshot/Dockerfile \
  --context "$context" --file - --yes
```

Set the ready `img_…` ID as `FLEET_DAYTONA_IMAGE` in staging, verify a fresh session, then promote backend and image together. After upgrading the backend, `serve` asks to rebuild when the configured image name comes from another version. Existing workspaces age out under `FLEET_DAYTONA_IDLE_TIMEOUT_MINUTES` and `FLEET_DAYTONA_MAX_LIFETIME_MINUTES`.

To refresh sandbox dependencies, edit `backend/snapshot/requirements.in` and compile a hashed Linux amd64 Python 3.13 lock; the image disables pip and sets `UV_SYSTEM_PYTHON=1` so sandbox code installs packages with `uv pip install`.

## Database migrations and schema compatibility

The backend verifies the database head on startup (`store.check_schema_revision`) and refuses to serve on mismatch. During a rolling upgrade, route RLM admission, promotion, and rollback to upgraded workers together. Migrations are additive where possible; the historical cutover `0004_daytona_v2_cutover` cleared sandbox bindings and file manifests when moving to Daytona v2 and object storage (see [Migration context](background--migration-context)).

Project publication migrations `0016`–`0019` require draining workers before migrating and confirming the schema with `uv run alembic current`. A rollback requires restarting all workers on a schema-compatible build, retaining tables and the bucket, and never downgrading across saved project data.

Operator maintenance commands cover asynchronous cleanup:

- `fleet-rlm resume-session-deletes --limit 20` finishes sessions marked `deleting` after provider failures.
- `fleet-rlm cleanup-project-files --limit 20` deletes abandoned project transfer objects (four-minute transfer deadline, five-minute reservation lease, one-hour receipt eligibility).
- `fleet-rlm import-installed-skills` imports legacy `.installed` Skill files once after migration `0015_installed_skills`.

## Release pipeline (CircleCI)

- `.circleci/config.yml`: `path-filtering/filter` setup job that detects changed paths.
- `.circleci/continue-config.yml`: PR/main checks (`backend-check`, `backend-py314`, `frontend-check`), path-filtered branch workflows, and the `neon-smoke` workflow on `main` push/manual triggers using the `neon-ci` context (dedicated Neon project; provision disposable branch, migrate, test, delete).
- `.circleci/deploy.yml`: PyPI release. Verifies the commit is `main` at the requested SHA and the version is unpublished (`pypi_release.py preflight`), builds and twine-checks distributions, writes `SHA256SUMS`, runs `.circleci/smoke-wheel.sh` against the built wheel, publishes with twine as a CircleCI Smart Deployment, and runs a canary that downloads the public wheel, checks digests, and smoke-tests it. `pypi_release.py alert` reports canary failures.
- `.circleci/smoke-wheel.sh` verifies package imports, bundled Skills and aliases, eval datasets (including the challenge split shape), Alembic config access, and API app import in a fresh venv. CI also runs it for pull-request wheels.

## Rollback and staging gates

Readiness checks before promoting a backend/image pair are in `docs/daytona-v2-migration.md`: SDK 2.15.0 sandbox readiness, deletion idempotency, workspace replacement with matching bytes, SSE/trace ownership, multi-worker contention, and clean session deletion. Roll back to the last verified compatible backend and image when startup or deletion gates fail. Record run IDs, trace IDs, image, region, and evidence location in the release record.

## Related pages

- [Configuration](reference--configuration)
- [Security](security)
- [Persistence](systems--persistence)
- [Sandboxes](systems--sandboxes)
- [Migration context](background--migration-context)
- [Tooling](how-to-contribute--tooling)
