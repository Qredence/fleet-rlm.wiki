# Fleet-RLM lore

Fleet-RLM began on 2026-02-06 as a small Python package called `rlm-dspy-modal` and became a recursive agent workspace with a FastAPI backend, a React browser client, Postgres persistence, and Daytona sandboxes. This page narrates the eras in order, with the git evidence for each. Figures come from `git log` on commit `d83a22a27` (2026-12-20); see [By the numbers](by-the-numbers) for the full count.

## February–April 2026: Origins

- **2026-02-06.** First commit `a2fc51a4d`, "Implement rlm-dspy-modal Python package and Typer CLI". The tree held one package under `rlm_content/`: `rlm_content/src/rlm_dspy_modal/` with `cli.py`, `config.py`, `driver.py`, `interpreter.py`, `runners.py`, `signatures.py`, and `tools.py`, plus 4 tests under `rlm_content/tests/` and `rlm_content/uv.lock`. The CLI was Typer, and DSPy `RLM` was already the execution model (`rlm_content/src/rlm_dspy_modal/runners.py` calls `dspy.RLM`).
- **2026-02-07.** The same day renames the package: `bb2b6614a` moves `rlm_content/src/rlm_dspy_modal/` to `src/rlm_dspy_modal/`, `851212033` deletes that directory, and `d54cc645e` adds `src/fleet_rlm/` in its place. `54443d0d5` adds a root `pyproject.toml` naming the project `fleet-rlm`, and the tag `v0.1.0` lands later that day on the merge `0784b86f3` ("Initial PyPI release with DSPy RLM + Modal integration"). `Makefile`, `AGENTS.md`, `README.md`, `AUTHORS.md`, `SECURITY.md`, `LICENSE`, `.gitignore`, `.pre-commit-config.yaml`, and the first `.github/` files appear that day. Those files are still tracked in 2026-12.
- **2026-02-11.** FastAPI and uvicorn enter the dependency list (`18f3f0e8f`), with `src/fleet_rlm/server/app.py` and the first `mcp/` and `interactive/` packages. Releases start moving fast: `v0.3.0` and `v0.3.1` on 2026-02-09, `v0.3.2` on 02-10, then `v0.4.0` to `v0.4.9` through February.
- **2026-02-14.** `docs/architecture.md` is first committed (`cda4c9fb9`) and is still tracked today; it is the oldest code-facing guide that survived, alongside `AGENTS.md` and `README.md` from 2026-02-07.
- **2026-02-20.** A web frontend appears under `src/frontend/` (`ad528844b`, 231 files, 39,631 insertions). It is a React 18 + Vite app with a `packageManager: bun` lockfile and an `app/` tree of artifact, feature, and data components. By `v0.6.2` (2026-07-03) the same directory is a React 19 + TanStack Start + Tailwind app with Streamdown and `agent-elements` chat components.
- **February pace.** 466 commits, including 186 in the first eleven days (2026-02-06 to 02-16) and 32 on the first two days. March adds 557 and April 564.
- **2026-03-26.** `v0.4.99`; the `0.4.x` series ends after 17 tags, many released a day or two apart (for example `v0.4.92` on 2026-03-01 to `v0.4.99` on 2026-03-26).
- **2026-04-03.** "Update RLM skills to transition from Modal to Daytona backend" (`6f1ca1214`).
- **2026-04-06.** "remove modal runtime surface and finalize daytona-only stack" (`425d0691c`). The Modal sandbox backend is gone seven weeks after it shipped.
- **2026-04-25 → 06-11.** `v0.5.0` (2026-04-25), `v0.5.1` (04-27), `v0.5.2` (04-29), `v0.5.3` (05-17), `v0.5.31` (05-18), `v0.5.40` (05-23), and `v0.5.50` (06-11).

## May–July 2026: Consolidation

May is the quietest month of the project: 80 commits. The clearest events:

