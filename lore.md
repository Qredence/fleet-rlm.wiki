# Lore

A dated history of how this repository became Fleet RLM Lite. Every date below
comes from `git log`, `git log --reverse`, merge commits, or tag dates. Where the
history records an action but not a reason, the text says so.

## 2026-02-06: origin as `rlm-dspy-modal`

- First commit `a2fc51a4d` on 2026-02-06: "Implement rlm-dspy-modal Python
  package and Typer CLI".
- The first day already contained a LiteLLM proxy experiment: `3d46d45f0`
  (2026-02-07) adds a proxy configuration and a test script for a
  `/v1/responses` endpoint. `46ee48b2b` on the same day adds memory tool
  documentation and extra CLI options, then `ebe4e00b3` removes the deprecated
  Bash and Memory tool docs. The project was exploring what a "tool" meant
  before it had a runtime.
- `v0.1.0` is tagged 2026-02-07, 29 commits in.
- The first merge is PR #2 from `codex/analyze-current-codebase` on 2026-02-07
  (`f219976dd`). Agent branches were part of the workflow from day one.

## 2026-02-07 to 2026-04-30: rapid expansion

- 466 commits in February, 557 in March, 564 in April. That is 1,587 of the
  repository's 2,834 commits in under three months.
- The tree grew sideways rather than deep. At `v0.4.0` (2026-02-12) top-level
  directories included `tui/` (an OpenTUI React terminal, not Ink), `archive/`,
  `rlm_content/`, `validation_template/`, `notebooks/`, and per-agent config
  directories `.claude/`, `.codex/`, `.opencode/`.
- March work was dominated by API and auth correctness: "fix(api): Harden
  session ownership checks", "fix(api): Align auth and websocket identity
  contract", and repeated "codex: fix CI failure on PR #NNN" commits. The
  backend was a web service with sessions and websockets before it was a
  terminal client.
- April added security churn. PR #242 and #243 on 2026-04-29/30 patch GitPython
  CVEs and remove a direct `litellm` dependency, moving it to an override. PR
  #240 upgrades DSPy from 3.1.3 to 3.2.0. PR #241 decouples
  `RecursiveWorkspaceModule` from the Daytona adapter, an early sign that the
  runtime boundary was the hard part.
- `v0.4.x` releases came almost daily through February (0.4.0 to 0.4.9), then
  weekly through March. The version numbers were not yet meaningful milestones.

## 2026-05: the quiet month

- 80 commits, down from 564 in April. The drop is visible in the tag timeline
  too: `v0.5.0` lands 2026-04-25, then only `v0.5.1` to `v0.5.40` through May.
- What did land was performance work: `247ec7d30` (2026-05-25) adds a warm
  interpreter pool, a delegate adapter, and broker timeout tuning. `8de2f2afe`
  the same day auto-resolves the delegate LM and adds local solvers for
  deterministic tasks.
- `82bbc5a6a` (2026-05-23) rewrites the test suite into contract baselines. This
  is the first explicit "characterize the codebase before changing it" commit.
- The history does not explain the slowdown. A plausible reading is that the
  team spent May on the Daytona persistence and interpreter work that landed in
  late May, but that is inference, not a recorded decision.

## 2026-06 to 2026-09: the pre-Lite runtime

