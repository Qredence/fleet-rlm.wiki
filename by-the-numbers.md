# By the numbers

Data collected on 2026-09-04 from the checked-out `origin/main` snapshot.
Line counts are raw `wc -l` totals, including blank lines, comments, and
generated files.

## Size

### Lines by area

| Area | Language | Lines | Files |
| --- | --- | ---: | ---: |
| `src/` | Python | 57,600 | 165 |
| `tests/` | Python | 74,268 | 276 |
| `scripts/` | Python | 10,601 | 33 |
| `migrations/` | Python | 551 | 5 |
| `tools/fleet-tui/src/` | TypeScript | 19,641 | 76 |
| `docs/` | Markdown | 2,871 | 26 |
| TOML files | Configuration | 566 | 4 |

```mermaid
xychart-beta horizontal
    title "Lines of code by area"
    x-axis ["src", "tests", "scripts", "TUI", "migrations", "docs"]
    y-axis "Lines" 0 --> 74268
    bar [57600, 74268, 10601, 19641, 551, 2871]
```

The backend and test suite total 131,868 Python lines. The TUI adds 19,641
TypeScript lines. The checked-in `droid-wiki/` directory is intentionally not
included in these repository-source counts.

### Backend subsystems

The subsystem rows include Python files below each top-level package directory.
The eight top-level package files contribute another 805 lines.

| Module | Lines | Files | Average |
| --- | ---: | ---: | ---: |
| `daytona` | 12,598 | 20 | 629 |
| `rlm` | 11,177 | 8 | 1,397 |
| `workspace` | 7,764 | 8 | 970 |
| `chat` | 3,888 | 13 | 299 |
| `api` | 3,106 | 21 | 148 |
| `persistence` | 2,975 | 15 | 198 |
| `runtime` | 2,713 | 9 | 301 |
| `optimization` | 2,255 | 9 | 251 |
| `config` | 2,099 | 4 | 525 |
| `composition` | 1,637 | 4 | 409 |
| `sessions` | 1,613 | 9 | 179 |
| `observability` | 1,526 | 6 | 254 |
| `skills` | 1,176 | 11 | 107 |
| `artifacts` | 878 | 8 | 110 |
| `cli` | 702 | 4 | 176 |
| `attachments` | 688 | 8 | 86 |

`daytona` is the largest provider-facing package. `rlm` is smaller by file
count but contains the largest average modules because its native execution,
event, recursion, and Session-runtime contracts are intentionally concentrated.

## Activity

The history contains 2,486 commits from 2026-02-06 through 2026-09-04.

### Commits per month

| Month | Commits |
| --- | ---: |
| 2026-02 | 466 |
| 2026-03 | 557 |
| 2026-04 | 564 |
| 2026-05 | 80 |
| 2026-06 | 220 |
| 2026-07 | 345 |
| 2026-08 | 248 |
| 2026-09 (through 09-04) | 6 |

### Commits per week

The following twelve bins cover 2026-W25 through 2026-W36.

| Week | Commits |
| --- | ---: |
| 2026-W25 | 23 |
| 2026-W26 | 123 |
| 2026-W27 | 71 |
| 2026-W28 | 128 |
| 2026-W29 | 55 |
| 2026-W30 | 58 |
| 2026-W31 | 64 |
| 2026-W32 | 84 |
| 2026-W33 | 105 |
| 2026-W34 | 20 |
| 2026-W35 | 31 |
| 2026-W36 | 9 |

### Most-changed paths in the last 90 days

Counts use existing paths from `git log origin/main --since=2026-06-06`.

| Changes | Path |
| ---: | --- |
| 65 | `pyproject.toml` |
| 63 | `AGENTS.md` |
| 55 | `uv.lock` |
| 50 | `openapi.yaml` |
| 44 | `docs/how-to-guides/dspy-integration.md` |
| 38 | `README.md` |
| 37 | `scripts/README.md` |
| 36 | `tests/live/backend/test_fleet_rlm_daytona_mvp.py` |
| 35 | `Makefile` |
| 34 | `tests/unit/backend/test_config.py` |
| 34 | `src/fleet_rlm/daytona/interpreter.py` |
| 31 | `src/fleet_rlm/persistence/repositories/turns.py` |

The busiest directory prefixes in the same window are `tests/unit/backend`
(902 changes), `tools/fleet-tui/src` (319), `tests/contracts/backend` (246),
`src/fleet_rlm/daytona` (160), `scripts` (156), and `src/fleet_rlm/api` (154).

## Bot-attributed commits

Using the repository's proxy rule, a commit is bot-attributed when its author
name ends in `[bot]` or its body contains a bot attribution. That produces
342 of 2,486 commits, or 13.8%.

Named bot authors account for 198 commits: `copilot-swe-agent[bot]` 158,
`dependabot[bot]` 20, `circleci-app[bot]` 9,
`anthropic-code-agent[bot]` 5, `coderabbitai[bot]` 5, and
`openai-code-agent[bot]` 1. The remaining matches are attribution trailers on
human-authored commits. The three maintainer name variants
(`Zachary BENSALEM`, `Zachary Bensalem`, and `Zochory`) account for 2,260
author-name commits.

## Complexity

### Largest source files

| Lines | Path |
| ---: | --- |
| 2,833 | `src/fleet_rlm/rlm/session_runtime.py` |
| 2,791 | `src/fleet_rlm/workspace/storage.py` |
| 2,273 | `src/fleet_rlm/workspace/memory.py` |
| 2,228 | `tools/fleet-tui/src/generated/openapi.ts` (generated) |
| 2,046 | `src/fleet_rlm/daytona/session_manager.py` |
| 2,004 | `src/fleet_rlm/daytona/broker.py` |
| 1,944 | `src/fleet_rlm/rlm/runtime.py` |
| 1,851 | `src/fleet_rlm/runtime/daytona/run_environment.py` |
| 1,623 | `src/fleet_rlm/rlm/recursion.py` |
| 1,583 | `src/fleet_rlm/rlm/events.py` |
| 1,493 | `src/fleet_rlm/chat/turn_runtime.py` |
| 1,243 | `scripts/benchmarks/run_rlm_latency.py` |

The generated OpenAPI client is the largest TypeScript artifact. The largest
handwritten backend file is `session_runtime.py`, which combines Session
affinity, native RLM reuse, history checkpoints, and resource rotation.

### Test-to-code ratio

`tests/` contains 74,268 lines against 57,600 lines in `src/`, or about 1.29
test lines per backend line. Test files outnumber backend files 276 to 165.
The repository separates unit, contract, database, packaging, benchmark, and
explicit live lanes.

## Caveats

- Generated clients and raw fixtures are included in their area totals.
- Weekly and monthly bins use commit author dates from `origin/main`.
- Churn counts are path-occurrence counts, not lines changed.
- Bot attribution is a git-metadata proxy, not a measure of how much code an
  assistant wrote.

See [Complexity hotspots](cleanup-opportunities--complexity-hotspots) for
interpretation of the largest modules and [Lore](lore) for the timeline.