- **2026-05-24.** `.python-version` added, first pinned in the repo.
- **2026-05-25.** "auto-resolve delegate LM and add local solvers for deterministic tasks" (`8de2f2afe`) — delegation and local solvers as a focus. In the same week, interpreter pool warming and broker timeout tuning (`247ec7d30`).
- **2026-05-30.** "Refine runtime skill selection and scaffold skill docs" (`7f0237374`).
- **2026-06-17 → 06-19.** The `0.6.0` version line enters on 2026-06-17 in `a859f9593` ("workspace sidebar replacement, trace inspector & mlflow integrations"); `v0.6.0` is tagged on 2026-06-19. The changelog states 2026-06-17; commit and tagger dates say 2026-06-19.
- **2026-06-22.** `.circleci/config.yml` is added (`8aec09f61`); the current CircleCI configuration descends from it.
- **2026-07-03.** `v0.6.2`.
- **2026-07-07.** "Add POST /api/chat SSE endpoint with AI SDK UIMessage v1 streaming" (`115a8ce35`). The AI SDK wire format — still the chat contract in 2026-12 — starts here.
- **2026-07-13.** "Replace web frontend with terminal client" (`754effdb6`, 464 files changed). `src/frontend/` is deleted and a TypeScript terminal client appears under `tools/fleet-tui`. The browser UI does not return until November.
- **2026-07-14.** ADR 0002, "Canonical Deno and Ink terminal" (`4f30be64d`), makes the Ink-based terminal client the single renderer and recognizes three Run Environment profiles: `hermetic`, `deno`, and `daytona`.
- **2026-07-21.** "add data analysis and report builder skills" (`bc27328d2`) introduces `data-analysis` and `report-builder` `SKILL.md` files under `src/fleet_rlm/skills/bundled/`. This is the first form of today's `backend/skills/data-analysis/SKILL.md`, though the text has been rewritten several times since (last touched 2026-12-16). July 21 carries 9 commits, inside a six-day stretch (2026-07-19 to 07-24) that produces 52.
- **2026-07-28.** "feat/lakebase-postgres-state" merge and a Lakebase provisioning runbook (`4950e46fc`) bring Postgres state into the product.

## August–October 2026: Release cadence and testing

- **2026-08-01.** "Remove Deno runtime and preserve recursive RLM" (`3e2a6dabb`). The `deno` profile left two weeks after it was canonized; the `daytona` profile and recursion stayed.
- **2026-08-15.** `v0.7.0`; the `0.7.x` line reaches 12 tags over 2026-08-15 to 2026-10-05 (`v0.7.11`). Tags per month by commit date: 14 in February, 7 in March, 3 in April, 3 in May, 2 in June, 1 in July, 6 in August, 5 version tags in September plus the non-version `backup/recursive-stack-before-core-rebuild` tag on 2026-09-25, 4 in October, and 6 in November. July and May are the sparse stretches; 0.6.0 to 0.7.0 spans 2026-06-19 to 2026-08-15 with only `v0.6.2` (2026-07-03) between them.
- **2026-08-25.** "test(live): P41 behavior-freeze gates and p41b terminal cleanup lanes" (`31d1b2ba7`). Live acceptance and behavior-freeze gates enter the test suite this month.
- **2026-09-17.** "modernize Fleet RLM with native DSPy 3.3.1, direct Daytona SDK, and MLflow 3 evaluation" (`38559fc5e`) and "implement native DSPy 3.3.1 RLM core with context staging and depth-1 delegation" (`af8371d7a`).
- **2026-10-05 → 10-23.** `v0.7.11`, `v0.8.0` (2026-10-20), `v0.8.1` (2026-10-23). The changelog for 0.8.1 describes Textual `@` suggestions, per-Turn timeouts, and snapshot reporting.
- **2026-10-14.** "replace legacy product with Fleet RLM Lite" (`dca4032e6`). The changelog describes Fleet RLM Lite as the product direction from here; `v0.9.0` on 2026-10-28 is tagged "prepare Fleet RLM Lite 0.9.0".
- **2026-10-16.** "move the terminal client into fleet_rlm.tui with a command table" (`a08c133c3`), adding a Textual TUI under `src/fleet_rlm/tui/` (new `app.py`, `commands.py`, `render.py`), two days after the TypeScript client was deleted.
- **2026-10-28.** "finish the runtime and optimization consolidation" (`4c1cbf117`), with `v0.9.0` the same day. October has 206 commits.

## November 2026: Rewrite to a stateless workspace

November is the month the product changes shape. 226 commits, and six minor releases in 26 days (v0.10.0 on 2026-11-02 through v0.15.0 on 2026-11-28).