- The runtime modules that the Lite refactor later deleted appear in this
  window: `src/fleet_rlm/rlm/` starts on 2026-07-08 with a direct RLM backend
  skeleton (`294073509`), and `src/fleet_rlm/daytona/` is introduced as a facade
  package on 2026-07-09 (`a2c7e374c`). Session-scoped RLM runtime work follows
  on 2026-08-29 (`91f5cc975`, "introduce session-scoped RLM runtime and P53
  certification").
- CI history: CircleCI is first added 2026-06-22 (`8aec09f61`, "Add CircleCI
  configuration"), alongside GitHub Actions rather than replacing it.
- On 2026-07-13 `754effdb6` ("feat: Replace web frontend with terminal client")
  deletes `src/frontend/` and moves the client to TypeScript under
  `tools/fleet-tui/`. The Python package count was already falling.
- Dependency camps shifted repeatedly: DSPy 3.3.1 and `gepa` 0.1.4 land
  2026-08-25 (`1caea4726`), then the DSPy 3.4 toolchain upgrade merges
  2026-09-27 (PR #568, `6933ee01a`).
- September is a wall of Daytona contract work: "refactor(daytona): normalize
  interpreter backend contract" (#578), "refactor(daytona): simplify invocation
  binding lifecycle" (#577), "fix(daytona): defer shutdown until active
  execution settles". By the end of the month the sandbox layer had been
  rediscovered several times.
- A tag named `backup/recursive-stack-before-core-rebuild` exists at 2026-09-25
  (commit 2624). It is a safety copy, not a release, and it marks the moment
  before the rebuild that became Lite.
- `v0.7.0` is tagged 2026-08-15 at commit 2405; `v0.7.2` follows on 2026-08-19.

## 2026-10-14 to 2026-10-19: the Fleet RLM Lite refactor

- `dca4032e6` on 2026-10-14: "feat: replace legacy product with Fleet RLM Lite".
  This commit alone changes 531 files with 7,477 insertions and 175,281
  deletions; 492 files are removed, including 336 Python files and 85
  TypeScript files.
- The branch `feature/fleet-rlm-lite` merged as PR #623 in `23df6de0e` on
  2026-10-19, subject "refactor: replace legacy application with Fleet RLM
  Lite".
- Breaking-change markers in the commit log show what was discarded:
  "refactor(store)!: use the Daytona Volume as the only workspace file store",
  "refactor(optimize)!: remove acceptance campaigns and scorer lockfile", and
  "refactor: remove unreferenced evaluation, skills and sub_rlm code".
- The rest of the refactor is a sequence of decomposition commits on
  2026-10-15 and 2026-10-16: "refactor: dissolve memory_and_eval into engine,
  store and observability", "refactor: route all SQL through a pooled Store"
  (`2e7fd29db`), "refactor: split the server into api routers, a session
  registry and engine.turn" (`10971c058`), and "refactor: finish the phase 2
  trim and fix two sandbox leaks" (`aea2c819e`).
- The coverage and CI files changed in the same window: `.circleci/config.yml`
  is rewritten on 2026-10-19 (`1c7a09daa`, "Add execution evidence gates to GEPA
  optimization").

## 2026-10-19 to 2026-10-20: post-merge hardening

- `v0.8.0` is tagged 2026-10-20 at commit 2,830, four commits before `HEAD`.
- `71a58d035` on 2026-10-20 retires the GitHub Actions quality workflow,
  leaving CircleCI as the quality gate. The `.github/workflows/quality.yml`
  file is deleted in that commit.
- PyPI release hardening fills the same day: "fix: use scoped token for PyPI
  release", "fix(ci): pin PyPI canary interpreter", "fix(ci): add safe PyPI
  release recovery (#627)", "fix(ci): install runtime deps for PyPI canary
  (#628)".
- `HEAD` is `26e199728` on 2026-10-20, "fix: make session reads durable and
  recover lost leases", the last of the post-refactor fixes.

## Longest-standing features

- `src/fleet_rlm/cli.py` and `src/fleet_rlm/sandbox/manager.py` both trace their
  first commit to 2026-02-07 (`d54cc645e`, "chore: prepare fleet-rlm for PyPI
  release"). That is before the API, the sandbox broker, DSPy RLM, or the
  terminal client existed as they do now.
- The survival is partly nominal. `git log --follow` shows both files deleted
  and re-added in `dca4032e6`, so the paths survived the Lite refactor but the
  contents were rewritten. `src/fleet_rlm/__init__.py` has the only unbroken
  history from 2026-02-07 to now.
- The entry point kept its shape: the original `rlm-dspy-modal` shipped a Typer
  CLI, and a `fleet` command with `serve`, `cli`, `eval`, and `optimize`
  subcommands still exists. It is now argparse-based (see the module docstring
  in `src/fleet_rlm/cli.py`), so the interface survived but the framework did
  not.

## Deprecated and removed

- `tui/` at the repository root, an OpenTUI React terminal, existed from early
  February and was deleted 2026-10-14.
- `src/frontend/`, the web frontend, was deleted 2026-07-13 by `754effdb6`
  ("feat: Replace web frontend with terminal client").
- `tools/fleet-tui/`, the TypeScript terminal built on `@earendil-works/pi-tui`,
  was deleted 2026-10-14 in the Lite commit.
- `src/fleet_rlm/daytona/` and `src/fleet_rlm/rlm/` were both deleted
  2026-10-14. That removed `interpreter.py`, `broker.py`, `leases.py`,
  `recursion.py`, `submit_validation.py`, and the rest of the pre-Lite runtime.
- Acceptance campaigns and the scorer lockfile were removed 2026-10-17 by
  `0a118ef19` ("refactor(optimize)!: remove acceptance campaigns and scorer
  lockfile"), taking `src/fleet_rlm/optimize/acceptance.py`,
  `config/acceptance-controls.json`, and `config/acceptance-ledger.example.json`
  with them.
- `sub_rlm` code was removed in the same window; its test file
  `tests/unit/runtime/agent/test_sub_rlm.py` was deleted 2026-05-23 in the test
  rewrite, and the implementation was declared unreferenced and dropped during
  Lite.
- GitHub Actions quality workflows were retired 2026-10-20 (`71a58d035`). Live
  benchmark and release workflows had already been deleted 2026-10-14.

## Major rewrites

- Between the last pre-refactor snapshot used for this wiki (`b673587d0`,
  2026-09-04) and `HEAD`, `git diff --shortstat` reports 754 files changed,
  33,215 insertions, and 177,131 deletions. The refactor deleted roughly five
  lines for every line it added.
- The deletion count is inflated by generated and vendored files, but the
  direction is unambiguous: a multi-package product with a web frontend, a
  TypeScript terminal, migration tooling, and several runtime layers was
  replaced by one Python package and one terminal client.
- The Store rewrite changed the persistence contract, not just the code. The
  workspace moved from Postgres-backed files to the Daytona Volume, and a
  migration ledger replaced Alembic. See [overview/architecture.md](overview--architecture)
  for the current boundaries.

## Growth trajectory

- `v0.7.2` was tagged 2026-08-19 at commit 2,436.
- `v0.8.0` was tagged 2026-10-20 at commit 2,830.
- Between those tags the repository swapped its entire runtime, its terminal,
  its persistence layer, and its CI provider.
- Package count collapsed to one. At `v0.5.0` there were two Python packages
  (`src/fleet_rlm`, `src/frontend`), a separate TypeScript terminal, and
  Alembic migrations. At `v0.8.0` there is `src/fleet_rlm` only.
- The commit curve did not collapse with the codebase: October still has 151
  commits in 20 days, because the refactor and its CI fallout both landed in
  that window.

## Related

- [overview/index.md](overview)
- [overview/architecture.md](overview--architecture)
- [background/refactor-to-lite.md](background--refactor-to-lite)
- [by-the-numbers.md](by-the-numbers)
- [fun-facts.md](fun-facts)
