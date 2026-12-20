# By the numbers

These figures were collected on 2026-12-20 from the repository at commit `d83a22a27` ("Split RunInspectorPanel into testable promotion logic and sections (#922)"), the `main` tip when collection began. Commands used are listed at the end. Totals are counted from `git ls-tree -r --name-only d83a22a27`: 410 tracked paths and 121,915 lines of text, excluding one binary PDF (`docs/PRD/Fleet-RLM-Codex.pdf`).

## Size

The repository is 2 packages, not a monorepo: `backend/pyproject.toml` (`fleet-rlm`, version 0.16.0) and `frontend/package.json` (private, `"name": "frontend"`). There is no root `pyproject.toml` or `package.json`.

| Area | Files | Lines |
| --- | ---: | ---: |
| Frontend TypeScript/TSX source (`frontend/src/`) | 150 | 31,198 |
| Backend Python source (`backend/src/fleet_rlm/`) | 70 | 27,308 |
| Backend pytest files (`backend/tests/`) | 15 | 22,334 |
| Config, data, and lockfiles | 39 | 14,576 |
| Python scripts (`scripts/`) | 27 | 11,167 |
| Markdown (`*.md`) | 38 | 5,975 |
| Frontend test files (`frontend/src/**/*.test.ts*`) | 30 | 5,426 |
| Other Python (`.circleci/pypi_release.py`, `backend/alembic/env.py`, three `fixtures.py`, `host_tools.py`, `evaluate.py`) | 7 | 2,276 |
| Alembic migrations (`backend/alembic/versions/`) | 19 | 1,059 |
| Other text (`.gitignore`, `frontend/.gitignore`, `LICENSE`, `backend/snapshot/Dockerfile`, `backend/src/fleet_rlm/py.typed`, two HTML files, `docs/.gitattributes`, `.python-version`, `.node-version`) | 10 | 400 |
| Frontend config and end-to-end tests (`frontend/vite.config.ts`, `frontend/playwright.config.ts`, `frontend/e2e/`) | 3 | 196 |
| Symlink (`backend/.agents/skills/fastapi`) | 1 | 0 |
| Binary document (PDF) | 1 | not counted |
| **Total** | **410** | **121,915** |

By language, the tracked `.py` files total 64,144 lines in 138 files, and the tracked `.ts`/`.tsx` files total 36,820 lines in 183 files. Frontend test files and the Vite/Playwright config files are part of that TypeScript figure, and the `.py` figure includes backend tests, scripts, and migrations. The chart below groups by file extension without overlap, so its bars sum to the 121,915 text lines.

```mermaid
xychart-beta horizontal
    title "Lines of text by file type (2026-12-20)"
    x-axis ["Python", "TypeScript/TSX", "Config, data, lockfiles", "Markdown", "Other text"]
    y-axis "Lines" 0 --> 70000
    bar [64144, 36820, 14576, 5975, 400]
```

The 39 config/data paths include the three lockfiles (`backend/uv.lock` 3,336, `frontend/pnpm-lock.yaml` 6,389, `backend/snapshot/requirements.lock` 1,786 — 11,511 lines together); without them config and data is 36 files and 3,065 lines. `Other text` is the 10 small text files listed in the table. The table splits Python and TypeScript into purpose-specific rows, so do not add rows from the table and expect the chart bars; the chart is the extension-based view of the same 121,915 lines.

Counts that summarize the codebase:

| Measure | Count | Source |
| --- | ---: | --- |
| Backend source modules | 70 (25 top-level, 45 in `http/`, `db/`, `optimize/`, `opt_runner/`, `interpreter/`) | `backend/src/fleet_rlm/` |
| Top-level `def`/`class` definitions in backend source | 1,029 | counted with `grep -cE` over `backend/src/fleet_rlm/` |
| Backend test functions | 366 (215 `async`) in 15 files | `backend/tests/` |
| Frontend `it(` test cases | 184 across 30 files, plus 16 `it.each` blocks | `frontend/src/**/*.test.ts*` |
| Browser end-to-end tests | 1 Playwright test | `frontend/e2e/project-workspace.spec.ts` |
| Alembic migrations | 19 (`0001`–`0019`), added 2026-11-23 to 2026-12-16 | `backend/alembic/versions/` |
| Bundled `SKILL.md` documents | 10 direct children of `backend/skills/` plus 1 workflow under `backend/skills/workflows/evaluate-memory/` | `backend/skills/` |
| Import-linter contracts | 8 contracts, one of which is a 13-layer dependency contract over 25 modules | `backend/pyproject.toml` |
| `TODO`/`FIXME`/`HACK`/`XXX` markers | 0 in tracked `.py`, `.ts`, and `.tsx` | none |

