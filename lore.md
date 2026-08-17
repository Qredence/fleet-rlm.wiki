# Lore

A timeline of how Fleet RLM got from a two-day Python package in February 2026
to the RLM-native Daytona backend of today, reconstructed from
`git log origin/main`, the tag history, and `CHANGELOG.md`. Dates everywhere;
where the record is thin we say so. For the current static snapshot see
[by-the-numbers.md](by-the-numbers).

## Eras

### Era 1: rlm-dspy-modal (February 2026)

The repository starts small and renames itself almost immediately.

- **2026-02-06** — First commit (`a2fc51a4d`): "Implement rlm-dspy-modal
  Python package and Typer CLI". DSPy and the Modal execution substrate from
  day one; no web surface yet.
- **2026-02-07** — `c3de2f3a9` lands as "Initial commit with fleet-rlm
  content"; the `rlm-dspy-modal` egg-info is deleted the same day. The Fleet
  RLM name takes over within 24 hours.
- **2026-02-07** — Tag `v0.1.0` three minutes later (`0784b86f3`), plus
  LICENSE, full docs, and the first GitHub Actions workflow.
- **2026-02-09** — Tags `v0.3.0`–`v0.3.2`. The 0.2.x line appears to have been
  skipped entirely.
- **2026-02-12** — `v0.4.0`; the `CHANGELOG.md` convention starts here
  (first entry dated 2026-02-12).

### Era 2: The React workbench explorations (February–March 2026)

The 0.4.x line is the longest early-live version family: tags `0.4.0`
(2026-02-12) through `0.4.99` (2026-03-26), sixteen tags in six weeks. The
codebase grows a React frontend with Canvas graph/timeline visualizations, a
WebSocket chat contract, milestone-style "QRE-" ticket work, and repeated
"refactor waves" (Wave 7 appears in 0.4.9x notes) that regroup server/runtime
packages with one-release compatibility shims.

- **2026-03-01** — `d610b620e` (`v0.4.92`): "WS-first chat deprecation"
  pivots chat to the WebSocket surface.
- **2026-03-03** — `d1f4e85e7`: "Remove deprecated HTTP chat compatibility",
  an early sign of the recurring pattern: build, ship, remove the old path
  within days.

### Era 3: Daytonization and the 0.5 reset (April–May 2026)

April is the heaviest month in the repository's history (564 commits) and ends
with the largest advertised breaking release to that point.

- **2026-04-25** — `v0.5.0` (tag commit `13b31323e`) declares Fleet RLM a
  "Daytona-only recursive workbench". The Modal runtime surface, the FastMCP
  server surface, the `fleet-rlm init` command, and the hosted-worker
  orchestration path are all removed in one release. The agent core is
  rebuilt around a DSPy ReAct `FleetAgent` with recursive `rlm_query` /
  `sub_rlm()` delegation.
- **2026-04-27 to 2026-04-29** — `v0.5.1`–`v0.5.2` add benchmarks (S-NIAH,
  Oolong), a GEPA optimization surface, and FastAPI Cloud deploy plumbing.
- **2026-05-16** — `v0.5.3` hardens backend/frontend boundaries and migrates
  the Workbench toward Agent Elements rendering.
- **2026-05-17** — `v0.5.31` adds the repo-local Codex focus pack,
  `make check-docs`, and the harness-engineering docs hub that still govern
  agent work here.
- **2026-05** — Only 80 commits, the quietest month on record; the WebSocket
  streaming runtime gets cleaned up around `667c8141f` (2026-05-20).
- **2026-05-23** — `v0.5.40` adds bounded test-harness parallelism
  (pytest-xdist, the same ≤2 worker cap that survives in `make check`).

### Era 4: Consolidating the workbench (June–early July 2026)

- **2026-06-11** — `v0.5.50` pins upstream DSPy `3.3.0b1` and drops Fleet's
  local DSPy monkeypatch modules, the first move toward the pinned-upstream
  DSPy contract that defines the project today. RuntimeEvent becomes the
  canonical streaming contract shortly after (`e53c04117`, 2026-06-13).
