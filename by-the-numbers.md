# By the numbers

Data collected on 2026-08-17.

A quantitative snapshot of the fleet-rlm codebase: size by language and subsystem, commit activity over the repository lifetime, change hotspots, bot-attributed work, and complexity measures. All figures were computed with shell commands against `origin/main` (`find`/`wc -l` for sizes, `git log origin/main` for history).

## Size

### Lines of code by language

Python dominates. Counts use `find <dir> -name '*.py' | xargs wc -l`; TypeScript covers `tools/fleet-tui/src` (`.ts`, including the generated OpenAPI client). Config and docs are counted separately as non-code.

| Area | Language | Lines | Files |
| --- | --- | ---: | ---: |
| `src/` | Python | 42,431 | 182 |
| `tests/` | Python | 56,078 | 222 |
| `scripts/` | Python | 13,128 | 38 |
| `migrations/` | Python | 551 | 5 |
| `tools/fleet-tui/src/` | TypeScript | 15,515 | 59 |
| TOML (all) | Config | 737 | 11 |
| YAML (all) | Config/data | 5,434 | 86 |
| Markdown (docs only) | Docs | 23,429 | 185 |

```mermaid
xychart-beta horizontal
    title "Lines of code by area"
    x-axis ["src (py)", "tests (py)", "scripts (py)", "tui (ts)", "yaml", "docs (md)", "toml", "migrations (py)"]
    y-axis "Lines" 0 --> 56078
    bar [42431, 56078, 13128, 15515, 5434, 23429, 737, 551]
```

Markdown counts exclude generated or vendored content (`droid-wiki/`, `.scratch/`, `.codex/`, `.agents/`, `.cursor/`, `.remember/`, `node_modules`, `.venv`); the YAML count includes the generated root `openapi.yaml`.

Totals: about 112,200 lines of Python and 15,500 lines of TypeScript, versus roughly 29,600 lines of config and documentation. Source files: 182 in `src/`; test files: 222; config files: 97 (TOML + YAML).

### Backend subsystems

Per top-level module under `src/fleet_rlm/` (same `wc -l` method). Top-level package files (`app.py`, `config.py`, etc.) add another 2,026 lines across 20 files.

| Module | Lines | Files | Avg lines/file |
| --- | ---: | ---: | ---: |
| `daytona` | 11,195 | 23 | 487 |
| `rlm` | 5,991 | 25 | 240 |
| `files` | 5,622 | 21 | 268 |
| `chat` | 3,944 | 17 | 232 |
| `api` | 3,172 | 21 | 151 |
| `persistence` | 2,885 | 15 | 192 |
| `sessions` | 1,289 | 7 | 184 |
| `composition` | 1,263 | 5 | 253 |
| `skills` | 1,159 | 11 | 105 |
| `optimization` | 1,147 | 7 | 164 |
| `observability` | 988 | 5 | 198 |
| `cli` | 692 | 4 | 173 |
| `artifacts` | 628 | 8 | 79 |
| `events` | 315 | 2 | 158 |
| `runtime` | 115 | 2 | 58 |

The `daytona` module is the single largest subsystem, matching its role as the exclusive SDK boundary.

## Activity

Counts from `git log origin/main --format='%ad'`. First commit 2026-02-06; 2,433 commits total through 2026-08-17.

### Commits per month (lifetime)

| Month | Commits |
| --- | ---: |
| 2026-02 | 466 |
| 2026-03 | 557 |
| 2026-04 | 564 |
| 2026-05 | 80 |
| 2026-06 | 220 |
| 2026-07 | 345 |
| 2026-08 (through 08-17) | 201 |

### Commits per week (last 12 weeks)

| Week | Commits |
| --- | ---: |
| 2026-W22 (partial, from 05-26) | 2 |
| 2026-W23 | 1 |
| 2026-W24 | 47 |
| 2026-W25 | 23 |
| 2026-W26 | 123 |
| 2026-W27 | 71 |
| 2026-W28 | 128 |
| 2026-W29 | 55 |
| 2026-W30 | 58 |
| 2026-W31 | 64 |
| 2026-W32 | 84 |
| 2026-W33 | 105 |
| 2026-W34 (partial) | 7 |

May is visibly quiet (the post-MVP consolidation lull), then cadence ramps back up from late June onward.

### Most-changed files in the last 90 days

From `git log origin/main --since='2026-05-19' --name-only`, restricted to paths that still exist in the checkout (the removed `src/frontend/` tree would otherwise dominate).