The bundled-skill count needs one qualification. `backend/src/fleet_rlm/skills.py` loads `*/SKILL.md` (one directory deep), so the 10 top-level skills are selectable. The `evaluate-memory` workflow is found only through `backend/src/fleet_rlm/opt_runner/common.py:memory_workflow()`; it is not in the turn selection catalog.

## Activity

Git history spans 2026-02-06 to 2026-12-20: 3,185 commits across 251 distinct dates, about 12.7 commits per active day and 10 per calendar day.

| Month (2026) | Commits |
| --- | ---: |
| February | 466 |
| March | 557 |
| April | 564 |
| May | 80 |
| June | 220 |
| July | 345 |
| August | 248 |
| September | 203 |
| October | 206 |
| November | 226 |
| December (through 20 Dec) | 70 |

```mermaid
xychart-beta
    title "Commit volume by month"
    x-axis ["Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]
    y-axis "Commits" 0 --> 600
    bar [466, 557, 564, 80, 220, 345, 248, 203, 206, 226, 70]
```

- First commit: `a2fc51a4d` on 2026-02-06, "Implement rlm-dspy-modal Python package and Typer CLI".
- Most recent commit at collection: `d83a22a27` on 2026-12-20.
- Last 90 days: 612 commits (90 days before 2026-12-20 is 2026-09-21).
- 155 commits landed after the previous wiki snapshot commit `e513a4e08` (2026-11-23).
- 631 commit subjects contain a `#<number>` reference, 322 subjects end in `(#NNN)` (almost all non-merge), and 349 commits are merges ("Merge pull request #NNN ...").
- 51 version tags: `v0.1.0` (2026-02-07) through `v0.15.0` (2026-11-28), plus a non-version tag `backup/recursive-stack-before-core-rebuild`. Version 0.16.0 is declared in `backend/pyproject.toml` but has no tag at `d83a22a27`.

### Most-changed paths in the last 90 days

| Path | Touches | Still exists at `d83a22a27` |
| --- | ---: | --- |
| `ARCHITECTURE.md` | 75 | no |
| `docs/reference/configuration.md` | 54 | no |
| `openapi.yaml` | 49 | no |
| `tests/api/test_turns.py` | 46 | no |
| `README.md` | 46 | yes |
| `docs/reference/evaluation.md` | 45 | no |
| `pyproject.toml` | 41 | no |
| `backend/tests/test_phase3_api.py` | 41 | yes |
| `docs/reference/source-layout.md` | 40 | no |
| `src/fleet_rlm/cli.py` | 39 | no |
| `backend/tests/test_phase2_engine.py` | 39 | yes |
| `CHANGELOG.md` | 39 | yes |
| `src/fleet_rlm/optimize/gepa.py` | 38 | no |
| `src/fleet_rlm/engine/turn.py` | 38 | no |
| `.circleci/config.yml` | 38 | yes |

Only 6 of the top 25 paths still exist. The 90-day window contains the December 2026 restructuring, when runtime code moved from top-level `src/fleet_rlm/` to `backend/src/fleet_rlm/` and `tests/` under `backend/tests/`. Directory totals over the same window reflect the deleted layout: `src/fleet_rlm/` (1,909 touches), `tests/unit/` (882), `frontend/src/` (465), `backend/src/` (430), `docs/reference/` (287), `tools/fleet-tui/` (232), `backend/tests/` (196). Do not read those numbers as current-directory churn. [Lore](lore) describes the rewrite.

### Bot-attributed commits

Four different measures exist, and they disagree because author identity and co-author trailers are separate fields:

| Measure | Commits | Share of 3,185 |
| --- | ---: | ---: |
| Any `Co-authored-by` trailer at all | 892 | 28.0% |
| A `Co-authored-by` trailer naming an AI or automation identity (Copilot Autofix, Cursor, Claude, Codesmith, gemini-code-assist, and others) | 725 | 22.8% |
| A `Co-authored-by` trailer with a `[bot]` display name or bot email address | 190 | 6.0% |
| Author field is a bot identity | 233 | 7.3% |

