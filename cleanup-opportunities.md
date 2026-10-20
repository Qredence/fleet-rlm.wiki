# Cleanup opportunities

An honest scan of maintenance debt at commit `26e199728`. The codebase is unusually clean on the
signals this section usually reports; the findings below are the real ones.

Active contributors: Zachary Bensalem

## Summary

| Signal | Finding |
| --- | --- |
| TODO / FIXME / HACK / XXX comments | None in `src/`, `tests/`, or `scripts/` |
| Dead legacy directories | None left under `src/fleet_rlm/`; the Lite refactor removed them |
| Suppressed dependency advisory | One: `PYSEC-2026-2447` for transitive `diskcache==5.6.3` |
| Largest source files | Three files above 800 lines, listed below |
| Unsupported runtime probe | Python 3.14 is a manual, informational CI probe |
| Deferred capability | ReAnchor reflection adapter is reported as skipped |

## Largest files

| File | Lines | Why it is large |
| --- | --- | --- |
| `src/fleet_rlm/tui/app.py` | 1,281 | Prompt loop, SSE stream reader, Textual layout, Turn cards, key bindings |
| `src/fleet_rlm/sandbox/manager.py` | 1,126 | Sandbox lifecycle, child allocation, budgets, file transfer, learned notes, cleanup |
| `src/fleet_rlm/store/db.py` | 876 | Every SQL statement, migrations, Turn commits |
| `src/fleet_rlm/tui/render.py` | 833 | Event-to-panel rendering and the Rich fallback |
| `src/fleet_rlm/config.py` | 787 | Typed settings, TOML loader, validation, model construction |
| `src/fleet_rlm/optimize/scorers.py` | 748 | MLflow scorers, judge suite, `fleet_metric`, evidence checks |

These are cohesive rather than abandoned: each maps to one subsystem boundary described in
[Systems](systems). Splitting them is a judgment call, not an obvious win. The TUI and
sandbox manager are the strongest candidates if they keep growing.

## Dependency freshness

The only suppressed advisory is `PYSEC-2026-2447` for `diskcache==5.6.3`, pulled in transitively by
DSPy. There is no fixed upstream release, and the advisory requires write access to the local cache
directory. The suppression is scoped in the `make check-security` target; remove it when DSPy stops
depending on the package or a fixed release appears.

`pyproject.toml` already pins security floors for transitive packages (aiohttp, cryptography, idna,
mako, gitpython, starlette, litellm, urllib3, multidict, werkzeug, sqlparse). See
[Dependencies](reference--dependencies).

## Deferred work recorded in docs, not comments

- **DSPy 3.5 upgrade.** The dependency is pinned `>=3.4.1,<3.5` with a comment to verify Flex helper
  imports before adopting 3.5. Native contract tests are the gate.
- **Python 3.14.** Manual probe only, because support is declared `>=3.11,<3.14`.
- **GitHub Actions retirement.** The quality workflow was retired after CircleCI took over; the
  migration notes remain in `CONTRIBUTING.md`.
- **ReAnchor.** Reported as skipped because no compatible calibration client exists.
- **Benchmark traces.** Benchmark-labeled traces are excluded from the curated optimization dataset
  by policy; the adapters in `src/fleet_rlm/optimize/benchmarks.py` remain for evaluation.

## What is not debt

`dist/`, `mlruns/`, `mlflow.db`, and `notebooks/` are local, gitignored working artifacts, not tracked
source. `__pycache__` directories are untracked bytecode. Neither belongs to the wiki or the build.

## Related

- [TODOs and FIXMEs](cleanup-opportunities--todos-and-fixmes)
- [Dependencies](reference--dependencies)
- [Tooling](how-to-contribute--tooling)