- **2026-06-17** — `v0.6.0` ships the full Workbench sidepanel (Trajectories,
  Graph, Volume tabs) and makes GEPA the only optimizer; MIPROv2, added a
  month earlier, is already gone.
- **2026-06-29** — `v0.6.2` adds hosted multi-tenant BYOK profiles under Neon
  Auth — the last feature built for the hosted web product.

### Era 5: The RLM-native cutover (July 2026)

A parallel "clean backend" is built in the open during the first two weeks of
July, then the mainline is swapped in one day.

- **2026-07-07** — The seam appears: `stream_turn()`, `ExecutionBackend` with
  `legacy_agent_runtime` and `direct_rlm` members, and `POST /api/chat` SSE.
- **2026-07-11** — `f61fd0454` unifies typed process configuration;
  persistence moves into `src/fleet_rlm/persistence/`; `tools/fleet-tui`
  first appears two days later.
- **2026-07-12** — The B1–B10 exit-bar chain: Workspace Volume mounts
  isolated by subpath, attachment/artifact bytes moved under Workspace Volume
  Scope, turn terminals moved behind the coordinator after Turn Commit,
  DB-backed session coordination, fail-closed lifespan composition, and a
  public auth-error allowlist — all in one day.
- **2026-07-13** — Cutover day. `71e792710` restores the clean-backend
  exit-bar invariants (52 files, +3166/−1427); `a36b25605` cuts over to the
  RLM-native backend; `754effdb6` deletes the web frontend and installs the
  terminal client; dead seams, migration-era archives, and the old backend
  contracts are pruned the same day. `/api/v1`, WebSocket execution, and the
  legacy ReAct agent all end here.
- **2026-07-15 to 2026-07-22** — Follow-up: local-scope simplification
  (`67ba32860`, 2026-07-15), native-session history tooling (2026-07-16),
  the live Daytona MVP proof (`a28faf0b0`, 2026-07-17), the pi-tui scrollback
  terminal (`b482ab462`, 2026-07-18), and the last compatibility shims
  removed (`ffacff706`, 2026-07-22).
- **2026-07-24** — `config/fleet.toml` first appears, beginning the
  TOML-profile policy model.

### Era 6: Durability, recursion, and the DSPy 3.3.0 finalization (August 2026)

- **2026-08-03** — Native per-iteration RLM deltas begin projecting through
  SSE and the TUI (`cc1a3168f`).
- **2026-08-09** — Workspace Memory's full remember/list/edit/forget
  lifecycle lands (`0b5f197a5`), along with full CRUD on workspace and
  project roots (`95691f239`, ending the earlier no-delete invariant).
- **2026-08-11 to 2026-08-12** — Bounded recursive fan-out (`8cec79c27`),
  the packaged Workspace Agent (`1f00dc93a`), the DSPy-sync Daytona bridge
  (`39bae37f9`), and a long "Mission 14" live-certification chain with
  receipts recorded directly in commit messages.
- **2026-08-15** — `v0.7.0` and `v0.7.1` on the same day: DSPy pinned at the
  final `3.3.0`, `max_iters` adopted verbatim end-to-end
  (`55c480c86`), policy-driven MLflow/Databricks tracing wired in, and
  Python 3.13 CI. The FastAPI Cloud deploy workflow and the dev-0.7 planning
  docs are removed the same day.
