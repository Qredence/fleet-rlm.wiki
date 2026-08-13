# Dependencies
Active contributors: Zachary BENSALEM


The Python backend dependencies are declared in `pyproject.toml`; the TypeScript pi-tui client dependencies are declared in `tools/fleet-tui/package.json`. This page lists the runtime dependency table with version constraints and purpose, the optional extras, the uv override-dependencies with reasons, the TUI dependency table, and the toolchain versions.

## Purpose

The project pins a specific, validated dependency set: DSPy 3.3.x for the native RLM contract, FastAPI 0.141.1 exactly, the Daytona SDK 0.202.0 exactly, and MLflow for tracing. uv overrides force patched floors on transitive packages to resolve CVEs and API gaps. Knowing the exact constraints and why they exist matters when bumping any package.

## Python runtime dependencies

Declared under `[project] dependencies` in `pyproject.toml`.

| Package | Version constraint | Purpose |
| --- | --- | --- |
| `dspy` | `>=3.3.0,<3.4` | Native RLM and SandboxSerializable contracts; `assert_dspy_version()` accepts 3.3.x patches only |
| `packaging` | `>=24,<27` | Version comparison and constraint helpers |
| `daytona` | `==0.202.0` | Sandboxed execution and interpreter leases |
| `aiosqlite` | `>=0.20.0` | Async SQLite driver for test/local persistence |
| `alembic` | `>=1.18.5,<2` | Live schema migrations |
| `asyncpg` | `>=0.31.0,<1` | PostgreSQL driver for live persistence |
| `psycopg` | `>=3.3.4,<4` | PostgreSQL binary support (server extra) |
| `pydantic` | `>=2.13.4,<3` | Typed settings, models, DTOs |
| `pydantic-settings` | `>=2.14.2,<3` | Settings model base |
| `python-dotenv` | `>=1.2.2` | Load the repository `.env` |
| `pyyaml` | `>=6.0.3,<7` | YAML parsing |
| `sqlalchemy[asyncio]` | `>=2.0.51,<3` | ORM and async sessions |
| `fastapi[standard]` | `==0.141.1` | Web API surface; pinned exactly for reproducible installs |
| `uvicorn` | `>=0.47.0,<1` | ASGI server |
| `httpx2` | `>=2.5.0` | HTTP client |
| `httpx` | `>=0.28,<1` | Pooled client for the Daytona tool broker poll/fulfill loop; transitive via the SDK |
| `urllib3` | `>=2.7,<3` | Host-side public URL Tools with pinned addresses and bounded responses |
| `mlflow` | `>=3.15,<4` | DSPy autolog and Databricks tracing backend |
| `tomlkit` | `>=0.13,<1` | Editable non-secret policy writes |

Note: `litellm` is not a direct dependency of fleet-rlm; it is installed only as DSPy's transitive dependency and is forced to a patched floor through a uv override.

## Optional extras

Declared under `[project.optional-dependencies]` and mirrored in `[dependency-groups]`.

| Extra | Packages | Purpose |
| --- | --- | --- |
| `dev` | `pre-commit>=4.6.0`, `pytest>=9.1.1`, `pytest-asyncio>=1.3.0`, `pytest-cov>=7.1,<8`, `pytest-timeout>=2.4.0`, `pytest-xdist>=3.5.0`, `ruff>=0.16.1`, `ty>=0.0.65` | Linting, type checking, and testing |
| `server` | `psycopg[binary]>=3.3.4,<4`, `uvicorn[standard]>=0.47.0,<1` | Production server deployment |
| `benchmark` | `databricks-agents>=1.5` | Benchmark runs |
| `optimize` | `gepa>=0.1.1` | Offline signature-optimization lane |

## uv overrides

Declared under `[tool.uv] override-dependencies` in `pyproject.toml`. These force patched floors on transitive packages.

| Package | Constraint | Reason |
| --- | --- | --- |
| `aiohttp` | `>=3.13.4` | LiteLLM 1.83.x pins older vulnerable releases; keep the resolver on patched floors |
| `idna` | `>=3.16` | `idna.encode()` bypass advisory; force a patched release family |
| `mako` | `>=1.3.12` | `mako <=1.3.11` allows TemplateLookup traversal with Windows backslash URIs |
| `python-dotenv` | `>=1.2.2` | Patched floor |
| `gitpython` | `>=3.1.50` | `gitpython <=3.1.49` allows `config_writer()` newline injection |
| `starlette` | `>=1.3.1` | Form-limit DoS and request URL hostname parsing advisories below 1.3.1 |
| `litellm` | `>=1.87.0` | DSPy 3.2.x pins `litellm<=1.82.6`; >=1.83.7 resolves 7 CVEs; fleet-rlm imports no litellm directly |
| `urllib3` | `>=2.7.0` | Redirect header leak and streaming decompression issues below 2.7.0 |
| `gepa` | git pin `0310bb7b4952d4695718f9f557e450fd6781301e` | The DSPy 3.3.0 lock declares `gepa[dspy]==0.1.1`, but the optimizer lane needs the omni API, available only on the gepa main branch as of 2026-08 |

## TUI dependencies

Declared in `tools/fleet-tui/package.json`. The TUI requires Node `>=22.19.0` and pnpm.

| Dependency | Version | Kind | Purpose |
| --- | --- | --- | --- |
| `@earendil-works/pi-tui` | `0.84.0` | runtime | pi-tui terminal UI library |
| `highlight.js` | `10.7.3` | runtime | Code syntax highlighting |
| `@biomejs/biome` | `2.5.5` | dev | Formatting and linting |
| `@types/node` | `22.20.1` | dev | Node type definitions |
| `openapi-typescript` | `7.13.0` | dev | Generates HTTP types from OpenAPI |
| `tsx` | `4.23.1` | dev | Run TypeScript directly |
| `typescript` | `5.9.3` | dev | Type checking |
| `vitest` | `4.1.10` | dev | Unit tests |

The package manager is `pnpm@10.33.2`. Generated types in `tools/fleet-tui/src/generated/` are produced by `make api-sync` and must not be hand-edited.

## Toolchain

| Tool | Version constraint / config |
| --- | --- |
| Python | `>=3.11,<3.14` (requires-python) |
| uv | Package manager; `uv sync --all-extras --dev` |
| ruff | `>=0.16.1`; `[tool.ruff]` line-length 120, target `py311` |
| ty | `>=0.0.65`; `[tool.ty.src]` excludes tests/scripts/notebooks and the remote workspace agent |
| pytest | `>=9.1.1`; `[tool.pytest.ini_options]` markers, 30s timeout, xunit1 junit family |
| pre-commit | `>=4.6.0` |
| biome | `2.5.5` (TUI) |
| vitest | `4.1.10` (TUI) |
| tsc | `5.9.3` (TUI) |
| pnpm | `10.33.2` (TUI) |
| Node | `>=22.19.0` (TUI) |

Coverage floor is 75% (`[tool.coverage.report] fail_under = 75`). Pytest markers are `unit`, `integration`, `contracts`, `db`, `e2e`, `benchmark`, `live_llm`, and `live_daytona`.

## Key source files

| File | Role |
| --- | --- |
| `pyproject.toml` | Python dependencies, extras, uv overrides, toolchain config. |
| `tools/fleet-tui/package.json` | TUI runtime and dev dependencies, scripts. |
| `tools/fleet-tui/src/generated/openapi.ts` | Generated HTTP types (do not hand-edit). |

See [Configuration system](systems--configuration) for how the toolchain validates policy, and [Glossary](overview--glossary) for terminology.
