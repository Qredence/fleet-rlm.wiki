# Dependencies

Every dependency pin in `pyproject.toml` and
`tools/fleet-tui/package.json` as shipped, plus the security-driven
`[tool.uv]` override policy. Version bounds are quoted verbatim. For upgrade
debt and stale pins, see
[cleanup-opportunities/dependency-freshness](cleanup-opportunities--dependency-freshness).

## Python runtime dependencies (20)

Project `fleet-rlm` 0.7.1, `requires-python = ">=3.11,<3.14"`.

### DSPy / LLM

| Package | Bound | Why notable |
|---|---|---|
| `dspy` | `>=3.3.0,<3.4` | Only LLM access path; native `dspy.RLM` contract. `assert_dspy_version()` accepts 3.3.x patches and rejects other minors |
| `packaging` | `>=24,<27` | Version parsing for the DSPy pin check |
| `mlflow` | `>=3.15,<4` | MLflow 3 tracing: DSPy autolog plus Databricks tracking backend |

### Sandboxed execution

| Package | Bound | Why notable |
|---|---|---|
| `daytona` | `==0.202.0` | Exact pin; SDK imports confined to `src/fleet_rlm/daytona/` |
| `httpx` | `>=0.28,<1` | Pooled client for the Daytona tool broker poll/fulfill loop; transitive via the SDK but declared direct |
| `httpx2` | `>=2.5.0` | Additional HTTP client used by the web layer |

### Web

| Package | Bound | Why notable |
|---|---|---|
| `fastapi[standard]` | `==0.141.1` | Exact pin (latest PyPI release as of Jul 2026) for reproducible installs; bumps are deliberate |
| `uvicorn` | `>=0.47.0,<1` | ASGI server for `serve-api` and `fleet web` |
| `urllib3` | `>=2.7,<3` | Host-side public URL tools: validated addresses, bounded streaming, no ambient proxy config |

### Persistence

| Package | Bound | Why notable |
|---|---|---|
| `sqlalchemy[asyncio]` | `>=2.0.51,<3` | ORM + async engine for all durable tables |
| `alembic` | `>=1.18.5,<2` | Sole schema-evolution path |
| `asyncpg` | `>=0.31.0,<1` | PostgreSQL driver (Lakebase) |
| `psycopg` | `>=3.3.4,<4` | Sync Postgres driver for Alembic/CLI paths |
| `aiosqlite` | `>=0.20.0` | Local SQLite dev/test driver |
| `pydantic` | `>=2.13.4,<3` | API schemas and the durable `AssistantPart` union |
| `pydantic-settings` | `>=2.14.2,<3` | Settings plumbing |
| `python-dotenv` | `>=1.2.2` | `.env` fallback for named policy references |
| `pyyaml` | `>=6.0.3,<7` | YAML parsing (skills, runbooks) |

### Observability and misc

| Package | Bound | Why notable |
|---|---|---|
| `posthog` | `>=7.39.1,<8` | Policy-controlled product analytics; absent token disables silently |
| `tomlkit` | `>=0.13,<1` | Comment-preserving roundtrip for the loopback policy editor |

## [tool.uv] override-dependencies (9)

Resolution-time floors and pins that exist because transitive metadata is
unsafe or missing features. The seven advisory-driven floors plus LiteLLM and
the gepa git pin:

| Override | Bound / pin | Rationale |
|---|---|---|
| `aiohttp` | `>=3.13.4` | LiteLLM 1.83.x pins older vulnerable releases; force patched floor |
| `idna` | `>=3.16` | `idna.encode()` bypass advisory |
| `mako` | `>=1.3.12` | `<=1.3.11` TemplateLookup traversal via Windows backslash URIs |
| `python-dotenv` | `>=1.2.2` | Patched floor (kept in overrides and direct deps) |
| `gitpython` | `>=3.1.50` | `<=3.1.49` `config_writer()` newline injection |
| `starlette` | `>=1.3.1` | Form-limit DoS and request URL hostname parsing advisories |
| `litellm` | `>=1.87.0` | Policy mechanism only: installed transitively via DSPy (3.2.x line pins `<=1.82.6` but `>=1.83.7` resolves 7 CVEs); `>=1.87.0` chosen. Fleet never imports litellm from `src/`; LLM access goes through `dspy.LM` |
| `urllib3` | `>=2.7.0` | Redirect header leak and streaming decompression issues in `<2.7.0` |
| `gepa` | `git+https://github.com/gepa-ai/gepa@0310bb7b...` | The dspy 3.3.0 lock declares `gepa[dspy]==0.1.1`, but the optimizer lane needs the omni API (`optimize_best_of` / `gepa.oa` engines), which exists only on gepa's main branch as of 2026-08. The Turn path never invokes `dspy.GEPA`; coexistence is validated by `make check`. Revisit when the DSPy constraint moves or a PyPI release ships the omni API |

## Extras

`[project.optional-dependencies]` and the mirrored `[dependency-groups]`
(except where noted):

| Extra | Packages | Purpose |
|---|---|---|
| `dev` | `pre-commit>=4.6.0`, `pytest>=9.1.1`, `pytest-asyncio>=1.3.0`, `pytest-cov>=7.1,<8`, `pytest-timeout>=2.4.0`, `pytest-xdist>=3.5.0`, `ruff>=0.16.3`, `ty>=0.0.71` | Lint, typecheck, and the fast test lane (xdist capped at 2 workers) |
| `server` | `psycopg[binary]>=3.3.4,<4`, `uvicorn[standard]>=0.47.0,<1` | Production serving footprint |
| `benchmark` | `databricks-agents>=1.5` | Prime Oolong benchmark lane |
| `optimize` | `gepa>=0.1.1` | Offline signature optimization; resolved to the git commit above via the override |

## TUI dependencies

`tools/fleet-tui/package.json` (`@qredence/fleet-tui` 0.1.0, private, Node
>= 22.19, pnpm 10.33.2): 2 runtime, 6 dev.

| Package | Version | Role |
|---|---|---|
| `@earendil-works/pi-tui` | `0.84.0` (runtime) | Only renderer; alternate-screen ScrollView, editor, theming |
| `highlight.js` | `10.7.3` (runtime) | Syntax highlighting for code/output cards |
| `typescript` | `5.9.3` (dev) | Language and `tsc --noEmit` typecheck |
| `tsx` | `4.23.1` (dev) | Direct TypeScript execution for the CLI and benches |
| `vitest` | `4.1.10` (dev) | Unit test runner |
| `@biomejs/biome` | `2.5.8` (dev) | Format + lint |
| `openapi-typescript` | `7.13.0` (dev) | Generates `src/generated/openapi.ts` from `openapi.yaml` via `make api-sync` |
| `@types/node` | `22.20.1` (dev) | Node typing |

Related: [applications/fleet-tui](applications--fleet-tui) for the
client architecture and the generated-artifact rules.
