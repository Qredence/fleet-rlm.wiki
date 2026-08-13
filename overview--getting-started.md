# Getting started
Active contributors: Zachary BENSALEM

Fleet RLM runs as a local FastAPI backend supervised by the `fleet` CLI, with the pi-tui terminal as the development client. This page covers prerequisites, install, configuration, run, and validation.

## Prerequisites

- Python 3.11–3.13 (project pins `>=3.11,<3.14`; CI validates 3.11, 3.12, 3.13)
- [uv](https://docs.astral.sh/uv/) for dependency management
- Node.js >= 22.19 and pnpm (for the TUI workspace)
- A Daytona account/API key and an LLM provider key (BYOK) for live execution
- Docker is not required; Daytona sandboxes run remotely

## Install

```bash
uv sync --all-extras --dev
```

Then install the TUI workspace dependencies once:

```bash
corepack enable
corepack prepare pnpm@10.33.2 --activate
pnpm --dir tools/fleet-tui install --frozen-lockfile
```

## Configure

Runtime policy lives in `config/fleet.toml`. The committed default is `default_profile = "daytona-recursive"`. Each profile references environment variables for secrets; set them in your local `.env` (the repo ships `.env.example`):

```bash
export FLEET_DATABASE_URL='postgresql+asyncpg://...'
export FLEET_DAYTONA_API_KEY='...'
export FLEET_OPENCODE_GO_API_KEY='...'
export FLEET_OPENCODE_GO_BASE_URL='https://<gateway>/v1'
```

Select another profile by editing `config/fleet.toml` (`[config] default_profile`) or with the TUI `/profiles` command, then restart Fleet. A profile mismatch fails before runtime services start.

## Initialize the database

Alembic owns the live schema; startup never applies migrations automatically. For an explicit disposable/live database:

```bash
uv run alembic upgrade head
uv run alembic check
```

Or use the explicit initializer script: `uv run python scripts/db_init.py`.

## Run

```bash
# supervised backend + pi-tui (requires a selected Daytona profile)
uv run fleet cli

# backend only
uv run fleet web
uv run fleet-rlm serve-api --port 8000

# opt-in disposable provider/mount probe before diagnosing a Turn
uv run fleet doctor daytona
```

`fleet cli` waits for backend readiness, writes backend output under `.fleet_rlm/logs/`, and stops the backend when pi-tui exits. Forward terminal arguments after `--`, for example `uv run fleet cli -- --session <uuid>`.

The TUI requires Node 22.19+ and pnpm; it owns no model, provider key, or sandbox.

## Validate

```bash
make check                 # primary repo quality gate
make check-security        # pip-audit + bandit
make build-release         # build + verify the backend-only distribution
make check-release         # release metadata/hygiene checks
git diff --check
```

Individual lanes:

```bash
make lint                  # ruff check
make format-check          # ruff format --check
make typecheck             # ty check src/fleet_rlm
make test                  # non-live/non-benchmark tests
make api-check             # OpenAPI + generated TUI types current
make tui-check             # TUI format/lint/typecheck/tests
```

Credentialed live promotion also requires a passing receipt tied to the exact candidate SHA:

```bash
FLEET_LIVE=1 uv run python scripts/live_daytona_verify.py \
  --output .scratch/release-ready-mvp/assets/daytona-mvp-proof.json
```

See [How to contribute](how-to-contribute) and [Testing](how-to-contribute--testing) for the full workflow, and [Configuration](reference--configuration) for the policy reference.
