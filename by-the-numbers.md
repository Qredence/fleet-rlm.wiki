# By the numbers

*Data collected on 2026-07-30.*

fleet-rlm is a backend-first workspace with roughly 54,000 lines of Python and 10,000 lines of TypeScript across two packages: the backend in `src/fleet_rlm/` and the terminal client in `tools/fleet-tui/`. This page summarizes its size, activity, and structure from git history and line counts.

## Size

Line counts by language for tracked files:

```mermaid
xychart-beta horizontal
    x-axis ["Python", "TypeScript", "Markdown", "TOML/YAML/JSON"]
    y-axis "Lines of code" 0 --> 55000
    bar [53774, 10181, 6775, 4890]
```

| Category | Files | Notes |
| --- | --- | --- |
| Python source (`src/fleet_rlm/`, `scripts/`, `migrations/`) | 145 | 132 in `src/fleet_rlm/`, 13 in `scripts/` |
| Python tests (`tests/`) | 139 | More test files than backend source files |
| TypeScript (`tools/fleet-tui/`) | 42 | 10,181 lines, including 4,013 test lines |
| Markdown (`docs/`, root, wikis) | 181 | ~6,775 lines of prose |
| Config (TOML/YAML/JSON/zsh) | 36 | 11 TOML, 9+4 YAML, 9 JSON, 3 zsh |

## Activity

Commits per month on `origin/main` since the first commit on 2026-02-06 (1,923 total):

| Month | Commits |
| --- | --- |
| 2026-02 | 466 |
| 2026-03 | 557 |
| 2026-04 | 564 |
| 2026-05 | 80 |
| 2026-06 | 220 |
| 2026-07 | 36 |

The median month sees on the order of 500 commits; May 2026 is a visible lull between the 0.5 series and the 0.6 work.

Most-churned paths in the last 90 days (since 2026-05-01):

| Path | Touches |
| --- | --- |
| `pyproject.toml` | 30 |
| `src/fleet_rlm/runtime/modules/factory.py` | 29 |
| `uv.lock` | 27 |
| `AGENTS.md` | 26 |
| `openapi.yaml` | 21 |
| `src/fleet_rlm/api/config.py` | 20 |
| `CHANGELOG.md` | 19 |

Directory-level churn over the same window is dominated by `src/` (2,792 file-touches) and `tests/` (862), with `docs/` a distant third (203).

## Bot-attributed commits

From `git shortlog -sn origin/main`:

| Bot | Commits |
| --- | --- |
| copilot-swe-agent[bot] | 150 |
| dependabot[bot] | 20 |
| circleci-app[bot] | 8 |
| anthropic-code-agent[bot] | 5 |
| openai-code-agent[bot] | 1 |
| Copilot / Cursor Agent accounts | 2 |
| **Total bot-attributed** | **186 (~9.7% of 1,923)** |

This is a lower bound: inline AI coding tools (IDE assistants, interactive sessions) leave no trace in commit authorship, so the share of AI-assisted work is larger than the bot numbers suggest.

## Complexity

| Area | Files | Lines | Avg lines/file |
| --- | --- | --- | --- |
| `src/fleet_rlm/` | 132 | 23,600 | ~179 |
| `tests/` | 139 | 26,399 | ~190 |
| `scripts/` | 13 | 3,324 | ~256 |
| `tools/fleet-tui/src/` | 42 | 10,181 | ~242 |
| `docs/` + root Markdown | 181 | 6,775 | ~37 |

Largest source files:

| File | Lines |
| --- | --- |
| `tools/fleet-tui/src/generated/openapi.ts` (generated) | 1,537 |
| `src/fleet_rlm/persistence/repositories/turns.py` | 809 |
| `src/fleet_rlm/daytona/session_manager.py` | 735 |
| `src/fleet_rlm/rlm/runner.py` | 695 |
| `src/fleet_rlm/daytona/workspace_agent.py` | 689 |

Test-to-code ratio:

| Package | Code lines | Test lines | Ratio |
| --- | --- | --- | --- |
| Backend (`src/fleet_rlm/` vs `tests/`) | 23,600 | 26,399 | ~1.12 test lines per code line |
| TUI (`tools/fleet-tui/src/` non-test vs tests) | 6,168 | 4,013 | ~0.65 |

The backend ships more test code than production code, which matches the contract-characterization strategy adopted for the `src/fleet_rlm/` cutover.