- **2026-11-02.** `v0.10.0` (changelog heading 2026-11-01). Its changelog entry bumps the package, OpenAPI document, and metadata, shares one 25 MB workspace-file ceiling, archives completed planning documents, corrects stale documentation facts, throttles stale-run recovery, and removes an unwired optimizer wrapper (`optimize.gepa._check_run_cancelled`), an unused decoder (`optimization_runs.parse_event`), and `.gitignore` negations whose targets no longer exist.
- **2026-11-07 → 11-14.** Releases 0.11.0 (tag 2026-11-07; changelog heading 2026-11-06), 0.12.0 (2026-11-12), and 0.13.0 (2026-11-14, `f790b788a`, "adopt DSPy 3.5 and simplify runtime contracts"). The 0.13.0 entry adds `fleet doctor` and `fleet snapshot`, pins DSPy 3.5.0, and records a schema reset: version-12 databases are refused at startup and 0.13.0 starts from a new baseline without migrating old data.
- **2026-11-21.** Preparation runs on a side branch: `8ed9fc936` ("complete stateless recursive agent rewrite and legacy runtime cutover") is reachable from the `prd-1` branch, not from `main`. PR #705 lands as a single-parent squashed commit on 2026-11-23, so the branch work does not appear in `main` history.
- **2026-11-23.** The rewrite lands as `714b5cd68` — "Replace the Fleet-RLM runtime with the stateless 0.14.0 workspace (#705)" — 296 files changed with 25,010 insertions and 90,928 deletions. This one commit deletes `src/fleet_rlm/tui/` (the Textual TUI, 11 files), `ARCHITECTURE.md`, `openapi.yaml`, `pyproject.toml`, and the whole of `src/` (107 tracked files), and introduces the current layout: `backend/src/fleet_rlm/`, `backend/alembic/versions/0001`–`0003`, `backend/skills/`, `frontend/`, and `GLOSSARY.md`. `v0.14.0` is tagged the same day at `50d5621b8`.
- **2026-11-25.** `ea2d135de` — "Migrate Fleet-RLM to Daytona v2.1 and Neon Object Storage (#712)". The changelog's 0.15.0 upgrade notes explain the consequences: revision `0004_daytona_v2_cutover` clears sandbox bindings and file manifests while keeping conversations and memories.
- **2026-11-26.** `4b820e93f` — "Add the Fleet optimization control plane (#746)", 62 files, 34,333 insertions. The same day merges 13 hygiene and fix PRs, #747 through #759, most on `hygiene/` branches; after that come #760–#767 on 2026-11-26 and 11-27, then `48f8739a8` on 2026-11-28 ("Refactor Fleet's FastAPI routes and improve chat workspace behavior (#768)"), which moves routes into the `backend/src/fleet_rlm/http/` package.
- **2026-11-28.** `v0.15.0` at `ea2e2c612` ("Release Fleet-RLM 0.15.0 (#769)"), 65 commits after `v0.14.0`.
- **New stack after the rewrite.** DSPy 3.5 `dspy.RLM`, Daytona SDK v2, Neon Postgres 18 with alembic migrations, private S3-compatible object storage, MLflow 3, TypeSafe Jev decision gates, and a React 19 browser client using AI SDK v1 frames. The changelog 0.14.0 entry describes "Seven read-only `SKILL.md` skills" baked into `/opt/skills` through `backend/snapshot/Dockerfile`.
- **Release engineering in November.** `.circleci/smoke-wheel.sh` appears in `4f0fb7503` (2026-11-23, "restore Fleet-RLM PyPI Smart Deployment"), and automatic release routing lands in `2e7f1beda` (2026-11-06). Earlier PyPI publishing already ran through `.github/workflows/release.yml`, first committed 2026-02-07 (`bb6487115`) and present at `v0.1.0`.

### What the rewrite removed

- The `fleet` CLI surface from 0.13.0 and its Textual TUI (`src/fleet_rlm/tui/`), named in the 0.14.0 changelog as replaced by "a stateless API + browser workspace architecture".
- The legacy single-host runtime and old schema; 0.14.0 required a fresh database.

## December 2026: Native DSPy and project workspaces

December is the project era, with 70 commits through 2026-12-20.

