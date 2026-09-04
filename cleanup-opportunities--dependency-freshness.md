# Dependency freshness

State of the dependency pins in `pyproject.toml` and
`tools/fleet-tui/package.json` as of 2026-09-04. Most pins are deliberate
policy. The complete current inventory is in
[Dependencies](reference--dependencies).

## Python runtime dependencies (`pyproject.toml`)

| Dependency | Constraint | State |
| --- | --- | --- |
| `dspy` | `==3.3.1` | Exact certified release; `assert_dspy_version()` rejects every other version |
| `fastapi[standard]` | `==0.141.1` | Exact pin, documented as latest PyPI release (Jul 29 2026) for reproducible installs; bump deliberately after validating the test suite |
| `daytona` | `==0.207.0` | Exact pin for the sandbox SDK boundary |
| `mlflow` | `>=3.15,<4` | Major-line pin for MLflow 3 tracing with DSPy autolog |
| `pydantic` / `pydantic-settings` | `>=2.13.4,<3` / `>=2.14.2,<3` | Current major; no action |
| `sqlalchemy[asyncio]` | `>=2.0.51,<3` | Current major; no action |
| `httpx` | `>=0.28,<1` | Direct dependency used by provider and broker transport |
| Requires-Python | `>=3.11,<3.14` | Matches the supported 3.11/3.12/3.13 matrix |

## CVE floor overrides (`[tool.uv] override-dependencies`)

The resolver applies patched floors to selected transitive packages. The
current overrides include:

- `aiohttp>=3.14.3`, `idna>=3.16` (encode() bypass advisory),
  `mako>=1.3.12` (TemplateLookup traversal), `python-dotenv>=1.2.2`,
  `gitpython>=3.1.50` (config_writer newline injection),
  `starlette>=1.3.1` (form-limit DoS, URL hostname parsing),
  `urllib3>=2.7.0` (redirect header leak, streaming decompression).
- `litellm>=1.87.0`: litellm is only DSPy's transitive dependency (fleet-rlm
  `litellm>=1.87.0`: LiteLLM is only a DSPy transitive dependency and Fleet
  does not import it from application code.
## TUI dependencies (`tools/fleet-tui/package.json`)

| Dependency | Version | State |
| --- | --- | --- |
| `@earendil-works/pi-tui` | 0.84.2 (exact) | Sole renderer; exact pin matches the terminal client contract |
| `highlight.js` | 10.7.3 | Older major lineage (11.x exists upstream); candidate for a planned bump |
| `vitest` | 4.1.10 | Current |
| `@biomejs/biome` | 2.5.8 | Current |
| `typescript` | 5.9.3, `tsx` 4.23.1, `openapi-typescript` 7.13.0 | Current |
| Node engine | `>=22.19.0`, pnpm 11.15.1 | Matches documented requirements |

The one clear freshness item on the TUI side is `highlight.js@10.7.3`;
everything else is at or near current releases.

Related: [Reference: dependencies](reference--dependencies) for the
complete declared list without the cleanup lens.
