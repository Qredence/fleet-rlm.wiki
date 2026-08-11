# Getting started

Fleet RLM development uses a locked Python environment for the backend and a
separate pnpm workspace for the pi-tui client. The selected profile in
`config/fleet.toml` controls provider endpoints, credentials, Daytona policy,
RLM limits, and MLflow behavior. Runtime startup does not infer a profile from
ambient selector variables.

## Prerequisites

- Python 3.11, 3.12, or 3.13
- `uv`
- Node 22.19 or newer
- pnpm
- Daytona and provider credentials for live execution
- A database URL for durable PostgreSQL deployments

The Python package and its version pins live in `pyproject.toml`. The client
package and its package-manager pin live in `tools/fleet-tui/package.json` and
`tools/fleet-tui/pnpm-lock.yaml`.

## Install

```bash
uv sync --all-extras --dev
pnpm --dir tools/fleet-tui install --frozen-lockfile
```

For ordinary local work, copy `.env.example` to a local `.env` and populate
only the variables named by the selected TOML policy. Process environment
values take precedence over `.env` values. Never commit `.env` or paste
credentials into Turn requests.

## Select a profile

Set `[config] default_profile` in `config/fleet.toml`, then restart Fleet. The
current profiles are `daytona`, `daytona-recursive`, `daytona-managed`,
`daytona-bench`, and `daytona-bench-40`. The [configuration reference](reference--configuration)
describes the required environment names and the [profiles and
policy](features--profiles-and-policy) page explains the restart-only
settings editor.

The interactive profiles use OpenCode Go. Managed and benchmark profiles use
the Databricks AI Gateway. The `daytona-recursive` profile enables the bounded
native child RLM; the normal `daytona` profile does not.

## Initialize the database

Live schema ownership belongs to Alembic. Initialize or upgrade an explicitly
configured database before starting the service:

```bash
uv run python scripts/db_init.py
uv run alembic check
```

The local deterministic test composition may use an ephemeral SQLite database.
Production startup does not call SQLAlchemy `create_all`.

## Run the backend

Backend-only commands:

```bash
uv run fleet web
uv run fleet-rlm serve-api --port 8000
```

The ASGI app is exported from `src/fleet_rlm/main.py`. A local health and
contract check can inspect the generated API:

```bash
curl -fsS http://127.0.0.1:8000/openapi.json >/dev/null
```

Use the disposable Daytona probe before diagnosing provider or mount setup:

```bash
uv run fleet doctor daytona
```

The probe is an explicit operator action and does not change the selected
policy or persist a production Run.

## Run the terminal client

The supervised path starts the backend and pi-tui together:

```bash
uv run fleet cli
```

The client can also run against an existing backend:

```bash
pnpm --dir tools/fleet-tui start -- --api-url http://127.0.0.1:8000
```

To resume a durable Session, pass its UUID:

```bash
uv run fleet cli -- --session <session-uuid>
```

The TUI renders the live and reload projections in native terminal scrollback.
It does not capture the mouse or maintain a separate transcript viewport. See
[Fleet TUI](applications--fleet-tui).

## Validate changes

Start with focused checks:

```bash
uv run pytest tests/unit/backend/path_to_test.py -q
uv run ruff check path/to/changed.py
uv run ty check src/fleet_rlm
```

The repository gate is:

```bash
make check
```

It covers Ruff, `ty`, non-live tests, coverage, OpenAPI/TUI generated
contracts, pi-tui checks, import boundaries, and documentation/harness
checks. Release and security lanes are separate:

```bash
make check-security
make check-release
make build-release
git diff --check
```

See [testing](how-to-contribute--testing) for lane selection and
[tooling](how-to-contribute--tooling) for the generated-file commands.