Casing matters for the trailer counts. Of the 1,253 `Co-authored` trailer lines, 836 spell the key `Co-authored-by:` and 417 spell it `Co-Authored-By:`. Splitting by commit, 599 use only the lowercase spelling, 241 use only the capital-A spelling, and 52 use both. A case-sensitive search for the lowercase form therefore finds 651 commits instead of 892 and misses 241 commits (27% of the trailer-bearing set).

Bot author identities in the author field: `copilot-swe-agent[bot]` 158, `dependabot[bot]` 36, `circleci-app[bot]` 19, `coderabbitai[bot]` 13, `anthropic-code-agent[bot]` 5, `openai-code-agent[bot]` 1, `Copilot` 1. The `[bot]` co-author count of 190 depends on what counts as `[bot]`. Of the 233 `Co-authored` trailer lines that contain `[bot]`, 123 are `Copilot Autofix powered by AI` with a `github-code-quality[bot]` email, 12 use a `github-advanced-security[bot]` email, and the other 98 use explicit bot display names (`gemini-code-assist[bot]` 33, `dependabot[bot]` 26, `coderabbitai[bot]` 22, `circleci-app[bot]` 9, `copilot-swe-agent[bot]` 6, `factory-droid[bot]` 1) or the `devin-ai-integration[bot]` email for a `Devin` name. Counting only the six display names gives 86 commits. Any narrower pattern misses names: `copilot\[bot\]` does not match `copilot-swe-agent[bot]`, and `coderabbit\[bot\]` does not match `coderabbitai[bot]`.

The remaining 2,952 commits have non-bot author identities. They are overwhelmingly one maintainer name under a few spelling variants, with small counts under automation display names such as `Amp`, `Cursor Agent`, and `Test User`. The most frequent co-author trailer names are `Copilot Autofix powered by AI` (157 lines), `Zochory` (146), `Cursor` (122), and `Claude` (121). No per-person list is given here.

## Complexity

Average file size by directory (`.py`, `.ts`, `.tsx` only; averages rounded down):

| Directory | Files | Lines | Average |
| --- | ---: | ---: | ---: |
| `backend/tests/` | 15 | 22,334 | 1,488 |
| `backend/src/fleet_rlm/` (all) | 70 | 27,308 | 390 |
| `backend/src/fleet_rlm/http/` | 14 | 6,127 | 437 |
| `backend/src/fleet_rlm/optimize/` | 10 | 3,581 | 358 |
| `backend/src/fleet_rlm/db/` | 10 | 3,269 | 326 |
| `backend/src/fleet_rlm/interpreter/` | 4 | 1,443 | 360 |
| `backend/src/fleet_rlm/opt_runner/` | 7 | 1,973 | 281 |
| `scripts/` | 27 | 11,167 | 413 |
| `frontend/src/pages/` | 6 | 2,761 | 460 |
| `frontend/src/components/` | 117 | 26,261 | 224 |
| `frontend/src/` (all) | 180 | 36,624 | 203 |
| `backend/alembic/versions/` | 19 | 1,059 | 55 |

Largest source files, excluding test files and the three long scripts:

| File | Lines |
| --- | ---: |
| `frontend/src/components/optimization/RunFullDiffSheet.tsx` | 1,377 |
| `frontend/src/components/optimization/LaunchOptimizationDialog.tsx` | 1,068 |
| `backend/src/fleet_rlm/eval_metrics.py` | 1,010 |
| `frontend/src/components/optimization/ProvidersSection.tsx` | 981 |
| `backend/src/fleet_rlm/http/optimizations.py` | 975 |
| `backend/src/fleet_rlm/http/workspace.py` | 941 |
| `backend/src/fleet_rlm/opt_datasets.py` | 933 |
| `frontend/src/lib/api.ts` | 856 |
| `frontend/src/components/agent/SessionWorkspace.tsx` | 852 |
| `frontend/src/components/agent/SettingsDialogBody.tsx` | 845 |

The next largest are `backend/src/fleet_rlm/llm_registry.py` (823), `frontend/src/hooks/use-fluid-hover.ts` (820), `frontend/src/components/ui/select.tsx` (798), and `backend/src/fleet_rlm/optimize/rlm_search.py` (787).