| Changes | Path |
| ---: | --- |
| 67 | `src/fleet_rlm/AGENTS.md` |
| 54 | `src/fleet_rlm/rlm/runner.py` |
| 54 | `docs/architecture.md` |
| 45 | `docs/reference/codebase-map.md` |
| 41 | `src/fleet_rlm/daytona/run_environment.py` |
| 38 | `docs/how-to-guides/dspy-integration.md` |
| 37 | `docs/agent-harness/architecture-invariants.md` |
| 36 | `src/fleet_rlm/composition/daytona.py` |
| 32 | `src/fleet_rlm/config.py` |
| 31 | `tests/live/backend/test_fleet_rlm_daytona_mvp.py` |

Most-changed directories (path prefix, first 3 segments):

| Changes | Directory |
| ---: | --- |
| 824 | `tests/unit/backend` |
| 270 | `src/fleet_rlm/rlm` |
| 241 | `tools/fleet-tui/src` |
| 240 | `src/fleet_rlm/daytona` |
| 198 | `tests/contracts/backend` |
| 142 | `src/fleet_rlm/api` |
| 108 | `src/fleet_rlm/skills` |
| 101 | `src/fleet_rlm/composition` |
| 98 | `src/fleet_rlm/chat` |
| 96 | `src/fleet_rlm/files` |

## Bot-attributed commits

Proxy for AI-assisted work: commits whose author name ends in `[bot]` or whose body contains `Co-authored-by: ...[bot]`, counted via `git log origin/main --format='%an|%b' | grep -c '\[bot\]'` against the total from `git rev-list --count origin/main`.

- Bot-attributed commits: 386 of 2,433, or about 15.9%.
- Author breakdown shows named bot accounts (`copilot-swe-agent[bot]`, `dependabot[bot]`, `circleci-app[bot]`, `anthropic-code-agent[bot]`, `coderabbitai[bot]`, `openai-code-agent[bot]`) totaling 195 commits; the remaining matches come from co-author trailers on human-authored commits.

This is a strict lower bound: inline AI assistants (editor completions, chat tools) leave no trace in git metadata, and human-edited AI output is indistinguishable from hand-written code. The aggregate author data also confirms the project is effectively single-maintainer: one author account family covers roughly 91% of all commits (2,210 of 2,433 across name variants).

## Complexity

### Average file size by backend module

See the subsystem table above. The extremes: `daytona` averages 487 lines per file (long-lived gateway and runtime modules such as `workspace_agent_runtime.py`), while `runtime` and `artifacts` average under 100.

### Largest source files (top 10)

From `find src tools/fleet-tui/src scripts -name '*.py' -o -name '*.ts' | xargs wc -l | sort -rn`.

| Lines | Path |
| ---: | --- |
| 2,058 | `tools/fleet-tui/src/generated/openapi.ts` (generated) |
| 1,189 | `src/fleet_rlm/daytona/workspace_agent_runtime.py` |
| 1,119 | `scripts/benchmarks/run_rlm_latency.py` |
| 1,032 | `src/fleet_rlm/config.py` |
| 1,016 | `scripts/live_daytona_tunnel_probe.py` |
| 999 | `scripts/optimize/optimize_signature_omni.py` |
| 977 | `src/fleet_rlm/daytona/workspace_fs.py` |
| 901 | `scripts/benchmarks/run_prime_oolong.py` |
| 889 | `scripts/live_daytona_verify.py` |
| 866 | `tools/fleet-tui/src/tui/commands.ts` |

The biggest single file is generated code. The largest hand-written backend file, `workspace_agent_runtime.py`, belongs to the versioned Workspace Agent installed in P22.

### Test-to-code ratio

`tests/` holds 56,078 lines against 42,431 in `src/`, a ratio of about 1.32 lines of test per line of backend code. Test files (222) also outnumber source files (182), consistent with the multi-lane testing strategy (unit, integration, contracts, db, e2e, live) described in the [testing guide](../docs/how-to-guides/testing-strategy.md).

## Caveats

- Line counts are raw `wc -l` totals: blanks, comments, and generated code are included.
- Weekly/monthly bins use commit author date on `origin/main`; squash-merged PRs compress work into single commits.
- The 90-day hotspot lists exclude paths deleted from the current checkout (notably the removed `src/frontend/` tree), so they describe the live codebase rather than historical churn.
