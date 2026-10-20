# Getting started

Fleet RLM Lite runs on Python 3.11–3.13 with [uv](https://docs.astral.sh/uv/). It needs PostgreSQL,
Daytona credentials, and an authorized Databricks model gateway to do real work; tests and linting
need none of these.

## Prerequisites

| Requirement | Why | Configuration |
| --- | --- | --- |
| Python 3.11–3.13 and uv | Language and package manager | `requires-python = ">=3.11,<3.14"` in `pyproject.toml` |
| Existing PostgreSQL database | Sessions, turns, memories, replay snapshots | `FLEET_DATABASE_URL` |
| Daytona organization, Volume, snapshot | Sandbox execution and workspace storage | `FLEET_DAYTONA_API_KEY`, `FLEET_DAYTONA_ORG_ID`, `FLEET_DAYTONA_VOLUME_ID`, `FLEET_DAYTONA_SNAPSHOT` |
| Databricks Unity Gateway model service | Model inference | `DATABRICKS_TOKEN`, plus `DATABRICKS_HOST` or `FLEET_LLM_BASE_URL` |
| Optional TypeSafe Jev backend | Skill relevance preselector | `FLEET_TYPESAFE_API_KEY` |

DSpy runtime model IDs use `openai/<service-id>` through the native `lm15` engine. The gateway URL
must be HTTPS; Fleet does not fall back to LiteLLM. Example model IDs in `config/fleet.toml` do not
guarantee availability in your workspace.

## Install

```bash
git clone https://github.com/Qredence/fleet-rlm.git
cd fleet-rlm
uv sync --dev
cp .env.example .env
${EDITOR:-vi} .env
```

Fleet creates its tables in the existing database at startup. Never commit `.env` or credentials.

## Configure

Non-secret defaults live in `config/fleet.toml` (schema 4). Precedence is: built-in defaults, TOML,
`.env`, process environment, then explicit overrides. Credentials and the PostgreSQL DSN are
environment-only. Persisted per-Session mode and model selections override process settings for that
Session.

`FLEET_CONFIG` selects another TOML file through the process environment only. The loader rejects
legacy or unknown keys rather than silently accepting inactive settings. See
[Configuration](reference--configuration) for every field.

MLflow has two profiles:

- `[mlflow.local]` — Fleet manages a local tracking server under `.fleet/mlflow` when you run `fleet cli`.
- `[mlflow.databricks]` — managed MLflow with Unity Catalog trace storage.

## Run

```bash
uv run fleet cli --session research-1
```

The client starts the API server on the configured loopback port (default 8000), logs it to
`.fleet/logs/server.log`, and stops the services it owns when you exit. If a compatible server is
already running on that port, the client connects and leaves it running. `--url` connects to a
specific server without starting one.

Other entry points:

```bash
uv run fleet serve                  # API server only
uv run fleet --help                 # list commands
uv run fleet cli databricks         # managed MLflow instead of local
```

## First workflow

For a CSV with `region` and `revenue` columns:

```text
/attach ./sales.csv
/context files/sales.csv
Calculate revenue by region and save artifacts/revenue_by_region.csv.
/artifacts
/get artifacts/revenue_by_region.csv ./revenue_by_region.csv
/trace
```

Inspect the answer and artifact before relying on them. Tab completion works for commands and
supported arguments; `/help` lists everything.

## Common commands

| Workflow | Commands |
| --- | --- |
| Workspace and artifacts | `/attach`, `/files`, `/tree`, `/cat`, `/stat`, `/put`, `/get`, `/rm`, `/artifacts` |
| Context and execution | `/context <path>`, `/context clear`, `/mode` |
| Models and configuration | `/models`, `/model root`, `/model sub`, `/config`, `/settings` |
| Sessions and memory | `/sessions`, `/history`, `/memory [query]`, `/turn [turn-id]` |
| Skills | `/skills`, `/skills push`, `/skills pull` |
| Traces and optimization | `/trace`, `/replay on|off`, `/optimize` |

Full details are in the [CLI reference](reference--cli).

## Develop and validate

| Command | Purpose |
| --- | --- |
| `make install-dev` | Install runtime and development dependencies |
| `make serve` | Start the FastAPI server |
| `make test` | Run the non-live test suite |
| `make lint` | Ruff lint |
| `make format-check` | Ruff format check without rewriting |
| `make typecheck` | `ty check` on `src/` |
| `make check-docs` | Validate local documentation links |
| `make api-check` | Check the generated OpenAPI contract |
| `make check` | Full non-live gate: tests, lint, format, types, docs, API, build |

`make check` must not require Daytona, model provider, or production credentials. Live Daytona,
database, model, and evaluation runs require explicit authorization and real resources. See
[Testing](how-to-contribute--testing) and [Development workflow](how-to-contribute--development-workflow).

## Troubleshooting first runs

- **Server won't start**: check `.fleet/logs/server.log`. Tracking initialization failure aborts API
  startup by design.
- **Port already in use**: a healthy server is reused only when its MLflow backend, tracking URI,
  experiments, and trace location match; otherwise stop it or change `FLEET_PORT`.
- **Turn fails with a sandbox error**: verify Daytona API key, org ID, Volume ID, and snapshot.
  See [Debugging](how-to-contribute--debugging).
- **Model discovery is empty**: discovery uses the Databricks model-services API and requires
  catalog/schema permissions; an empty list is reported as empty, not fabricated.

## Related

- [Architecture](overview--architecture) — how the pieces fit
- [Glossary](overview--glossary) — vocabulary used throughout this wiki
- [Fleet CLI](reference--cli) — every command and flag
