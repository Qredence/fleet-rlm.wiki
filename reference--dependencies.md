# Dependency reference

Active contributors: Zachary BENSALEM

Fleet has one distributable Python package, a maintained pi-tui client, and
script-only optional lanes. The runtime dependency contract is declared in
`pyproject.toml` and resolved
by `uv.lock`.

## Runtime dependencies

| Dependency | Role | Boundary |
| --- | --- | --- |
| `dspy>=3.3,<3.4` | Native `dspy.RLM`, signatures, adapters, Tools, LM contexts | Application uses the pinned public DSPy contract; private protocol knowledge is isolated under `rlm/` |
| `daytona==0.202.0` | Sandboxes, Volumes, interpreters, provider lifecycle | SDK imports are confined to `src/fleet_rlm/daytona/` |
| `sqlalchemy[asyncio]` | Async ORM, transactions, locks, portable JSON/UUID mapping | Repositories own sessions and transactions |
| `alembic` | Live schema evolution and head compatibility | `migrations/` owns production schema |
| `aiosqlite` / `asyncpg` / `psycopg` | SQLite tests and PostgreSQL/Lakebase connectivity | Database URL normalization selects async drivers |
| `fastapi` / `uvicorn` / `httpx2` | ASGI service, HTTP API, test/client transport | Routes translate HTTP; domain services remain provider-neutral |
| `pydantic` / `pydantic-settings` | Typed settings and public/domain DTO validation | `SecretStr` protects resolved credentials |
| `python-dotenv` | Policy-declared `.env` values and explicit live scripts | Always loaded with `override=False` |
| `mlflow>=3.15,<4` | Optional DSPy autologging and engineering traces | Fail-soft; sanitized before export |
| `tomlkit` | Comment-preserving loopback policy edits | Non-secret policy only |
| `urllib3` | Bounded public URL source fetching | Host URL safety boundary |
| `pyyaml` | Bundled Skill/resource formats where declared | Loaded through Skill/resource boundaries |

`litellm` may be installed transitively by DSPy and is constrained by the uv
override policy, but Fleet application code must not import it directly.

## Development and optional extras

| Extra/group | Contents | Use |
| --- | --- | --- |
| `dev` | Ruff, ty, pytest, pytest-asyncio, coverage, timeout, xdist, pre-commit | Local quality and test lanes |
| `server` | Binary psycopg and Uvicorn standard extras | Deployment convenience |
| `benchmark` | `databricks-agents` | Databricks/UC dataset and quality tooling |
| `optimize` | `gepa` | Trusted-host signature optimization only |

The `gepa` dependency is deliberately overridden to a pinned Git commit because
the optimizer lane uses the omni API not present in DSPy's declared `gepa`
release. It is not imported by the product Turn path.

## Frontend/client dependencies

`tools/fleet-tui/` is a
separate TypeScript client using pi-tui. Its generated HTTP types come from
`make api-sync`; its stream parser validates the backend's AI SDK UI v1
contract. The old web frontend is not maintained.

## Dependency boundaries

| Boundary | Rule |
| --- | --- |
| Daytona | No Daytona SDK imports outside `src/fleet_rlm/daytona/` |
| DSPy | No direct provider-shaped calls or `litellm` in application code |
| Persistence | No route-created engines/repositories; Alembic owns live schema |
| MLflow | No product dependence on trace availability |
| Optimization | No Fleet API route; no automatic candidate promotion |
| Generated contracts | OpenAPI/TUI types are regenerated, never hand-edited |

## Source map

| Concern | Full path |
| --- | --- |
| Declared package dependencies | `pyproject.toml` |
| Resolved versions | `uv.lock` |
| Daytona import boundary | `src/fleet_rlm/daytona/` |
| DSPy contract adapters | `src/fleet_rlm/rlm/dspy_contract.py` |
| Optimization dependency lane | `scripts/optimize/` |
| TUI package | `tools/fleet-tui/package.json` |

See [Patterns and conventions](how-to-contribute--patterns-and-conventions),
[Configuration](reference--configuration), and [Optimization](systems--optimization).
