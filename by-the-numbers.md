# By the numbers

Data collected on 2026-10-20 at commit `26e199728`.

## Size

Fleet RLM Lite is a Python-only codebase. The table below counts staged files at
the commit above.

| Measure | Count |
| --- | --- |
| Source `.py` files under `src/fleet_rlm/` | 46 |
| Source Python lines | 14,238 |
| Test files under `tests/` | 41 |
| Test Python lines | 11,337 |
| Tracked `.py` files | 92 |
| Tracked files, all types | 152 |
| Tracked markdown files | 33 |

The test-to-code ratio is 11,337 / 14,238 = 0.80:1. There are no TypeScript,
JavaScript, or other language sources left in the tracked tree after the Lite
refactor ([background/refactor-to-lite.md](background--refactor-to-lite)).

```mermaid
xychart-beta horizontal
    title "Python lines by area"
    x-axis ["tests", "root modules", "tui", "optimize", "sandbox", "api", "engine", "store"]
    y-axis "Lines" 0 --> 12000
    bar [11337, 3635, 2759, 2672, 2106, 1130, 1055, 881]
```

"root modules" means the 12 `.py` files directly under `src/fleet_rlm/`.

### Largest source files

| Lines | File |
| ---: | --- |
| 1,281 | `src/fleet_rlm/tui/app.py` |
| 1,126 | `src/fleet_rlm/sandbox/manager.py` |
| 876 | `src/fleet_rlm/store/db.py` |
| 833 | `src/fleet_rlm/tui/render.py` |
| 787 | `src/fleet_rlm/config.py` |
| 748 | `src/fleet_rlm/optimize/scorers.py` |
| 644 | `src/fleet_rlm/tui/commands.py` |
| 510 | `src/fleet_rlm/optimize/gepa.py` |

Three of the eight largest source files are in `src/fleet_rlm/tui/`. The largest
tracked file overall is a test: `tests/optimize/test_scorers.py` at 878 lines.

### Per-directory counts

| Directory | `.py` files | Lines | Average file |
| --- | ---: | ---: | ---: |
| `src/fleet_rlm/tui/` | 4 | 2,759 | 690 |
| `src/fleet_rlm/optimize/` | 8 | 2,672 | 334 |
| `src/fleet_rlm/sandbox/` | 6 | 2,106 | 351 |
| `src/fleet_rlm/api/` | 9 | 1,130 | 126 |
| `src/fleet_rlm/engine/` | 5 | 1,055 | 211 |
| `src/fleet_rlm/store/` | 2 | 881 | 441 |
| `src/fleet_rlm/` (root modules) | 12 | 3,635 | 303 |
| `tests/` | 41 | 11,337 | 277 |

The `api/` average is low because routes and schemas are split into small
modules. `tests/` carries the most absolute lines but each file is smaller than
the source average for `tui/`, `sandbox/`, `store/`, and root modules.

## Activity

2,834 commits reachable from `HEAD`, of which 289 are merges (10.2%).

| Month | Commits |
| --- | ---: |
| 2026-02 | 466 |
| 2026-03 | 557 |
| 2026-04 | 564 |
| 2026-05 | 80 |
| 2026-06 | 220 |
| 2026-07 | 345 |
| 2026-08 | 248 |
| 2026-09 | 203 |
| 2026-10 | 151 |
| **Total** | **2,834** |

October is a partial month: the snapshot is taken on 2026-10-20. The three
spring months account for 1,587 commits, 56% of all history.

### Churn hotspots, last 90 days

The raw top of `git log --since="90 days ago" --name-only` is dominated by files
that no longer exist. `src/fleet_rlm/daytona/interpreter.py` (71 touches) and
`docs/how-to-guides/dspy-integration.md` (60 touches) were edited heavily right
before the Lite refactor deleted them. Counting churn over deleted paths would
say nothing about the current codebase.

Filtering to paths that still exist gives the following surviving hotspots:

| Touches | Path |
| ---: | --- |
| 62 | `docs/reference/configuration.md` |
| 62 | `ARCHITECTURE.md` |
| 61 | `config/fleet.toml` |
| 59 | `pyproject.toml` |
| 52 | `uv.lock` |
| 48 | `openapi.yaml` |
| 45 | `docs/SUMMARY.md` |
| 45 | `AGENTS.md` |
| 42 | `docs/index.md` |
| 41 | `README.md` |
| 39 | `CHANGELOG.md` |
| 36 | `Makefile` |
| 36 | `.circleci/config.yml` |
| 33 | `src/fleet_rlm/config.py` |

Configuration and its documentation changed most. That matches a refactor that
moved settings to a TOML schema and rewrote the server, since the config file
and `ARCHITECTURE.md` had to follow every boundary change.

## Bot-attributed commits

GitHub bot accounts and automation identities are visible in the author field.
Counts below are for `HEAD` history (2,834 commits):

| Identity | Commits |
| --- | ---: |
| copilot-swe-agent[bot] | 158 |
| dependabot[bot] | 20 |
| coderabbitai[bot] | 10 |
| circleci-app[bot] | 9 |
| anthropic-code-agent[bot] | 5 |
| openai-code-agent[bot] | 1 |
| **Total** | **203** |

That is 7.2% of commits. `git shortlog -sne --all` reports larger counts
because it walks every ref, including abandoned branches: 159 for
copilot-swe-agent, 29 for dependabot, 15 for coderabbitai, 14 for posthog-eu,
10 for circleci-app, and 5 for anthropic-code-agent over 3,321 all-ref commits.
posthog-eu does not appear on `main` at all.

The caveat matters: inline AI tools commit under ordinary-looking names. In this
history `Cursor Agent`, `Amp`, `T3 Code`, `VS Code`, `Droid`, and `Test User`
each appear as authors. Those commits are not in the bot column above, and a
tool that edits without committing leaves no author trace whatsoever. The 7.2%
figure is a floor for tool-assisted work, not a measurement of it.

On the human side, Zachary Bensalem appears under several identities
(`Zachary BENSALEM`, `Zachary Bensalem`, `Zochory`, `Qredence`) and is the only
regular human committer. No contributor ranking is given here by design.

## Complexity

Average file size by directory is in the per-directory table above. The largest
files are listed above; `src/fleet_rlm/tui/app.py` at 1,281 lines and
`src/fleet_rlm/sandbox/manager.py` at 1,126 lines are the two files over a
thousand lines, and both are candidates for future splitting.

Top-level `def` and `class` counts, from `rg -c '^(def |class )'`:

| Module | Top-level definitions |
| --- | ---: |
| `src/fleet_rlm/optimize/` | 95 |
| `src/fleet_rlm/api/` | 66 |
| `src/fleet_rlm/tui/` | 55 |
| `src/fleet_rlm/sandbox/` | 30 |
| `src/fleet_rlm/engine/` | 18 |
| `src/fleet_rlm/store/` | 5 |

Among root modules, `src/fleet_rlm/release_checks.py` has 15, `src/fleet_rlm/skills.py`
12, and `src/fleet_rlm/launcher.py` 10. `store/db.py` has few top-level symbols
because almost all of its 876 lines are SQL strings and methods on one class.

Import depth was not computed for this page. Measuring the longest chain
mechanically would need a graph over resolved imports, including the DSPy and
Daytona packages, and that analysis was not run. Treat any statement about
import depth elsewhere as unverified.

## Related

- [overview/index.md](overview)
- [overview/architecture.md](overview--architecture)
- [background/refactor-to-lite.md](background--refactor-to-lite)
- [how-to-contribute/testing.md](how-to-contribute--testing)
