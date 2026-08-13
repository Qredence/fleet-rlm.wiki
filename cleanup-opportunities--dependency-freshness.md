# Dependency freshness
Active contributors: Zachary BENSALEM


This page records every deliberate pin and security floor in `fleet-rlm`. Pins live in `pyproject.toml` (`[project].dependencies` and `[tool.uv] override-dependencies`); resolved versions are read from `uv.lock`; the audit ignores live in the `check-security` target of `Makefile` and are duplicated in `.github/workflows/release.yml`. Exact pins get a reason because reproducible installs matter on this codebase, and each override exists to close a specific advisory.

## Exact pins

| Package | Pin | Resolved (`uv.lock`) | Reason | Revisit when |
|---------|-----|----------------------|--------|--------------|
| `fastapi` | `==0.141.1` | 0.141.1 | Exact pin to the latest PyPI release (Jul 29 2026) for reproducible installs. | A newer release is validated against the runtime and test suite; bump deliberately. |
| `daytona` | `==0.202.0` | 0.202.0 | Exact pin on the sandbox SDK. | A validated newer SDK is tested against the runtime. |
| `dspy` | `>=3.3.0,<3.4` | 3.3.0 | Locks the 3.3 line; `assert_dspy_version()` rejects other minors and the runtime relies on the documented RLM interface. | DSPy relaxes its `gepa[dspy]` constraint or ships new RLM features worth adopting. |
| `httpx2` | `>=2.5.0` | 2.9.1 | Fork floor for the pooled broker HTTP client. | A higher floor is required. |

## Security overrides (`[tool.uv] override-dependencies`)

| Package | Floor | Resolved | Reason |
|---------|-------|----------|--------|
| `litellm` | `>=1.87.0` | 1.88.1 | DSPy 3.2.x pins `litellm<=1.82.6`; `>=1.83.7` is required to close 7 CVEs. It is a transitive-only dependency here (never imported from `src/`), and DSPy's stable `completion()` path is unaffected by the 1.82 to 1.83 bump. |
| `gepa` | git commit `0310bb7b4952d4695718f9f557e450fd6781301e` | 0.1.4 (from that source) | The optimizer lane needs the omni API (`optimize_best_of` / `gepa.oa` engines), which only exists on the gepa main branch as of 2026-08. The Turn path never invokes `dspy.GEPA`; coexistence is validated by `make check`. |
| `aiohttp` | `>=3.13.4` | 3.14.1 | LiteLLM 1.83.x pinned older vulnerable releases. |
| `idna` | `>=3.16` | 3.18 | `idna.encode()` bypass advisory. |
| `mako` | `>=1.3.12` | 1.3.12 | Mako `<=1.3.11` allows `TemplateLookup` traversal with Windows backslash URIs. |
| `gitpython` | `>=3.1.50` | 3.1.55 | `config_writer()` newline injection. |
| `starlette` | `>=1.3.1` | 1.3.1 | Form-limit DoS and request URL hostname parsing advisories. |
| `urllib3` | `>=2.7.0` | 2.7.0 | Redirect header leak and streaming decompression issues. |

## pip-audit ignores (`make check-security`)

`uvx pip-audit` runs with three `--ignore-vuln` flags. Each is documented with a `TODO` comment in `Makefile` (lines 169-173) and `.github/workflows/release.yml` (lines 70-74) stating exactly when to remove it.

| Advisory | Target | Removal condition | Status |
|----------|--------|-------------------|--------|
| `GHSA-5239-wwwm-4pmq` (also `CVE-2026-4539`) | Pygments | Pygments ships a patched release. Resolved `uv.lock` Pygments is 2.20.0. | Open; tracked as TODO |
| `CVE-2026-3219` | pip 26.0.1 | The `uvx pip-audit` runtime stops pulling pip 26.0.1. | Open; tracked as TODO |
| `CVE-2025-69872` | DiskCache | Upstream ships a patched release or DSPy drops the transitive dependency. | Open; tracked as TODO |

## When to revisit the whole set

The recurring pattern is that upstream metadata is behind real fixes: LiteLLM and the `gepa` omni API force overrides that the DSPy lock does not yet reflect, and the three audit ignores depend on releases that had not shipped at the time of writing. Revisit after each upstream release that touches DSPy, LiteLLM, Pygments, pip, or DiskCache. `make check-security` and `make check-deps` (`uvx deptry .`) are the commands that surface drift. See [Configuration](systems--configuration) for how profile policy and these overrides interact, and [Optimization](systems--optimization) for why the gepa omni API is pinned.
