# Deployment

Active contributors: Zachary Bensalem

Fleet deploys as one Python process plus its external dependencies. There are no
Docker, Compose, Kubernetes, or Helm manifests in this repository; deployment is
`uv build`, install the wheel, and run `fleet serve` (or let `fleet cli` manage
the server). Packaging and release automation live in `.circleci/config.yml`.

## Process model

There are two supported ways to run the server:

- `fleet cli` is the client-managed mode. `src/fleet_rlm/launcher.py` checks
  whether an API is already listening. A running API is reused only after
  `/health` reports the same MLflow destination. Otherwise the launcher starts a
  local MLflow server (local profile) and the API as child processes in their
  own process groups, waits for readiness, and stops them when the client exits.
  State and logs go under `.fleet/`.
- `fleet serve` runs the API directly with uvicorn. It is the standalone mode
  for a long-lived host. `--host` and `--port` override the settings defaults.

Both paths go through `session` and `api/app.py`; there is no separate
deployment build.

```mermaid
graph LR
    Client["TUI client<br/>fleet cli"] -->|HTTP + SSE| API["Fleet API<br/>fleet serve / uvicorn"]
    API --> Registry["SessionRuntimeRegistry"]
    Registry --> Sandbox["Daytona sandboxes<br/>root and children"]
    Registry --> Store["PostgreSQL<br/>sessions, turns, memories, replay"]
    Registry --> Volume["Daytona Volume<br/>workspace bytes"]
    API --> MLflow["MLflow tracking<br/>local server or Databricks"]
    API --> Gateway["Databricks Unity Gateway<br/>chat models"]
    Gateway --> Models["Provider models"]
    Launch["fleet cli launcher"] -.->|starts and stops| MLflow
    Launch -.->|starts and stops| API
```

## Network binding

The default bind is `127.0.0.1:8000` (`FLEET_HOST`, `FLEET_PORT`; `HOST` and
`PORT` are accepted aliases). `fleet serve` and `fleet cli` refuse a non-loopback
host unless `FLEET_ALLOW_NON_LOOPBACK_BIND=true`:

```text
non-loopback binding requires FLEET_ALLOW_NON_LOOPBACK_BIND=true
```

That setting changes bind validation only. It does not add authentication; see
[Security](security).

## Process environment

| Variable | Default | Effect |
| --- | --- | --- |
| `FLEET_CONFIG` | `config/fleet.toml` | Selects the TOML file; unknown tables or keys fail startup. |
| `FLEET_HOST`, `FLEET_PORT` | `127.0.0.1`, `8000` | Bind address for `fleet serve`; `--host` and `--port` override. |
| `FLEET_ALLOW_NON_LOOPBACK_BIND` | `false` | Allows a non-loopback bind. It is not authentication. |
| `FLEET_DATABASE_URL` | local `postgresql://` DSN | Runtime PostgreSQL connection. |
| `FLEET_DATABASE_MIGRATION_URL` | empty | Optional DDL DSN for startup migrations; must match the runtime host and database. |
| `FLEET_DAYTONA_API_KEY`, `FLEET_DAYTONA_ORG_ID`, `FLEET_DAYTONA_VOLUME_ID` | empty | Daytona credentials and target resources. |
| `FLEET_DAYTONA_SNAPSHOT` | `fleet-rlm-base` | Provider snapshot that supplies the sandbox base image. |
| `DATABRICKS_HOST`, `DATABRICKS_TOKEN` | empty | Databricks workspace and token for the Gateway and Databricks MLflow. |
| `FLEET_MLFLOW_LOCAL_PORT` | `5001` | Local MLflow port when the local profile is active. |
| `FLEET_MAX_ACTIVE_SESSIONS` | `64` | Upper bound on resident Session runtimes. |

Credentials are read from the environment or `.env` only; the TOML file cannot
set them.

## External dependencies

| Dependency | Required for | Configuration |
| --- | --- | --- |
| PostgreSQL | Sessions, Turns, memories, replay snapshots, runtime settings | `FLEET_DATABASE_URL`; optional `FLEET_DATABASE_MIGRATION_URL`; optional `FLEET_DATABASE_SCHEMA`; optional `FLEET_LAKEBASE_ENDPOINT` for OAuth-authenticated Lakebase. |
| Daytona | All Python execution and workspace storage | `FLEET_DAYTONA_API_KEY`, `FLEET_DAYTONA_ORG_ID`, `FLEET_DAYTONA_VOLUME_ID`, `FLEET_DAYTONA_SNAPSHOT` (default `fleet-rlm-base`), `DAYTONA_AUTO_STOP_MINUTES`. |
| Databricks Unity Gateway | Model discovery and inference | `DATABRICKS_HOST` and `DATABRICKS_TOKEN`. |
| MLflow | Tracing and evaluation | Local profile (default) or Databricks profile; experiment, catalog, schema, and table-prefix settings. |

Migration DSN separation is deliberate. When `FLEET_DATABASE_MIGRATION_URL` is
set and differs from the runtime DSN, a one-connection DDL pool is opened only
for startup migrations and closed before the app serves traffic. The two DSNs
must point at the same host, and OAuth Lakebase DSNs must use `sslmode=require`.

Daytona behavior depends on provider-side resources and policy: a valid key,
organization, volume, snapshot, and network access. Local tests and
documentation do not prove those resources exist or enforce a particular
isolation policy.

## Startup behavior

Settings are loaded once per process and cached (`get_settings` is
`lru_cache`d), so configuration is effectively frozen at startup. File edits
require a restart; `/sessions/{id}/config` reports
`file_changes_require_restart: true`. Precedence is defaults, TOML
(`config/fleet.toml`, schema 4), `.env`, environment, then explicit overrides.
Unknown TOML keys fail startup. Credentials are environment-only.