- **2026-08-17** — The P19–P25 ownership chain lands in a single burst:
  lifecycle/shared-Volume proofs (P19, #466), composition-owned SyncBridge
  and typed Sandbox Lease (P20, #459), central claimed-Run ownership (P21,
  #460), the versioned Workspace Agent (P22, #461), the crash-recoverable
  memory promotion outbox (P23, #462), the canonical semantic event
  vocabulary with a unified TUI reducer (P24, #463), and the frozen ownership
  architecture (P25, #464). Recursive child RLM execution is enabled the
  same day (`6a628b822`, the current tip of main at the time of writing).

## Longest-standing features

The files that have survived every era are mostly meta-artifacts — the repo
rewrote almost all of its product code at least once.

- **`pyproject.toml`** — created **2026-02-07**, ~165 follow-up commits, last
  touched **2026-08-16**. The single most-edited file in the repository.
- **`Makefile`** — created **2026-02-07** (`ce1d3d7b6`), ~72 commits, last
  touched **2026-08-14**. `make check` existed before most of the code it now
  gates.
- **`README.md`** — created **2026-02-07**, ~101 commits, last touched
  **2026-08-14**.
- **`docs/` and `tests/`** — both created **2026-02-07** and never deleted,
  through every architecture change.
- **`CHANGELOG.md`** — created **2026-02-12** and kept continuously through
  80 commits; the discipline of writing down every breaking change is itself
  one of the oldest surviving features.
- **`src/fleet_rlm/cli/main.py`** — lineage traceable to **2026-02-16** (the
  Typer CLI), ~25 commits; the CLI is the only product surface that has
  shipped in every version from 0.1.0 to 0.7.1.

By contrast, every other top-level product surface — the React frontend, the
legacy ReAct agent, the current backend package layout, the TUI — was written
in 2026-04 or later. `src/fleet_rlm/app.py` in its current form dates to
2026-07-11 (~35 commits since).

## Deprecated features

Everything below was built, shipped, and later deleted.

- **The Web frontend (React Workbench)** — built February–June 2026 (Canvas
  graphs, Agent Elements chat, Workbench/History/Volumes/Optimization/Settings
  shells; its biggest documented iteration is `v0.6.0`, 2026-06-17). Removed
  **2026-07-13** in `754effdb6` ("feat: Replace web frontend with terminal
  client"), replaced by `tools/fleet-tui`, which first appears the same day.
- **`/api/v1`** — the versioned REST surface grew through 2026 (`/api/v1/info`
  by 2026-05-16, `/api/v1/evaluations` by 2026-06-26, BYOK
  `/api/v1/runtime/settings` by 2026-06-29). Removed in the **2026-07-13**
  cutover; the coordinated Session/Turn contract (`/api/sessions/{id}/turns`,
  from `441488470` on 2026-07-13) replaced it.
- **WebSocket execution** — chat streaming ran over WebSockets from at least
  March 2026 (`d610b620e`, "WS-first chat") through June (`e53c04117`,
  RuntimeEvent consolidation). Removed **2026-07-13** with the cutover,
  replaced by SSE (`2b0e9b507`, 2026-07-17, switched to native FastAPI SSE).
- **The Modal runtime substrate** — the original `rlm-dspy-modal` execution
  backend from **2026-02-06**. Removed **2026-04-25** in `v0.5.0`, which made
  Daytona the only supported substrate.
- **The parallel foundation package ("clean backend")** — a full second
  backend built alongside the legacy one in **July 2026**, promoted to
  mainline by the `71e792710` exit-bar commit on **2026-07-13**
  (`a36b25605`). The legacy path (ReAct `FleetAgent`,
  `legacy_agent_runtime`, hosted Neon Auth tenancy) was retired with it.
- **The legacy ReAct agent runtime** — `FleetAgent`, the ReAct-based core of
  `v0.5.0` (**2026-04-25**). Replaced **2026-07-13** by one fresh native
  `dspy.RLM` per Turn; remaining compatibility shims were removed
  **2026-07-22** (`ffacff706`) and **2026-08-12** (`368f6537c`).
- **The classic terminal renderer** — an earlier `terminal/chat.py`
  Rich-based client (present since the 0.4.x era) was superseded by the
  "canonical Deno and Ink terminal workflow" (**2026-07-14**, `4f30be64d`)
  and then by the current pi-tui scrollback client (**2026-07-18**,
  `b482ab462`).
- **The FastAPI Cloud deploy workflow** — added **2026-04-28/29**
  (`09e8b7263`, `9b68296ad`, with an `asgi.py` entrypoint and Entra
  settings); removed **2026-08-15** (`821610c6c`, PR #441) as the project
  settled on the BYOK local model.
- **MIPROv2** — added as an optional optimizer in `v0.5.50` (**2026-06-11**),
  removed **2026-06-17** in `v0.6.0`, which made GEPA the sole public
  optimizer.
- **Dev planning docs** (`TODOS.md`, `IMPLEMENTATION_PHASES.md`, `PLANS.md`)
 — tracked through the 0.7 cycle, moved local-only **2026-07-19**
  (`1ee32e5c2`), deleted **2026-08-15** (`cb6cf6666`).

## Major rewrites

The rewrites here each moved dozens of files or removed a whole surface.

- **The 0.5.0 Daytona reset (March–April 2026).** The backend was reshaped
  from a multi-substrate hosted-worker's platform to a Daytona-only workbench
  with a DSPy ReAct core. Shipped as `v0.5.0` on **2026-04-25** after the
  heaviest April on record.
- **The RLM-native backend cutover (2026-07-11 to 2026-07-13).** A parallel
  backend was written alongside the legacy one, gated by the B1–B10 exit-bar
  chain on **2026-07-12**, and swapped in on **2026-07-13**
  (`71e792710`, 52 files, +3166/−1427; `a36b25605`). Same-day deletions took
  out the web frontend, `/api/v1`, WebSocket execution, and the legacy agent
  — the largest single-day removal in repo history.
- **The DSPy 3.3.0 migration (June–August 2026).** Fleet replaced its local
  DSPy monkeypatches with the upstream `3.3.0b1` pin on **2026-06-11**
  (`v0.5.50`), then finalized against the released `3.3.0` on **2026-08-15**
  (`v0.7.0`), adopting `max_iters` verbatim with no adapter layer
  (`55c480c86`).
- **The durability chain (July 2026–August 2026).** Starting with the B1–B10
  exit-bar work on **2026-07-12** (Workspace Volume Scope, Turn Commit
  ordering, DB-backed coordination) and continuing through August: session
  CRUD (**2026-08-09**), memory candidates, the memory promotion outbox
  (**2026-08-17**, P23). This is the slow-motion rewrite that turned the
  cutover backend crash-recoverable.
- **The canonical events redesign (P24, 2026-08-17).** PR #463
  (`1ca471b34`) closed the event vocabulary in `events/canonical.py` and
  replaced the TUI's per-source reducers with one source-agnostic
  `turn-reducer.ts`; both SSE and durable reload projections now adapt into
  the canonical kinds.
- **The P19–P25 ownership chain (2026-08-17).** Seven PRs (#459–#466) in one
  day redrew ownership boundaries across composition, chat, persistence,
  daytona, and events, ending with the frozen architecture in #464. Nothing
  else in the tree changed hands that quickly on record.

## Growth trajectory

The repository never grew monotonically; it grew in bursts, then deleted
itself down again.

- **Tag cadence.** Thirty-two tags in about 27 weeks. `v0.1.0` on
  **2026-02-07**, three tags in the first week, sixteen tags in the 0.4.x
  family (**2026-02-12 to 2026-03-26**), then roughly one minor line per
  month: 0.5.x in **April–June 2026** (eight tags), 0.6.x in **June–July
  2026** (two tags), 0.7.x on **2026-08-15** (two tags the same day).
- **Commit volume by month.** Feb 466, Mar 557, **Apr 564** (peak), May 80
  (the pause before 0.6), Jun 220, Jul 345 (cutover month), Aug 201 in the
  first seventeen days alone — about 2,433 commits total at the time of
  writing.
- **Directory arrivals.** `src/`, `tests/`, `docs/`, and `.github/workflows/`
  all exist by **2026-02-07/08**. The Daytona code moves from
  `integrations/daytona/` (0.5.0 era, April 2026) to the exclusive
  `src/fleet_rlm/daytona/` boundary, which first appears **2026-07-09**
  (`a2c7e374c`). `tools/fleet-tui/` arrives **2026-07-13**. `tests/live/`
  arrives **2026-07-11** (`93c3c38b0`), ahead of the live Daytona MVP proof
  on 2026-07-17.
- **The rhythm.** Roughly: build a product (Feb–Mar), decide what it is
  (April), stabilize the substrate (May–Jun), delete half of it and rebuild
  the other half (July), then certify and freeze it (August). Whether that
  pace is a methodology or an accident the changelog does not say.
