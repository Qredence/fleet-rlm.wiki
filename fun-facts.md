# Fun facts

Four findings from the repository and its history, each with the command or file that proves it, plus a short bonus list. Collected 2026-12-20 at commit `d83a22a27`; "code files" means tracked `.py`, `.ts`, `.tsx`, `.sh`, `.sql`, and `.mjs` files at that commit.

## Every source file is younger than the repository's last month

The repository is 317 days old (2026-02-06 to 2026-12-20), but no tracked code file predates 2026-11-23. Every one of the 327 `.py`/`.ts`/`.tsx`/`.sh`/`.sql`/`.mjs` files was first added on or after 2026-11-23, the day the stateless rewrite landed. Switching from point-in-time history to `git log --follow` does not move that floor: the oldest `--follow` first-add date is still 2026-11-23, and most files bottom out in December 2026. The whole codebase dates to the final four weeks of the year. See [Lore](lore) for the rewrite commits.

```sh
# for each tracked code file, find when it was first added; newest of the old is 2026-11-23
git ls-tree -r --name-only d83a22a27 | grep -E '\.(py|ts|tsx|sh|sql|mjs)$' | \
  while read f; do git log d83a22a27 --reverse --format='%ad' --date=short --diff-filter=A -- "$f"; done | sort | head -1
# 2026-11-23
```

What did survive from February 2026 is non-code: 17 files first added that month still exist. Thirteen were added on 2026-02-07: `.github/FUNDING.yml`, `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/ISSUE_TEMPLATE/feature_request.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/dependabot.yml`, `.gitignore`, `.pre-commit-config.yaml`, `AGENTS.md`, `AUTHORS.md`, `LICENSE`, `Makefile`, `README.md`, and `SECURITY.md`. The rest are `CODE_OF_CONDUCT.md` (02-10), `.mcp.json` and `CHANGELOG.md` (02-12), and `docs/architecture.md` (02-14). Older paths reappear under new names via renames that match the rewrite commit, never a pre-rewrite code path: `git log --follow` on any of the 327 code files still bottoms out at 2026-11-23 or later. See [Lore](lore) for the rewrite commits.

## RLM comes from a paper, and the citation number was wrong for seven months

`AUTHORS.md` credits Alex L. Zhang, Tim Kraska, and Omar Khattab for "Recursive Language Models" (arXiv `2512.24601`). The first version of that file, committed 2026-02-07 (`dd41d9927`), cited `arxiv.org/abs/2501.123` instead, a pattern that also appeared three times in the initial `README.md`. That identifier returns 404 on arXiv (checked 2026-12-20), while `2512.24601` resolves to the paper. A `2512.24601` link did appear in the same day's `rlm_content/dspy-knowledge/dspy-RLM.md` (`d54cc645e`), but `AUTHORS.md` carried the bad number for seven months, until 2026-09-12 in `4ba200b40` ("adr006/continuation core (#521)"), which also dropped the "MIT CSAIL"/"Stanford" affiliations and reordered the three names. `README.md` dropped its `2501.123` links earlier, on 2026-03-15 (`caf14ba2a`). The paper's own naming is the source of the `RLM` in Fleet-RLM and of `dspy.RLM`, the DSPy class the backend builds on.