The API lifespan then:

1. Opens the Store. The runtime pool opens without waiting; the first cold
   Lakebase connect happens in the background.
2. Applies pending migrations under a transaction-scoped PostgreSQL advisory
   lock, creating the `fleet_lite_` tables if needed, then closes the migration
   pool.
3. Initializes MLflow tracing. This must succeed. A local target that is not
   reachable raises a startup error naming the tracking URI; any other
   initialization failure raises a sanitized error naming the mode and
   experiment.
4. Builds the `SessionRuntimeRegistry`.

A process that fails steps 1 to 3 exits instead of serving with a partial
runtime. Sessions, sandboxes, and Daytona Volumes are created lazily on first
use, so a successful health check does not mean the external provider is
configured correctly.

## Logs

- `fleet cli` writes child logs to `.fleet/logs/server.log` and
  `.fleet/logs/mlflow.log`. Managed processes are stopped with `SIGTERM` to
  their process group, then `SIGKILL` after a grace period.
- `fleet serve` is a foreground uvicorn process; its logs go to the terminal or
  whatever captures stdout/stderr.
- API warnings for translated failures log the exception type only, not the
  message, so provider and database text does not leak into responses. A failed
  Turn surfaces as an SSE error event with a request ID rather than server text.

See [Logging](how-to-monitor--logging) for event-level observability.

## Shutdown ordering

The lifespan's `finally` block closes resources in reverse order of use:

1. `SessionRuntimeRegistry.close()` stops every Session sandbox, then releases
   each advisory lease.
2. The Store closes the migration pool (already closed after startup) and then
   the runtime pool.
3. MLflow's async trace logging is flushed. The flush is wrapped in a suppression
   because uvicorn re-raises `SIGTERM` after graceful stop, which would
   otherwise skip MLflow's exit-time flush.

A Turn that is still running when the process stops is not resumed. Its durable
outcome is whatever was committed; an interrupted Turn remains recoverable
through its stored status, and code is never replayed.

## Build and release

Local build:

```bash
uv build
```

The wheel contains only `src/fleet_rlm`. The sdist includes `src`, `tests`,
`config`, `docs`, `scripts`, `openapi.yaml`, and `CHANGELOG.md`; Hatch always
adds `pyproject.toml`, the README, and license files. `.env`, editor, agent, and
CI configuration stay out.

`make build-release` refuses to overwrite an existing `dist/`, runs `uv build`,
verifies artifact contents, runs `twine check`, and writes a checksum manifest.
`make release-smoke` installs the built wheel in a clean environment and checks
the `fleet` entry point. `make check-release` validates the requested version,
Git SHA, and `main` branch before building.

CircleCI release flow (manual pipeline parameters `run_release`,
`release_version`, `release_sha`):

1. `release-preflight` validates version, source SHA, and branch.
2. `build-release` builds once and stores the distributions.
3. `publish-testpypi` publishes to TestPyPI with OIDC trusted publishing;
   `smoke-test-testpypi` downloads and installs from that index.
4. `publish-pypi` verifies `SHA256SUMS` and uploads to PyPI with the
   `PYPI_API_TOKEN` from the restricted `fleet-pypi-upload-token` context.
   CircleCI deployment tracking marks the release running or failed.
5. Validation and canary jobs run after publication: `release-validation` and
   `pypi-canary` (Smart Deployments webhook, external validation). A separate
   guarded recovery pipeline can rebuild an already-published source commit and
   rerun the canary without uploading.

`auto_rollback_on_failure` is `false` for the release and recovery plans. There
is no automated rollback job. Recovering a bad release is a manual decision
coordinated with the published commit; the recovery path verifies that the
source SHA is already published before rebuilding.

## Operating notes

- Run one API process per PostgreSQL database/schema unless you intend multiple
  workers. Session ownership is fenced by a PostgreSQL advisory lease, so a
  second worker cannot run the same Session concurrently, but each process has
  its own runtime cache and sandbox connections.
- `FLEET_TURN_TIMEOUT_SECONDS` bounds a whole Turn and is shared across the
  agent tree; there are no separate bridge or execution-read timeouts.
- `FLEET_MAX_UPLOAD_BYTES` controls attachment uploads, capped at 25 MB by the
  route.
- Keep credentials in the environment or a secret manager. `.env` is read when
  present and must never be committed.
- Back up PostgreSQL. Workspace bytes live on Daytona Volumes and are not in
  PostgreSQL; replay snapshots are in PostgreSQL only when capture is enabled.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/cli.py` | `serve`, loopback validation, uvicorn launch |
| `src/fleet_rlm/launcher.py` | Reuse checks, local MLflow/API child processes, readiness, stop |
| `src/fleet_rlm/api/app.py` | Lifespan, migration and tracing startup, shutdown order |
| `src/fleet_rlm/config.py` | Settings precedence, bind and DSN validation, MLflow target |
| `src/fleet_rlm/store/db.py` | Pool opening, migration lock, schema |
| `src/fleet_rlm/session.py` | Registry shutdown and lease release |
| `pyproject.toml` | Version, dependencies, wheel and sdist contents |
| `Makefile` | `build`, `build-release`, `release-smoke`, `check-release` |
| `.circleci/config.yml` | Build, TestPyPI/PyPI publish, release validation and recovery |
| `scripts/release_checks.py` | Artifact, manifest, and smoke verification |

## Related

- [HTTP API](api)
- [Security](security)
- [Getting started](overview--getting-started)
- [Architecture](overview--architecture)
- [CLI reference](reference--cli)
- [Configuration reference](reference--configuration)
- [Store schema and migrations](systems--store--schema-and-migrations)
- [Sandbox lifecycle and leases](systems--sandbox--lifecycle-and-leases)
