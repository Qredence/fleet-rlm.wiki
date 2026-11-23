# Fleet-RLM by the numbers

Data collected on November 23, 2026, at [e513a4e08](https://github.com/Qredence/fleet-rlm/commit/e513a4e08) on `main`. The code and tooling total **22,716 physical lines** across **115 files**. The eight backend implementation modules account for 4,815 of those lines; `backend/src/fleet_rlm/__init__.py` adds one more. See [Architecture](overview--architecture) for the boundaries those modules enforce and [Lore](lore) for why the current paths are so new.

## Size and language mix

| Category | Files | Physical lines |
| --- | ---: | ---: |
| Python (`.py`) | 22 | 11,682 |
| TypeScript JSX (`.tsx`) | 68 | 8,389 |
| TypeScript (`.ts`) | 22 | 2,325 |
| CSS (`.css`) | 1 | 277 |
| HTML (`.html`) | 1 | 24 |
| Shell (`.sh`) | 1 | 19 |
| **Code and tooling subtotal** | **115** | **22,716** |
| Markdown (`.md`) | 25 | 3,460 |
| Other text (manifests, config, build files, license, and empty placeholder) | 25 | 1,058 |
| **Tracked, excluding lockfiles** | **165** | **27,234** |

```mermaid
xychart-beta horizontal
    title "Physical lines by code extension"
    x-axis ["Python", "TSX", "TS", "CSS", "HTML", "Shell"]
    y-axis "Physical lines" 0 --> 12000
    bar [11682, 8389, 2325, 277, 24, 19]
```

The code subtotal comprises 4,816 lines in nine backend package files, 10,578 in 89 frontend app/build files, 5,912 in seven test files, 216 in four Alembic files, and 1,194 in six CI or repository scripts. Tests are identified by `backend/tests/` and `frontend/src/**/*.test.ts`; CI and scripts are under `.circleci/` and `scripts/`. The CSS, HTML, and shell rows sum to the **320** lines in the architecture overview; the two TypeScript rows sum to **10,714**.

There are **two first-party package manifests**: the Python distribution `fleet-rlm` in `backend/pyproject.toml` and the private npm package `frontend` in `frontend/package.json`. The Python distribution exposes one import package, `fleet_rlm`, with eight implementation modules plus its initializer. The seven `SKILL.md` bundles under `backend/skills/` are not separate packages.

**Method:** Enumerate blobs from `git ls-tree -r` at the snapshot, read each committed blob, and count lines using Python `bytes.splitlines()`. This counts comments, blank lines, and a final unterminated line, if present. The inventory starts at 167 files; it omits `backend/uv.lock` and `frontend/pnpm-lock.yaml` and never reads untracked or ignored worktree files, build outputs, or the wiki being written. Counts of tracked component code include files kept in the repository regardless of how they originated. Physical lines are not statements or a complexity score.

## Largest files by physical lines

| Path | Lines | Bytes |
| --- | ---: | ---: |
| `CHANGELOG.md` | 2,309 | 161,639 |
| `backend/tests/test_phase3_api.py` | 2,063 | 85,599 |
| `backend/tests/test_phase2_engine.py` | 1,749 | 70,436 |
| `backend/src/fleet_rlm/api.py` | 1,327 | 48,383 |
| `backend/tests/test_phase5_optimize.py` | 1,146 | 41,203 |
| `backend/src/fleet_rlm/optimize.py` | 996 | 35,428 |
| `frontend/src/hooks/use-fluid-hover.ts` (largest frontend file by lines) | 820 | 34,367 |

Bytes are raw committed blob sizes, not disk allocation, compressed transfer size, or browser bundle weight.

## Import depth and export surface

- **Python:** The package has 16 distinct directed internal import edges and no cycle. The longest observed chain is `api → ui_stream → agent → config` (three edges, four modules); the optimizer's longest path has two edges. The graph walks `Import` and `ImportFrom` AST nodes anywhere in each package file, resolves imports within `fleet_rlm`, and ignores external dependencies and dynamic imports.
- **Python top-level declarations:** **132** names without a leading underscore: **52 classes**, **25 synchronous functions**, and **55 async functions**. This counts only direct AST children of each module, excluding methods, assignments, and imports. It is a naming-based measure, not a supported API or HTTP route count.
- **Frontend exports:** **316 explicit export entries** across **85** non-test modules in `frontend/src/`: 105 named declarations (including 32 type or interface declarations), 210 names in export lists, and one default export. The count scans top-level `export` syntax and splits named export lists. It counts type and value entries per module, not unique symbols or a public npm API. No frontend import depth is asserted.

## Monthly activity on `main`

Counts use the **first-parent** history of the snapshot, grouped by committer date (`%cs`). A merge counts once; commits from merged branches are not counted again. February starts at the repository root on February 6; November is partial through November 23.

| Month (2026) | First-parent commits |
| --- | ---: |
| February | 157 |
| March | 69 |
| April | 100 |
| May | 50 |
| June | 39 |
| July | 252 |
| August | 190 |
| September | 43 |
| October | 58 |
| November (partial) | 49 |
| **Total** | **1,007** |

### 90-day hotspots

From **August 26 through November 23, 2026**, inclusive, there were **157** first-parent commits. Each commit contributes at most one touch per path in its diff against its first parent. Rename detection is disabled, so moves count as a deletion and an addition under their respective paths. Lockfiles are excluded; deleted paths are included.

| Most-touched paths | Commits touching path | Present at snapshot? |
| --- | ---: | --- |
| [ARCHITECTURE.md](https://github.com/Qredence/fleet-rlm/blob/728935893/ARCHITECTURE.md) | 44 | No |
| [docs/reference/configuration.md](https://github.com/Qredence/fleet-rlm/blob/ff092f093/docs/reference/configuration.md) | 40 | No |
| `.circleci/config.yml` | 39 | Yes |
| [openapi.yaml](https://github.com/Qredence/fleet-rlm/blob/728935893/openapi.yaml) | 39 | No |
| [pyproject.toml](https://github.com/Qredence/fleet-rlm/blob/728935893/pyproject.toml) | 38 | No |
| `AGENTS.md` | 31 | Yes |
| `CHANGELOG.md` | 29 | Yes |
| [config/fleet.toml](https://github.com/Qredence/fleet-rlm/blob/fd67bbf73/config/fleet.toml) | 28 | No |

By top-level directory, the old [tests/](https://github.com/Qredence/fleet-rlm/tree/728935893/tests) tree was touched in 124 commits, and `docs/` and the old [src/](https://github.com/Qredence/fleet-rlm/tree/728935893/src) tree in 93 each (one touch per directory per commit). The current `backend/` and `frontend/` each appear in just three commits in the window: the 0.14 rewrite and the two same-day feature follow-ups. This is churn across a cutover, not a list of today's hardest-to-maintain modules.

### Bot co-authorship signal

**640 of 3,030 reachable commits (21.1%)** have at least one matching bot or coding-assistant `Co-authored-by` trailer. On the first-parent history alone, it is **153 of 1,007 (15.2%)**. Both counts use Git's trailer parser. Match the trailer's display label case-insensitively against the whole words `bot`, `claude`, `copilot`, `cursor`, `gemini`, `codex`, `dependabot`, `droid`, `openai`, or `devin`; count a commit once, even with multiple matches. This is a metadata heuristic: it excludes bot primary authorship without a matching trailer, uncredited assistance, and labels that do not match. It does not estimate the percentage of code produced by bots.