The longest non-test files in the repository overall are scripts: `scripts/diagnostics/engineering_ab.py` at 1,185 lines, `scripts/extract_eval_archetypes.py` at 1,176, and `scripts/project_reuse_cases.py` at 1,026. The largest test files are `backend/tests/test_phase3_api.py` (5,044), `backend/tests/test_phase5_optimize.py` (4,765), `backend/tests/test_phase2_engine.py` (3,936), `backend/tests/test_optimization_ui_api.py` (2,809), and `frontend/src/pages/OptimizationPage.test.tsx` (1,114).

`backend/pyproject.toml` declares 8 import-linter contracts. One is a layers contract, "Backend dependency layers", ordering 13 layers over 25 top-level modules from `fleet_rlm.cli` down to `fleet_rlm.config`. Another layers contract makes `fleet_rlm.db`, `fleet_rlm.interpreter`, `fleet_rlm.skills`, and `fleet_rlm.storage` mutually independent. One is an independence contract for the six HTTP routers (`chat`, `workspace`, `projects`, `settings`, `providers`, `optimizations`). Five are `protected` or `forbidden` contracts: only `fleet_rlm.http.chat` and `fleet_rlm.http.turn` may import `fleet_rlm.ui_stream`; `fleet_rlm.optimize` may not import `fleet_rlm.api`, `fleet_rlm.http`, or `fleet_rlm.ui_stream`; only `fleet_rlm.interpreter` may import `daytona`; only the HTTP layer may import `fastapi`; and only `fleet_rlm.storage` may import `boto3`/`botocore`. [Patterns and conventions](how-to-contribute--patterns-and-conventions) explains what each contract enforces.

No `TODO`, `FIXME`, `HACK`, or `XXX` marker appears in any tracked `.py`, `.ts`, or `.tsx` file at `d83a22a27`. A substring search that drops the word-boundary requirement finds one hit, `PbHHg1XXXevb5dJ`, inside a base64 integrity hash in `frontend/pnpm-lock.yaml`; even a whole-tree word-boundary search returns zero.

## Commands

Every number above came from these commands, run from the repository root:

```sh
git ls-tree -r --name-only d83a22a27 | wc -l                       # 410 tracked paths
git ls-tree -r --name-only d83a22a27 | grep -cE '\.py$'            # 138
git ls-tree -r --name-only d83a22a27 | grep -E '\.py$' | xargs -I{} git show d83a22a27:{} | wc -l   # 64144
git rev-list --count d83a22a27                                     # 3185
git log d83a22a27 --format='%ad' --date=format:'%Y-%m' | sort | uniq -c   # commits per month
git log d83a22a27 --format='%ad' --date=short | sort -u | wc -l     # 251 active days
git log d83a22a27 --since='90 days ago' --oneline | wc -l         # 612
git log d83a22a27 --since='90 days ago' --name-only --format='' | grep -v '^$' | sort | uniq -c | sort -rn | head -25
git log d83a22a27 --format='%an' | grep -cE '\[bot\]|^Copilot$'   # 233
git log d83a22a27 -i --grep='^Co-authored-by:' --format='%H' | wc -l        # 892 commits with a co-author trailer (both spellings)
git log d83a22a27 -i --grep='^Co-authored-by:.*\[bot\]' --format='%H' | wc -l  # 190 commits with a [bot] co-author
git log d83a22a27 --format='%b' | grep -icE '^Co-[Aa]uthored-[Bb]y:'        # 1253 trailer lines
git log d83a22a27 --grep='^Co-Authored-By:' --format='%H' | wc -l           # 293 commits use the capital-A spelling
git log d83a22a27 --grep='^Co-authored-by:' --format='%H' | wc -l          # 651 commits use the lowercase spelling
git log d83a22a27 --format='%b' | sed -n 's/^Co-[Aa]uthored-[Bb]y: *\([^<]*\).*/\1/p' | sed 's/ *$//' | sort | uniq -c | sort -rn | head -8  # co-author display names, both spellings
git log d83a22a27 --format='%an' | sort | uniq -c | sort -rn | head -1  # one human name dominates
git ls-tree -r --name-only d83a22a27 | grep -E '\.(py|ts|tsx)$' | xargs -I{} git show d83a22a27:{} | grep -cE '\b(TODO|FIXME|HACK|XXX)\b' # 0
git tag --sort=creatordate | tail -5                              # v0.15.0 newest version tag
```

Related pages: [Overview](overview), [Architecture](overview--architecture), [Lore](lore), [Fun facts](fun-facts), [Testing](how-to-contribute--testing), [Systems](systems).
