# Lore

fleet-rlm is about six months old, stretching from a first commit on 2026-02-06 to the 0.7.0 release on 2026-07-17. In that time it grew from a small DSPy experiment into a backend-first recursive-language-model workbench, shed a full web frontend, and cut over to a clean-room backend. This history is drawn from git history, the tags v0.1.0 through v0.6.2 (plus the 0.7.0 entry in `CHANGELOG.md`), and version bumps in `pyproject.toml`.

## Eras

### Era 1: The rlm-dspy-modal experiment (2026-02-06 to 2026-02-07)

The first commit, a2fc51a4 on 2026-02-06, "Implement rlm-dspy-modal Python package and Typer CLI", introduced a small package under a different name: rlm-dspy-modal. Within a day, the project was renamed and republished: d54cc645 on 2026-02-07 is "chore: prepare fleet-rlm for PyPI release", and c3de2f3a the same day re-landed content as "Initial commit with fleet-rlm content". Tag v0.1.0 was cut on 2026-02-07. February closed with 466 commits, an unusually dense opening month.

### Era 2: Rapid early series, 0.3 and 0.4 (2026-02-09 to 2026-04)

v0.3.0 landed on 2026-02-09 and v0.4.0 on 2026-02-12. The 0.4 line then went through a long parade of patch and pre-release versions (0.4.1 through 0.4.9, then 0.4.92 through 0.4.99, per the version history in `pyproject.toml`), suggesting a period of fast iteration where releases were cut freely. This era brought the first web frontend work (a Zustand WebSocket store landed 2026-02-20 to 2026-02-21) and began routing chat through Daytona (177c94fb, 2026-03-14, "route pilot chat through the shared runtime"). March and April 2026 sustained the pace: 557 and 564 commits respectively.

### Era 3: The 0.5 series and test-suite reckoning (2026-04-25 to 2026-05)

v0.5.0 was tagged on 2026-04-25 alongside a broad Pydantic schema push for the web API. The 0.5 line ran through 0.5.31 and 0.5.40 before reaching 0.5.50. A turning point came on 2026-05-23 with 82bbc5a6, "test: characterize src/fleet_rlm — contract baselines, rewritten test suite, and 0.5.40 cleanup (#267)", which appears to mark a deliberate shift from feature velocity to locking down behavior with characterization tests. May was the slowest month in the repo's history (80 commits), consistent with consolidation rather than growth.

### Era 4: The clean-backend cutover (June to mid-July 2026)

v0.6.0 was tagged on 2026-06-19, and on 2026-06-20 the old web frontend began to be dismantled while auth consolidated onto Neon Auth. Streaming was consolidated on a canonical `RuntimeEvent` model (e53c0411, 2026-06-13), and the WebSocket runtime was decoupled from chat preparation (fe0e020f, 2026-07-07). v0.6.2 (tagged 2026-07-03) added BYOK encrypted credential storage. The decisive event of the era was 71e79271 on 2026-07-13, "Restore clean-backend exit-bar invariants", the commit `AGENTS.md` names as the point where the parallel foundation package became the canonical `src/fleet_rlm/` backend with no compatibility runtime. The same day, 754effdb "Replace web frontend with terminal client" deleted the web UI entirely, leaving the pi-tui terminal as the only maintained client. A direct consequence: the legacy chat endpoint, `/api/v1` surfaces, and WebSocket transport were all removed.

### Era 5: dev-0.7, Daytona depth, and MLflow (2026-07-17 onward)

The 0.7.0 release on 2026-07-17 shipped the credentialed Daytona-backed MVP proof. The following two weeks concentrated on Daytona infrastructure (snapshot upgrades, Workspace Volume, durable Workspace Memory tools, all on 2026-07-27), a native JSON adapter per Turn (42dea081, 2026-07-24), and Databricks MLflow tracing, which landed fail-soft and off by default (capped by f7fa3718 on 2026-07-29, "gate MLflow tracing, decompose Turn preparation, trim settlement latency"). Repo policy also centralized into `config/fleet.toml` on 2026-07-27 (0ea770b0).

## Longest-standing features

Several files have survived, in continuous use, since the rename on 2026-02-07: `pyproject.toml`, `README.md`, `Makefile`, `AGENTS.md`, and `src/fleet_rlm/cli.py` (added as d54cc645, 2026-02-07, during the PyPI rename). The Typer CLI from the rlm-dspy-modal prototype thus appears to be the oldest still-serving subsystem, predating the FastAPI app by over two months (`src/fleet_rlm/api/app.py` first appears 2026-04-25).

## Deprecated features

- Web frontend (`src/frontend/`): built up from 2026-02-20, removed 2026-07-13 in 754effdb in favor of the terminal client in `tools/fleet-tui/`.
- `/api/v1` REST surface and WebSocket streaming: removed during the dev-0.7 cutover in July 2026; turns now stream typed `RuntimeEvent` values over SSE.
- Legacy top-level chat endpoint: removed with the same cutover.
- Legacy terminal renderer: replaced by the native-scrollback monochrome operator timeline in mid-July 2026 (b482ab46, 2026-07-18).
- Entra auth: removed 2026-06-20 (ae9b8937) in favor of Neon Auth.
- Legacy agent and HITL stub modules: removed 2026-04-21.

## Major rewrites

The defining rewrite is the foundation cutover confirmed at 71e79271 (2026-07-13): the backend was rebuilt as a clean `src/fleet_rlm/` package behind explicit composition, with the exit-bar evidence from the 2026-05-23 characterization-test campaign (82bbc5a6) serving as the safety net. The frontend removal on the same day makes it the single largest combined deletion-and-replacement in repo history.

## Growth trajectory

Commit volume front-loaded the project: over half of all commits on `origin/main` landed by end of April 2026. After the May lull, activity resumed at a steadier, smaller clip (220 commits in May-June window month of June, 36 in July through the 29th), while per-commit weight grew: recent commits are fan-out touches across daytona, runtime, and observability rather than new-package sprawl. The codebase appears to be transitioning from expansion to hardening.
