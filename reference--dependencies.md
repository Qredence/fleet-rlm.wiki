# Dependencies

Fleet RLM Lite is Python-only. `pyproject.toml` declares the constraints; `uv.lock` records the
resolved versions for macOS and Linux.

Active contributors: Zachary Bensalem

## Runtime dependencies (17)

| Package | Constraint | Role |
| --- | --- | --- |
| `dspy[typesafe]` | `>=3.4.1,<3.5` | RLM, Flex, GEPA, signatures, LM facade |
| `daytona` | `==0.224.0` | Sandbox execution and Volume API |
| `mlflow` | `==3.17.1` | Tracing, scorers, evaluation, Unity Catalog storage |
| `databricks-sdk` | `>=0.153.0,<1` | Model discovery and workspace authentication |
| `psycopg[binary]` | `>=3.3.6,<4` | PostgreSQL driver |
| `psycopg-pool` | `>=3.2.6,<4` | Connection pooling |
| `fastapi[standard]` | `==0.142.2` | HTTP API and SSE |
| `python-multipart` | `>=0.0.12` | File upload forms |
| `uvicorn[standard]` | `>=0.54.0,<1` | ASGI server |
| `pydantic` | `>=2.13.5,<3` | Request/response and evidence models |
| `pydantic-settings` | `>=2.15.0,<3` | Typed settings loading |
| `python-dotenv` | `>=1.2.3` | `.env` loading |
| `pyyaml` | `>=6.0.3,<7` | Skill frontmatter and config parsing |
| `httpx` | `>=0.28.1,<1` | Client HTTP calls, including test transport |
| `rich` | `>=13.9.0` | Terminal rendering and fallback TUI |
| `prompt-toolkit` | `>=3.0.50,<4` | Prompt input and completion |
| `textual` | `>=8.2.8` | Fullscreen TUI |

DSpy, Daytona, and MLflow are pinned tightly because Fleet depends on version-sensitive internals.
`src/fleet_rlm/dspy_support.py` isolates those internals and contract tests must be revalidated before
changing the DSPy range.

## Development group

`[dependency-groups].dev` (PEP 735): `pytest>=9.1`, `pytest-asyncio>=1.4`, `ruff>=0.17.1`,
`ty>=0.0.89`, `pre-commit>=4.7.0`, `pip-audit>=2.10.1,<3`, `twine>=7.0.0,<8`, `coverage>=7.6,<8`.
There is deliberately no published `dev` extra; local workflows run `uv sync --dev`.

## Resolution constraints

- `[tool.uv].environments` covers `sys_platform == 'darwin'` and `sys_platform == 'linux'`. Windows
  is intentionally not covered by the lock.
- `override-dependencies` pins security floors for transitive packages. Each exists because an older
  release carries an advisory or metadata problem:

| Override | Reason |
| --- | --- |
| `aiohttp>=3.14.4` | LiteLLM 1.83.x pins older vulnerable releases |
| `cryptography>=50.0.0` | Older 44–49 line exposes a PKCS#7 Bleichenbacher oracle |
| `idna>=3.16` | `idna.encode()` bypass advisory |
| `mako>=1.3.12` | TemplateLookup traversal with Windows backslash URIs |
| `gitpython>=3.1.58` | Unsafe git option forwarding and path access |
| `starlette>=1.3.1` | Form-limit DoS and request URL hostname parsing advisories |
| `litellm>=1.87.0` | CVE remediation family; litellm is a DSPy transitive dependency only |
| `urllib3>=2.7.0` | Redirect header leak and streaming decompression issues |
| `multidict>=6.9.1,<7` | Memory leak in attacker-controlled item-view operations |
| `werkzeug>=3.1.9` | Windows path traversal in `safe_join` |
| `sqlparse>=0.6.0` | Parsing DoS and code-generation flaws |

`src/` never imports litellm. The override is the policy mechanism, not a direct dependency.

## Packaging

- Name `fleet-rlm`, version `0.8.0`, license MIT, Python `>=3.11,<3.14`.
- Build backend hatchling. The wheel packages `src/fleet_rlm`; the sdist includes `src`, `tests`,
  `config`, `docs`, `scripts`, `openapi.yaml`, and `CHANGELOG.md`.
- Console scripts: `fleet` and `fleet-rlm`, both pointing at `fleet_rlm.cli:main`.

## Audit

`make check-security` exports the locked dependency set and runs `pip-audit`. The only suppression is
`PYSEC-2026-2447` for transitive `diskcache==5.6.3`, which has no fixed upstream release and requires
write access to its cache directory. Remove the suppression when DSPy drops the package or a fixed
release ships.

## Related

- [Tooling](how-to-contribute--tooling)
- [Configuration](reference--configuration)
- [Cleanup opportunities](cleanup-opportunities)
