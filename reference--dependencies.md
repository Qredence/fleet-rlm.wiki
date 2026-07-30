# Dependencies

This page lists the pinned dependency set for the Python backend (`pyproject.toml`) and the terminal client (`tools/fleet-tui/package.json`), plus the external services they assume. Pin policy: `==` exact pins only where a release is deliberately validated; `>=,<` floors elsewhere; `tool.uv.override-dependencies` forces CVE-patched floors for vulnerable transitive pins.

## Pin policy

Only two packages are pinned exactly:

| Package | Pin | Reason |
| --- | --- | --- |
| `dspy` | `==3.3.0b1` | Pre-release that adds `SandboxSerializable` (#9411); the runtime relies on private RLM internals, so the version is exact. |
| `fastapi[standard]` | `==0.139.0` | Latest PyPI release (July 1, 2026); bumped deliberately only after validating against the runtime and test suite. |

Python requirement: `>=3.11,<3.14`.

## Core dependencies

| Package | Spec | Purpose |
| --- | --- | --- |
| `dspy` | `==3.3.0b1` | Native `dspy.RLM` recursive runtime, LM boundary, Deno/Pyodide interpreter |
| `daytona` | `==0.200.0` | Sandbox, Snapshot, and Volume execution provider |
| `fastapi[standard]` | `==0.139.0` | HTTP API surface |
| `uvicorn` | `>=0.47.0,<1` | ASGI server |
| `alembic` | `>=1.18.5,<2` | Schema migrations, sole owner of live DDL |
| `asyncpg` | `>=0.31.0,<1` | PostgreSQL async driver |
| `psycopg` | `>=3.3.4,<4` | PostgreSQL driver for DDL utilities |
| `aiosqlite` | `>=0.20.0` | SQLite async driver for local persistence |
| `sqlalchemy[asyncio]` | `>=2.0.51,<3` | ORM rows and engine |
| `pydantic` | `>=2.13.4,<3` | DTOs and strict settings models |
| `pydantic-settings` | `>=2.14.2,<3` | Settings plumbing |
| `python-dotenv` | `>=1.2.2` | `.env` loading; process exports win |
| `pyyaml` | `>=6.0.3,<7` | YAML assets (bundled skills) |
| `tomli` | `>=2.4.1; python_version < "3.11"` | TOML reader fallback (inert at 3.11+) |
| `tomlkit` | `>=0.13,<1` | Round-trip TOML edits for the loopback settings API |
| `httpx` | `>=0.28,<1` | Pooled HTTP for the Daytona tool broker poll/fulfill loop; declared direct because `http_broker` imports it |
| `httpx2` | `>=2.5.0` | Async HTTP client line used by the runtime |
| `mlflow` | `>=3.14,<4` | MLflow 3 tracing: DSPy autolog plus Databricks tracking backend |

`litellm` is not a direct dependency; it arrives only transitively through DSPy, and application code must not import it (LLM providers are reached through `dspy.LM`).

## CVE override floors

`tool.uv.override-dependencies` keeps the resolver on patched release families where upstream metadata (mainly LiteLLM 1.83.x pins) would select vulnerable versions:

| Package | Floor | Rationale |
| --- | --- | --- |
| `litellm` | `>=1.87.0` | DSPy 3.2.x pins `litellm<=1.82.6`; `>=1.83.7` resolves 7 CVEs and the stable `completion()` path is unaffected |
| `aiohttp` | `>=3.13.4` | Keep resolver on patched aiohttp |
| `idna` | `>=3.16` | `idna.encode()` bypass advisory |
| `mako` | `>=1.3.12` | `TemplateLookup` traversal with Windows backslash URIs in <=1.3.11 |
| `gitpython` | `>=3.1.50` | `config_writer()` newline injection in <=3.1.49 |
| `starlette` | `>=1.3.1` | Form-limit DoS and request URL hostname parsing advisories |
| `urllib3` | `>=2.7.0` | Redirect header leak and streaming decompression issues |
| `python-dotenv` | `>=1.2.2` | Mirrored floor from the direct dependency list |

## Optional extras

| Extra | Packages | Purpose |
| --- | --- | --- |
| `dev` | `pre-commit>=4.6.0`, `pytest>=9.1.1`, `pytest-asyncio>=1.3.0`, `pytest-cov>=7.1,<8`, `pytest-timeout>=2.4.0`, `pytest-xdist>=3.5.0`, `ruff>=0.15.20`, `ty>=0.0.57` | Lint, typecheck, and test lanes; mirrored in `[dependency-groups].dev` for uv |
| `server` | `psycopg[binary]>=3.3.4,<4`, `uvicorn[standard]>=0.47.0,<1` | Production serving with binary PostgreSQL driver |
| `benchmark` | `datasets>=5.0.0`, `jsonlines>=4.0.0`, `litellm>=1.88.1`, `python-dateutil>=2.9.0.post0`, `tiktoken>=0.13.0`, `transformers>=5.14.1` | Oolong benchmark harness |

## TUI dependencies

From `tools/fleet-tui/package.json` (Node `>=22.19.0`, ESM, private package):

| Package | Version | Purpose |
| --- | --- | --- |
| `@earendil-works/pi-tui` | `0.82.0` | Terminal UI framework (only maintained client surface) |
| `ai` | `7.0.37` | AI SDK UI message/chunk types for the SSE stream |
| `highlight.js` | `10.7.3` | Code highlighting in the timeline |
| `@biomejs/biome` (dev) | `2.5.5` | Format and lint |
| `@types/node` (dev) | `22.20.1` | Node typings |
| `openapi-typescript` (dev) | `7.13.0` | Generates `tools/fleet-tui/src/generated/openapi.ts` via `make api-sync` |
| `tsx` (dev) | `4.23.1` | TypeScript runner for the client entry point |
| `typescript` (dev) | `5.9.3` | Typecheck |
| `vitest` (dev) | `4.1.10` | Test runner |

## External services

| Service | Used for | Configuration |
| --- | --- | --- |
| Daytona platform | Sandboxes, Snapshots, Workspace Volumes | `[defaults.daytona]` in `config/fleet.toml`; key from `FLEET_DAYTONA_API_KEY` |
| Databricks AI Gateway | Root/Sub model serving for Daytona profiles | `base_url_env = FLEET_DATABRICKS_AI_GATEWAY_BASE_URL`, `DATABRICKS_TOKEN` |
| Databricks MLflow (local or managed) | Fail-soft tracing | per-profile `mlflow` table; local `http://127.0.0.1:5001` or managed `tracking_uri = "databricks"` |
| PostgreSQL (Lakebase) or SQLite | Durable persistence | URL from `FLEET_DATABASE_URL` at Alembic head |
| Deno runtime | Local DSPy default interpreter backend | Deno executable on `PATH` for the `deno` profile |
| Node and pnpm | Terminal client toolchain | Node `>=22.19.0`, pnpm for `tools/fleet-tui` |

## Related pages

- [Configuration reference](reference--configuration)
- [Deployment](deployment)
- [Getting started](overview--getting-started)
