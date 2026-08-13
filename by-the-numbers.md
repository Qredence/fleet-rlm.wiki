# By the numbers
Active contributors: Zachary BENSALEM

Data collected on 2026-08-13.

This page is a quantitative snapshot of the codebase: size, activity, bot involvement, and complexity. Every number below was produced by a read-only command run against the current checkout. For the qualitative picture, see [Overview](overview), [Architecture](overview--architecture), [Lore](lore), and [Cleanup opportunities](cleanup-opportunities).

## Size

The tracked source breaks down into four buckets. Python is the dominant language, split across the backend, the script suite, and the test tree. TypeScript is the pi-tui terminal client.

| Language / area | Files | Lines of code |
| --- | ---: | ---: |
| Python (src/fleet_rlm) | 173 | 38,819 |
| Python (scripts) | 37 | 12,935 |
| Python (tests) | 210 | 52,537 |
| TypeScript (tools/fleet-tui/src) | 54 | 14,755 |
| Markdown (docs) | 61 | 9,350 |
| YAML / TOML (config) | 24 | 5,421 |
| **Total** | **559** | **133,817** |

The Python lines-of-code figures come from `git ls-files` plus `wc -l`, per directory; the TypeScript, Markdown, and config figures use the same method filtered by extension. The test bucket above (`tests/`, 210 files, 52,537 lines) includes `tests/unit` (157), `tests/contracts` (34), `tests/live` (15), and `tests/e2e` (2). The TUI bucket of 54 TypeScript files is 32 application files plus 22 test files under `tools/fleet-tui/src/tui/tests/`.

```mermaid
xychart-beta
    title "Lines of code by language / area"
    x-axis ["Python (backend)", "Python (scripts)", "Python (tests)", "TypeScript", "Markdown", "YAML / TOML"]
    y-axis "Lines" 0 --> 56000
    bar [38819, 12935, 52537, 14755, 9350, 5421]
```

Roughly 78% of the codebase is Python, and roughly 48% of all tracked lines live under `tests/`. Comparing the counts above: 173 backend source files, 37 scripts, 210 Python test files (plus 22 TypeScript test files), and 24 config files.

## Activity

The repository holds 2,398 commits since February 2026 (`git rev-list --count HEAD`). Monthly commit volume for the trailing twelve months, from `git log --format='%ad' --date=format:'%Y-%m'`:

| Month | Commits |
| --- | ---: |
| 2026-02 | 466 |
| 2026-03 | 557 |
| 2026-04 | 564 |
| 2026-05 | 80 |
| 2026-06 | 220 |
| 2026-07 | 345 |
| 2026-08 | 166 |

The first three months were the hottest stretch (roughly 500 commits/month); May dropped sharply to 80, then activity recovered through June and July before easing in August.

The most actively changed files in the last 90 days (`git log --since='90 days ago' --name-only`), by number of commits touching them:

| Commits | File |
| ---: | --- |
| 66 | src/fleet_rlm/AGENTS.md |
| 61 | AGENTS.md |
| 59 | pyproject.toml |
| 53 | docs/architecture.md |
| 52 | src/fleet_rlm/rlm/runner.py |
| 48 | uv.lock |
| 44 | openapi.yaml |
| 39 | docs/reference/codebase-map.md |
| 38 | src/fleet_rlm/daytona/run_environment.py |
| 37 | docs/how-to-guides/dspy-integration.md |
| 35 | docs/agent-harness/architecture-invariants.md |
| 35 | Makefile |
| 34 | src/fleet_rlm/composition/daytona.py |
| 33 | src/fleet_rlm/runtime/modules/factory.py |
| 33 | scripts/README.md |

Documentation files dominate this list (AGENTS.md, architecture docs, READMEs), which reflects the project's rule that code, generated contracts, and tracked docs move together. The substantive code hotspots are the RLM runner (`src/fleet_rlm/rlm/runner.py`), the Daytona run environment (`src/fleet_rlm/daytona/run_environment.py`), composition wiring (`src/fleet_rlm/composition/daytona.py`), and the runtime module factory (`src/fleet_rlm/runtime/modules/factory.py`).

## Bot-attributed commits

Of the 2,398 commits, 194 carry a `[bot]` author suffix (`git log --format='%an' | grep -c '\[bot\]'`). That is 8.1% of all commits. The bulk of these are automated: copilot-swe-agent[bot] (158), dependabot[bot] (20), circleci-app[bot] (8), anthropic-code-agent[bot] (5), and a handful of others. The remaining ~2,204 commits are human-authored.

Treat 8.1% as a strict lower bound on AI-assisted work. A commit attributed to a human may still have been produced or co-authored by an agent that did not mark itself in the author field, so the real figure is higher and unknowable from commit metadata alone. This page deliberately reports only the aggregate percentage and does not rank individual contributors.

## Complexity

Average file size by top-level directory, from `wc -l` per file averaged across each directory:

| Directory | Files | Avg lines/file |
| --- | ---: | ---: |
| src/fleet_rlm | 173 | 224 |
| scripts | 37 | 349 |
| tests | 210 | 250 |
| tools/fleet-tui/src | 54 | 273 |

Scripts are the densest directory on average, and the backend averages 224 lines per file across 173 files.

The ten largest source files in the backend and client, sorted by line count:

| Lines | File |
| ---: | --- |
| 1,993 | tools/fleet-tui/src/generated/openapi.ts |
| 1,189 | src/fleet_rlm/daytona/workspace_agent_runtime.py |
| 977 | src/fleet_rlm/daytona/workspace_fs.py |
| 945 | src/fleet_rlm/config.py |
| 866 | tools/fleet-tui/src/tui/commands.ts |
| 844 | src/fleet_rlm/rlm/runner.py |
| 834 | src/fleet_rlm/rlm/dspy_contract.py |
| 820 | src/fleet_rlm/rlm/recursive_calls.py |
| 817 | tools/fleet-tui/src/tui/tests/projection.test.ts |
| 815 | src/fleet_rlm/daytona/interpreter.py |

Note that `tools/fleet-tui/src/generated/openapi.ts` is a generated artifact owned by `make api-sync` and is not hand-maintained; excluding it, the largest client file is `tools/fleet-tui/src/tui/commands.ts` at 866 lines. The four files that follow `config.py` in the backend are all core RLM machinery: the runner, the DSPy contract, recursive calls, and the Daytona interpreter and workspace FS.
