# Lore

A source-backed timeline of Fleet RLM from its first package commit on
2026-02-06 through `origin/main` on 2026-09-04. Historical substrate and
frontend references describe deleted eras, not supported current behavior.
For the current static snapshot see [By the numbers](by-the-numbers).

## Eras

### Era 1: the first package (February 2026)

- **2026-02-06** — The first commit (`a2fc51a4d`) creates the original
  Python package and Typer CLI.
- **2026-02-07** — The repository takes the Fleet RLM name, publishes
  `v0.1.0`, and adds its first complete documentation and CI surfaces.
- **2026-02-09 to 2026-02-12** — Early 0.3 tags land, followed by `v0.4.0`
  and the changelog convention.

### Era 2: the web workbench (February–June 2026)

The 0.4.x line explored a React workbench, graph and timeline views, and
multiple chat transport shapes. The WebSocket-first experiment in March was
itself later replaced. This period established the product vocabulary and
test discipline, but most of its runtime packaging did not survive the July
cutover.

### Era 3: Daytona becomes the substrate (April–June 2026)

- **2026-04-25** — `v0.5.0` declares Fleet RLM a Daytona-only recursive
  workbench and removes the earlier multi-substrate execution surface.
- **2026-04-27 to 2026-06-29** — The project adds benchmark and optimization
  experiments, hardens the Agent Elements workbench, and briefly develops
  hosted multi-tenant settings before the later local-first reset.
- **2026-06-11** — The project begins its move from local DSPy compatibility
  code to the upstream pinned DSPy contract.
- **2026-06-17** — `v0.6.0` ships the full Workbench sidepanel and leaves GEPA
  as the supported optimizer.

### Era 4: the RLM-native cutover (July 2026)

- **2026-07-07** — The clean execution seam appears: typed Turn streaming,
  an execution backend, and a public SSE route.
- **2026-07-11 to 2026-07-12** — Persistence, typed process configuration,
  Workspace Volume scope, Turn commit ordering, database-backed coordination,
  and fail-closed lifespan composition are assembled into the exit-bar chain.
- **2026-07-13** — The clean backend becomes mainline
  (`71e792710`, `a36b25605`). The web frontend, legacy transport surfaces,
  and legacy agent path are removed; `tools/fleet-tui/` becomes the supported
  client.
- **2026-07-15 to 2026-07-24** — Local scope is simplified, native Session
  History tooling lands, the live Daytona MVP is proven, the pi-tui client
  gains scrollback, and `config/fleet.toml` introduces policy-driven runtime
  configuration.

### Era 5: durability and recursive execution (August 2026)

- **2026-08-03** — Native per-iteration RLM deltas begin projecting through
  the public stream and TUI.
- **2026-08-09 to 2026-08-12** — Workspace Memory lifecycle, Session and
  project-root CRUD, bounded recursive fan-out, the packaged Workspace Agent,
  and the synchronous Daytona bridge are hardened.
- **2026-08-15** — `v0.7.0` and `v0.7.1` pin the final upstream DSPy contract
  used at that point, adopt `max_iters` directly, enable policy-driven
  tracing, and add Python 3.13 CI.
- **2026-08-17** — The ownership chain consolidates composition, provider
  leases, claimed Runs, Workspace Agent installation, Memory promotion,
  canonical events, and the TUI reducer. Recursive child RLM execution is
  enabled behind the bounded policy.
- **2026-08-29** — `v0.7.5` establishes the versioned Session-state contract,
  canonical committed History input, Session-scoped RLM reuse, one execution
  lane per Session, and current durable cleanup behavior.
- **2026-09-04** — `v0.7.6` reduces RLM and Daytona broker overhead with pooled
  HTTP, bounded long-polling, tighter budgets, and bounded execution metrics.
  The committed runtime policy now uses the Databricks DeepSeek Root/Sub model
  pair through the configured MLflow-compatible gateway.

## Longest-standing artifacts

The repository rewrote most product code, but several project artifacts span
nearly its entire history:

- `pyproject.toml` dates to **2026-02-07** and remains the dependency,
  packaging, and tool-policy authority.
- `Makefile` dates to **2026-02-07** and still provides the primary validation
  lanes.
- `README.md`, `docs/`, `tests/`, and the CLI lineage also survive from the
  early repository, although their implementations and contracts changed.
- `CHANGELOG.md` dates to **2026-02-12** and records the repeated cutovers.

## Deprecated eras

The current repository intentionally does not support the earlier Web
frontend, versioned legacy API, WebSocket execution path, original
multi-substrate runtime, legacy ReAct agent, or hosted deployment workflow.
They are useful historical context for reading the commit history, not
integration points for new code.

The current replacements are:

- the Session/Turn API and SSE stream;
- one fresh native `dspy.RLM` per Turn, with bounded Session reuse where the
  fingerprint is compatible;
- the terminal client under `tools/fleet-tui/`;
- Daytona as the only production provider boundary;
- `config/fleet.toml` as the runtime policy authority.

## Major rewrites

- **Daytona reset, April 2026:** the execution substrate became Daytona-only.
- **RLM-native cutover, July 2026:** a parallel backend became mainline and
  retired the web and legacy execution surfaces.
- **DSPy contract migration, June–August 2026:** Fleet moved to the upstream
  certified DSPy release and native `max_iters` semantics.
- **Durability chain, July–August 2026:** Session History, Run claims,
  Workspace Volume scope, Memory promotion, provider leases, and canonical
  events were unified under explicit ownership.

The project’s recurring pattern is visible in the history: prototype a
surface, put its ownership contract under test, then remove it decisively when
the contract no longer serves the product.