Related naming: the package began as `rlm-dspy-modal` (first commit, 2026-02-06) and was named `fleet-rlm` by 2026-02-07 (`d54cc645e`). `Fleet` itself is a prompt-level term. The task field of the workspace program says, "In this app, Fleet means Fleet-RLM." That line was first added to `backend/src/fleet_rlm/agent.py` on 2026-11-24 (`b00300eb5`, #711), and after the 2026-12-14 backend rewrite (`e3fc0a445`, #879) the `WorkspaceTask` signature and its task description live in `backend/src/fleet_rlm/rlm.py`. The identity of the app is part of the model's instructions, not only of the branding.

## A hard-coded microgrid solver in a general agent

Fleet-RLM is a general recursive agent, yet it carries a special case for one question: a "synthetic N-hour microgrid scheduling problem" with demand, solar generation, grid prices, and a battery. `backend/src/fleet_rlm/dispatch.py` matches the prompt text with a regular expression (`_REQUEST`), extracts the numbers, and forces the action to `SUBMIT(*solve_dispatch(dispatch_inputs))` instead of letting the model write free code. `backend/src/fleet_rlm/dispatch_solver.py` then runs a standard-library dynamic program, checks it against exhaustive enumeration of all `3^N` action sequences, and writes a CSV plus a Markdown report. A mismatch between the two methods raises `ValueError` before artifacts are published.

```sh
wc -l backend/src/fleet_rlm/dispatch.py backend/src/fleet_rlm/dispatch_solver.py
# 242 dispatch.py   150 dispatch_solver.py
grep -n 'microgrid' backend/src/fleet_rlm/dispatch.py
```

Three details make it odd in an otherwise generic codebase. First, the solver is 150 lines of bare standard-library Python, with its own `csv` writer, shipped into a Daytona worker. Second, the dispatch path is narrow: `_select_dispatch` in `backend/src/fleet_rlm/http/turn_context.py` returns `None` when the turn has a project, any uploaded file, prior turns, or pinned skills other than `scientific-computing`; only a fresh, file-free, single-skill turn whose prompt matches `_REQUEST` gets there. Third, `dispatch.py` puts the whole dispatch turn on a `ModelCallBudget`: `limit = 3` calls total, with per-role quotas in `_ROLE_LIMITS` of 1 skill routing call, 2 action calls, 0 submodel calls, 1 memory-gate call, and 1 memory-distill call; the total cap binds first. The prompt template also tells the model to break ties "by taking the lexicographically smallest action sequence, using -1 < 0 < 1". `backend/tests/test_phase2_engine.py` contains the matching prompt fixture and asserts the exact artifact bytes (`"cost\n20\n"` in the CSV, `"# Validated cost\n20\n"` in the report).

## Zero on the TODO counter across 64,000 lines of Python

Search for `TODO`, `FIXME`, `HACK`, or `XXX` in every tracked source file at `d83a22a27` and the result is zero:

```sh
git ls-tree -r --name-only d83a22a27 | grep -E '\.(py|ts|tsx)$' | \
  xargs -I{} git show d83a22a27:{} | grep -cE '\b(TODO|FIXME|HACK|XXX)\b'
# 0
```

The one substring hit in the repository is inside a base64 integrity hash in `frontend/pnpm-lock.yaml` (`PbHHg1XXXevb5dJ`), and it does not match a whole-word search. The codebase instead records open work in documents (`CHANGELOG.md`, which is 2,352 lines, and `docs/`), enforces module boundaries with 8 import-linter contracts in `backend/pyproject.toml`, and ratchets complexity in `scripts/check_hygiene.py`, which compares per-function complexity against the merge base with `origin/main` (`git merge-base HEAD origin/main`).

## Bonus: 19 migrations in 23 days, and several 90k+ deletion commits

- All 19 Alembic migrations in `backend/alembic/versions/` were added between 2026-11-23 (`0001_initial_schema.py`) and 2026-12-16 (`0019_project_context.py`), 23 days apart, during the same rewrite window. Four of them (`0016`–`0019`) landed on 2026-12-16 for project workspaces.
- The largest single commit by deletions is `dca4032e6` (2026-10-14, "replace legacy product with Fleet RLM Lite"): 531 files changed, 7,477 insertions, 175,281 deletions. Next are the merge `23df6de0e` (2026-10-19, 175,096 deletions), `a36b25605` (2026-07-13, "Cut over to the RLM-native backend", 163,639 deletions), and the November rewrite `714b5cd68` (#705) with 296 files, 25,010 insertions and 90,928 deletions. The rewrite commits are listed in [Lore](lore#major-rewrites).
- Three features were born, adopted, and removed within the same year: Modal (first commit 2026-02-06, removed 2026-04-06), the first browser frontend (added 2026-02-20, removed 2026-07-13), and the Deno terminal profile (ADR accepted 2026-07-14, removed 2026-08-01, 18 days later).
- `backend/skills/workflows/evaluate-memory/` is not a selectable Skill. The loader in `backend/src/fleet_rlm/skills.py` globs only `*/SKILL.md` (one directory deep), so the workflow one level deeper stays invisible to the per-turn selector. It is reached only through `opt_runner.memory_workflow()` in `backend/src/fleet_rlm/opt_runner/common.py`, called by `backend/src/fleet_rlm/opt_runner/supervisor.py` and `backend/src/fleet_rlm/http/memory_evaluations.py`. The fixture file next to it, `backend/skills/workflows/evaluate-memory/web-truncation-v1.jsonl`, has 24 rows about fictional things like a "lease grace period of 37 seconds".

Related pages: [By the numbers](by-the-numbers), [Lore](lore), [Overview](overview), [Patterns and conventions](how-to-contribute--patterns-and-conventions), [Skills](systems--skills), [Optimization](systems--optimization).
