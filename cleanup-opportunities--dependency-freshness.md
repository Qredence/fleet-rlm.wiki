# Dependency freshness

State of the dependency pins in `pyproject.toml` and
`tools/fleet-tui/package.json` as of 2026-08-17. Most pins are deliberate
policy with the rationale recorded inline; the genuinely stale items are the
three unpatched advisories at the end.

## Python runtime dependencies (`pyproject.toml`)

| Dependency | Constraint | State |
| --- | --- | --- |
| `dspy` | `>=3.3.0,<3.4` | Intentional minor pin; `assert_dspy_version()` accepts 3.3.x patches and rejects other minors because the runtime relies on the documented RLM interface plus a private interpreter-injection seam |
| `fastapi[standard]` | `==0.141.1` | Exact pin, documented as latest PyPI release (Jul 29 2026) for reproducible installs; bump deliberately after validating the test suite |
| `daytona` | `==0.202.0` | Exact pin for the sandbox SDK boundary |
| `mlflow` | `>=3.15,<4` | Major-line pin for MLflow 3 tracing with DSPy autolog |
| `pydantic` / `pydantic-settings` | `>=2.13.4,<3` / `>=2.14.2,<3` | Current major; no action |
| `sqlalchemy[asyncio]` | `>=2.0.51,<3` | Current major; no action |
| `httpx2` | `>=2.5.0` | Direct dependency; plus `httpx>=0.28,<1` declared direct because `http_broker.py` imports the transitively installed client |
| Requires-Python | `>=3.11,<3.14` | Matches the supported 3.11/3.12/3.13 matrix |

## CVE floor overrides (`[tool.uv] override-dependencies`)

LiteLLM 1.83.x metadata pins older vulnerable releases, so the resolver is
forced onto patched floors until upstream relaxes its constraints. Each floor
carries an inline reason:

- `aiohttp>=3.13.4`, `idna>=3.16` (encode() bypass advisory),
  `mako>=1.3.12` (TemplateLookup traversal), `python-dotenv>=1.2.2`,
  `gitpython>=3.1.50` (config_writer newline injection),
  `starlette>=1.3.1` (form-limit DoS, URL hostname parsing),
  `urllib3>=2.7.0` (redirect header leak, streaming decompression).
- `litellm>=1.87.0`: litellm is only DSPy's transitive dependency (fleet-rlm
  never imports it); DSPy 3.2.x pinned `litellm<=1.82.6` but `>=1.83.7` is
  required to resolve 7 CVEs, and DSPy's completion path is unaffected by the
  bump.

## gepa git-commit pin

`gepa` is overridden to commit `0310bb7b...` of `gepa-ai/gepa` instead of the
`gepa[dspy]==0.1.1` the DSPy 3.3.0 lock declares. Rationale recorded in
`pyproject.toml`: the optimizer lane needs the omni API
(`optimize_best_of` / `gepa.oa` engines), which exists only on gepa's main
branch, and Fleet's Turn path never invokes `dspy.GEPA`, so the coexistence
is validated by `make check`. Cleanup action: revisit when the DSPy
`gepa[dspy]` constraint moves or a PyPI release ships the omni API.

## Unpatched advisories (`Makefile check-security`)

Three `pip-audit` ignores are tracked but not yet fixable; the matching TODO
comments are inventoried on [TODOs and FIXMEs](cleanup-opportunities--todos-and-fixmes):

- GHSA-5239-wwwm-4pmq / CVE-2026-4539 (Pygments, needs upstream release)
- CVE-2026-3219 (pip 26.0.1 pulled by the `uvx pip-audit` runtime itself)
- CVE-2025-69872 (diskcache, transitive via DSPy)

## TUI dependencies (`tools/fleet-tui/package.json`)

| Dependency | Version | State |
| --- | --- | --- |
| `@earendil-works/pi-tui` | 0.84.0 (exact) | Sole renderer; exact pin matches the FRAME/CHUNK protocol expectations |
| `highlight.js` | 10.7.3 | Older major lineage (11.x exists upstream); candidate for a planned bump |
| `vitest` | 4.1.10 | Current |
| `@biomejs/biome` | 2.5.8 | Current |
| `typescript` | 5.9.3, `tsx` 4.23.1, `openapi-typescript` 7.13.0 | Current |
| Node engine | `>=22.19.0`, pnpm 10.33.2 | Matches documented requirements |

The one clear freshness item on the TUI side is `highlight.js@10.7.3`;
everything else is at or near current releases.

Related: [Reference: dependencies](reference--dependencies) for the
complete declared list without the cleanup lens.