- **2026-12-01.** Daytona v0 compatibility removed (#836).
- **2026-12-03 → 12-12.** "Improve skill authoring with testable review and routing (#838)" (12-03), "Address GitHub Code Quality findings (#856)" (12-06), the GEPA experiment workflow (#865, #876 on 12-12), and artifact publication bounds (#864, #877).
- **2026-12-14.** The densest day of the month. `bb7cc1f98` "Consolidate Fleet runtime and isolate offline optimization jobs (#878)"; `e3fc0a445` "Native DSPy RLM backend; stop provider env-key fallback (#879)"; `2febdffac` "Split optimize, db, opt_runner and interpreter into packages (#882)"; `0367ca22d` "Share installed skills through Postgres and resume interrupted deletes (#884)"; `ba45ce082` "Ship a fleet-rlm CLI for running the API from PyPI (0.16.0) (#885)". The 0.16.0 changelog entry says the `fleet-rlm` command adds `init`, `sandbox`, `migrate`, and `serve` for operators, and the release is the last version bump in `backend/pyproject.toml` without a tag. The day also carries a group of dependency bumps (#866–#875).
- **2026-12-16 → 12-18.** Project workspaces. Migrations `0016_projects.py` through `0019_project_context.py` are added on 2026-12-16. `dd6f9a9b7` "Share project context, files and Skill policies across Fleet threads (#889)" on 12-16, followed by #890, #891, #893, #894, #895, #896, #899 (there is no #898 in `main` history) through 12-18, including "Make project workspaces available by default (#893)" on 12-17 and "Reduce docs and add the offline method-transfer rehearsal (#899)" on 12-18.
- **2026-12-20.** Dependency grouping (#911, #914, #916, #917), "Render Markdown with Streamdown (#920)" (`3643c8fbd`), and `d83a22a27` "Split RunInspectorPanel into testable promotion logic and sections (#922)" — the last commit in the collected data. The repository tip then advanced once more to `d1adf5eb6` (#923) while this page was being written; that commit touches 12 files, adds 183 lines and removes 101, and does not change `backend/pyproject.toml` or `frontend/package.json`.

### What survived every era

- **RLM recursion + DSPy.** The very first commit already used `dspy.RLM`. Today the core is `backend/src/fleet_rlm/rlm.py` and `backend/src/fleet_rlm/agent.py`, built on `dspy.RLM` with depth-limited delegation (`backend/src/fleet_rlm/tools.py`).
- **Typer CLI, with a gap.** The first commit is a Typer app (`rlm_content/src/rlm_dspy_modal/cli.py`), and `typer` stays in the project until 2026-07-13, when `a36b25605` ("Cut over to the RLM-native backend") drops both the Typer dependency and that CLI. The command surface from July to November is `argparse`, not Typer. Typer returns on 2026-12-14 in `ba45ce082` (#885), which ships `backend/src/fleet_rlm/cli.py` with `init`, `sandbox`, `migrate`, `serve`, `import-installed-skills`, `resume-session-deletes`, and `cleanup-project-files` (the last added by #889 on 2026-12-16).
- **FastAPI + streaming chat.** FastAPI enters 2026-02-11; the AI SDK v1 SSE contract enters 2026-07-07 (`115a8ce35`); the current route is `backend/src/fleet_rlm/http/chat.py` with `backend/src/fleet_rlm/ui_stream.py`.
- **Bundled Skills.** `SKILL.md` documents appear early: `.agents/skills/rlm-long-context/SKILL.md` on 2026-02-07 (`f4c4a63a0`), initially as agent guidance. A packaged skills layer enters the runtime on 2026-07-08 (`src/fleet_rlm/skills/`), and data-analysis and report-builder content arrives on 2026-07-21 (`bc27328d2`). Today `backend/skills/` ships 10 selectable skills plus the `evaluate-memory` workflow. Continuity is in the format and idea, not in the exact files: the 2026-02 documents were Claude/Codex agent skills and are not tracked today.
- **Makefile.** `Makefile` has been in the tree since 2026-02-07 (`ce1d3d7b6`).

### Major rewrites

| Date | Commit | What changed |
| --- | --- | --- |
| 2026-11-23 | `714b5cd68` (#705) | Stateless workspace rewrite: delete `src/` and the TUI, create `backend/` and `frontend/`, migrations `0001`–`0003`, Alembic, object-only workspace files |
| 2026-11-25 | `ea2d135de` (#712) | Daytona v2.1 and Neon Object Storage migration; migration `0004_daytona_v2_cutover` clears manifests |
| 2026-12-14 | `e3fc0a445` (#879) | Native DSPy RLM backend; drop provider env-key fallback |
| 2026-12-14 | `2febdffac` (#882) | Split `optimize`, `db`, `opt_runner`, and `interpreter` into packages (52 files, 8,685 insertions, 7,935 deletions) |
| 2026-12-14 | `bb7cc1f98` (#878) | Consolidate runtime and isolate offline optimization jobs |

### Deprecated or removed features

Hedged where the evidence is thin:

- The `rlm_content/src/rlm_dspy_modal/` package became `src/fleet_rlm/` on 2026-02-07, the day after the first commit: `bb2b6614a` moved it to `src/rlm_dspy_modal/`, `851212033` deleted that, and `d54cc645e` added `src/fleet_rlm/`.
- Modal sandbox execution was replaced by Daytona in two steps: `6f1ca1214` (2026-04-03) moved the RLM skills, and `425d0691c` (2026-04-06) deleted the Modal runtime surface.
- The `docs/adr/` directory was removed in three commits, the last on 2026-07-31 (`e8c81ecdf`); no ADR is tracked at 2026-12-20. ADR 0002 ("Canonical Deno and Ink terminal", 2026-07-14, `4f30be64d`) outlived the Deno profile it canonized by two weeks.
- The TanStack Start browser frontend under `src/frontend/` was deleted on 2026-07-13 (`754effdb6`); a React 19 frontend returned under `frontend/` on 2026-11-23. The TypeScript `tools/fleet-tui` terminal client that replaced it was deleted on 2026-10-14 (`dca4032e6`, 93 of its files), two days before a Textual TUI appeared under `src/fleet_rlm/tui/` (`a08c133c3`).
- The Deno local profile was removed 2026-08-01 (`3e2a6dabb`).
- The `fleet` CLI from 0.13.0 (`serve`, `doctor`, `snapshot`, `web`, `cli`, `optimize`, `eval`, `trace`; `argparse`, in `src/fleet_rlm/cli.py`) was removed with the 0.14.0 rewrite on 2026-11-23. For three weeks the repository had no operator CLI. `backend/src/fleet_rlm/cli.py` returns on 2026-12-14 (#885) as a Typer app with `init`, `sandbox`, `migrate`, `serve`, `import-installed-skills`, and `resume-session-deletes`; `cleanup-project-files` joins in #889 on 2026-12-16.
- Daytona v0 compatibility explicitly removed 2026-12-01 (#836).
- Provider environment-key fallback removed 2026-12-14 (#879).
- The `notebooks/rlm-dspy-modal.ipynb` notebook, which carried the old package name, was deleted on 2026-02-21 (`21aa8bd9b`).
- The "Fleet RLM Lite" product name appears in tags `v0.9.0` (2026-10-28) and commits around 2026-10-14, and is not used by 0.14.0.

### Growth trajectory

- One package (2026-02-06) becomes two packages, backend and frontend (2026-11-23 onward), with 410 tracked paths and about 121,900 text lines at 2026-12-20.
- 3,185 commits, 51 version tags, 19 migrations, 366 backend test functions, and 184 frontend test cases at `d83a22a27`.
- 155 commits since the previous wiki snapshot commit `e513a4e08` (2026-11-23); 91 since `v0.15.0`.
- The project is an open-source MIT repository under the `Qredence` GitHub organization. Contributions are driven mostly by one maintainer, with bot authors taking 233 of 3,185 commits (`copilot-swe-agent[bot]` 158, `dependabot[bot]` 36, `circleci-app[bot]` 19, `coderabbitai[bot]` 13), 892 commits carrying a `Co-authored-by` trailer, and AI/automation co-authors on 725. The exact definitions, including the two trailer spellings, are in [By the numbers](by-the-numbers#bot-attributed-commits).

## Timeline at a glance

```mermaid
timeline
    title Fleet-RLM eras
    2026-02 : rlm-dspy-modal package : v0.1.0 PyPI : FastAPI enters
    2026-03 : 0.4.x tag burst
    2026-04 : Modal to Daytona
    2026-05 : 80 commits, slowest month
    2026-06 : v0.6.0 : CircleCI arrives
    2026-07 : frontend replaced by terminal : SSE chat : Ink ADR : data-analysis skill
    2026-08 : Deno removed : v0.7.x cadence : behavior-freeze gates
    2026-09 : native DSPy 3.3.1
    2026-10 : Fleet RLM Lite : v0.9.0 : Textual TUI
    2026-11 : stateless rewrite v0.14.0 : Daytona v2 : optimization plane : v0.15.0
    2026-12 : native DSPy backend : package splits : fleet-rlm CLI : projects migrations 0016-0019
```

Related pages: [Overview](overview), [Architecture](overview--architecture), [By the numbers](by-the-numbers), [Fun facts](fun-facts), [Design decisions](background--design-decisions), [Migration context](background--migration-context).
