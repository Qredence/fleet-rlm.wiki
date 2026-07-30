# Dependency freshness

How fleet-rlm pins its dependencies: three exact runtime pins with documented rationale, eight uv override floors that exist only to clear CVEs, and one heavy optional extra. All evidence is in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/pyproject.toml`.

## Exact pins

| Dependency | Pin | Why |
| --- | --- | --- |
| dspy | `==3.3.0b1` | Pre-release. Adds `SandboxSerializable` (#9411) used for native RLM large-input handling; the runtime relies on private RLM internals. See [pitfalls](background--pitfalls). |
| fastapi | `==0.139.0` | Inline comment: pinned to the latest PyPI release (Jul 1 2026) for reproducible installs; bump deliberately after validating against the runtime and test suite. |
| daytona | `==0.200.0` | Sandboxed execution provider, pinned exact alongside the other two runtime contracts. |

Everything else uses ordinary ranges (`pydantic>=2.13.4,<3`, `sqlalchemy[asyncio]>=2.0.51,<3`, and so on).

## The dspy pin watchdog

`.github/workflows/check-dspy-pin.yml` runs as a CI guard against the pre-release pin drifting. `3.3.0b1` is a beta, so an unconstrained resolver or a careless `uv lock --upgrade` could move it; the workflow fails fast instead of letting private-API breakage reach `main`. This is the same reasoning documented for the RLM contract modules in [design decisions](background--design-decisions).

## CVE override floors

`[tool.uv] override-dependencies` in `pyproject.toml` forces patched floors the resolver would otherwise miss because upstream packages pin vulnerable releases:

| Override | Advisory being avoided (per inline comments) |
| --- | --- |
| `aiohttp>=3.13.4` | LiteLLM 1.83.x pins older vulnerable releases |
| `idna>=3.16` | `idna.encode()` bypass advisory |
| `mako>=1.3.12` | TemplateLookup traversal with Windows backslash URIs in Mako <=1.3.11 |
| `python-dotenv>=1.2.2` | (grouped with the CVE floors) |
| `gitpython>=3.1.50` | `config_writer()` newline injection in <=3.1.49 |
| `starlette>=1.3.1` | Form-limit DoS and request URL hostname parsing advisories |
| `litellm>=1.87.0` | DSPy 3.2.x pins `litellm<=1.82.6`, but `>=1.83.7` resolves 7 CVEs; fleet-rlm never imports litellm from `src/`, so the override is pure policy |
| `urllib3>=2.7.0` | Redirect header leak and streaming decompression issues |

When upstream relaxes its metadata (the litellm comment is explicit about this), the override can be dropped. That is the main freshness task here: periodically check whether each floor is still needed.

## The unusual one: httpx2

`"httpx2>=2.5.0"` appears in `[project].dependencies` without an explanatory comment, sitting next to `httpx>=0.28,<1` (declared direct because `daytona/http_broker.py` imports it, and transitively present via the Daytona SDK). Two HTTP client packages with near-identical names is worth a look: confirm `httpx2` is actually imported in maintained code, and document its role or drop it.

## Heavy optional extras

The `benchmark` extra pulls `datasets>=5.0.0`, `tiktoken>=0.13.0`, `litellm>=1.88.1`, and `transformers>=5.14.1` — a large ML install for a script-only workflow. Keep it opt-in (it already is: `uv sync --all-extras --dev` is documented for local development, but nothing in the API path requires it). The `dev` extra mirrors `[dependency-groups].dev` and the comment asks to keep the two lists in sync; the `ty` floor already shows drift (`>=0.0.57` in the extra vs `>=0.0.50` in the group), so a sync pass is a live cleanup candidate.

## Related

- [Pitfalls](background--pitfalls) for what a careless bump breaks
- [Complexity hotspots](cleanup-opportunities--complexity-hotspots) for the module-side scan
- [Cleanup opportunities](cleanup-opportunities) for the section overview
