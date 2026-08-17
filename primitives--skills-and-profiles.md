# Skills and profiles

Active contributors: Zachary BENSALEM, Zochory

## Purpose

Two configuration-shaped domains: the bundled Skill catalog
(`src/fleet_rlm/skills/`) and the TOML runtime profiles
(`config/fleet.toml`). This page is a type catalog of what each carries;
loading, progressive disclosure, and policy resolution are in
[skills](systems--skills), [configuration](systems--configuration),
and [skills progressive disclosure](features--skills-progressive-disclosure).

## Skill types

| Type | File | Description |
|------|------|-------------|
| `SkillSelectionRef` | `src/fleet_rlm/skills/models.py` | Version-pinned selection persisted with a Turn input: `(id: UUID, expected_version: str)`, version shape-validated. |
| `SkillCard` | `src/fleet_rlm/skills/models.py` | Bounded discovery metadata the model sees: `id`, `name` (kebab-case, ≤64 chars), `description` (≤512 chars), `version`, `resources_available`, up to 8 deduplicated `affordances` (≤32 chars each). |
| `SkillResource` | `src/fleet_rlm/skills/models.py` | One declared UTF-8 resource: relative root-cleaned `path`, `media_type`, `content`. |
| `SkillDefinition` | `src/fleet_rlm/skills/models.py` | Trusted host-only definition: card plus `instructions`, resource map, optional custom `dspy.Signature`, and `allowed_tools` (capability guidance only; runtime authorization is host-owned). |
| `ResolvedSkills` | `src/fleet_rlm/skills/models.py` | Deterministic result of exact selection: cards, full definitions, instructions, and the optional merged Signature. |
| `SkillManifest` | `src/fleet_rlm/skills/manifest.py` | Validated manifest parsing: `name`, `description`, `version`, `compatibility` (≤256 chars), `affordances`, `allowed_tools` (≤32 entries), `resources`, `instructions`. Unknown YAML fields are rejected. |

A Skill card, then, carries id, name, description, version, resource
availability, and affordances. Trust metadata (`trust`) surfaces only in the
`SkillActivated` runtime event / `SkillAssistantPart` when a Skill is activated
during a Turn, not in the card itself. Activation is the "progressive
disclosure" step: cards first, instructions and resources on demand; bundled
Skills never register executable tools.

## Profile blocks in `config/fleet.toml`

Settings are strict TOML-profile values resolved from `config/fleet.toml`;
`[config] default_profile` selects one, currently `daytona-recursive`. Every
profile carries:

- `[profiles.<name>.runtime]` — the run environment, `environment = "daytona"` for all shipped profiles
  (the credential-free deterministic composition is private-test only).
- `[profiles.<name>.llm.root]` and `[profiles.<name>.llm.sub]` — flat LLM
  profile per role: `model`, `api_key_env`, `base_url_env`, `max_tokens`,
  `cache`, `reasoning_effort`, and (sub) `temperature`. Secrets come from the
  named environment variables only.
- `[profiles.<name>.mlflow]` — tracing flags: `tracing_enabled`, plus either a
  local `tracking_uri` (e.g. `http://127.0.0.1:5001`) or Databricks-managed
  `tracking_uri = "databricks"` with `*_env` references for experiment, trace
  catalog/schema/table, and SQL warehouse.
- Optional `[profiles.<name>.rlm]` overrides of `[defaults.rlm]` limits
  (`max_iters`, recursion budgets, `verbose`), and optional
  `[profiles.<name>.posthog]` analytics switches.

Shipped profiles:

| Profile | Purpose | Notable policy |
|---------|---------|----------------|
| `daytona` | Baseline single RLM | local MLflow at `127.0.0.1:5001` |
| `daytona-recursive` | Default; bounded child RLMs | `rlm.recursion_enabled = true` |
| `daytona-managed` | Databricks-managed MLflow/Lakebase | `tracking_uri = "databricks"`, env-referenced tracing resources |
| `daytona-bench` | Prime Oolong benchmark | tracing and PostHog off, `verbose = false` |
| `daytona-bench-40` | Longer benchmark runs | benchmark policy plus `max_iters = 40` |

Shared `[defaults.*]` blocks carry host policy each profile inherits:
runtime (`turn_timeout_seconds = 1800`, `max_active_daytona_leases = 8`,
heartbeat/stale windows), RLM budgets (`max_iters = 20`, `max_llm_calls = 50`,
recursion caps), storage caps (10 MiB upload/url/artifact), Daytona snapshot and
volume names, MLflow sampling, and logging. Only environment variables named by
the policy may supply secrets; ambient selector variables are ignored.

## Integration points

- Selected Skills pin into `TurnInput.skill_selections` and Replay; see
  [sessions and turns](primitives--sessions-and-turns).
- Skill activation/loading projects into the `skill` canonical event and the
  `SkillAssistantPart`; see [runtime events](primitives--runtime-events).
- Profile fields drive composition at startup; see
  [composition](systems--composition).

## Entry points for modification

- New bundled Skill: add a manifest + instructions resource; the catalog binds
  optional Signatures without redeclaring cards.
- New profile: copy a `[profiles.*]` block in `config/fleet.toml`, keep the
  flat `llm.root`/`llm.sub` shape, and name every secret through `*_env`.
  Non-secret edits go through the loopback-only settings API
  (`src/fleet_rlm/config_policy.py`) and apply after restart.

## Key source files

| File | Role |
|------|------|
| `src/fleet_rlm/skills/models.py` | Skill card/definition/selection types |
| `src/fleet_rlm/skills/manifest.py` | Manifest parsing and validation |
| `config/fleet.toml` | Shipped defaults and five profiles |
| `src/fleet_rlm/config.py` | Strict profile resolution (implementation) |
