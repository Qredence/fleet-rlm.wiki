# Skills and profiles
Active contributors: Zachary BENSALEM, Zochory


## Purpose

This page covers two shared value families: bundled Skill definitions under
`src/fleet_rlm/skills/` and the runtime policy profile selected from
`config/fleet.toml`. Skill loading is described in [Skills](systems--skills);
policy resolution is described in [Configuration](systems--configuration).

## Skill types

| Type | File | Description |
| --- | --- | --- |
| `SkillSelectionRef` | `src/fleet_rlm/skills/models.py` | Version-pinned `(id, expected_version)` selection stored with a Turn input. |
| `SkillCard` | `src/fleet_rlm/skills/models.py` | Bounded discovery metadata exposed before instructions are loaded. |
| `SkillResource` | `src/fleet_rlm/skills/models.py` | One declared relative resource with media type and UTF-8 content. |
| `SkillDefinition` | `src/fleet_rlm/skills/models.py` | Trusted host-side card, instructions, resources, optional Signature, and tool guidance. |
| `ResolvedSkills` | `src/fleet_rlm/skills/models.py` | Deterministic result of exact selection and progressive loading. |
| `SkillManifest` | `src/fleet_rlm/skills/manifest.py` | Strict manifest parsed from bundled `SKILL.md` resources. |

The catalog is built by `src/fleet_rlm/skills/catalog.py`. Cards expose bounded
metadata first. `load_skill` can reveal instructions and resources only for an
authorized selection. Bundled Skills do not register arbitrary executable host
tools.

## Profile values

`config/fleet.toml` has `[config]`, `[defaults]`, and `[profiles]` tables.
`config.default_profile` selects the active profile. The current committed
document declares one profile, `daytona-recursive`, with an empty override
table. The effective values therefore come from `[defaults]`.

The effective policy includes:

- `[defaults.runtime]`: Daytona execution, a 1,800-second Turn timeout, eight
  active Daytona leases, ten-second heartbeats, and a 60-second stale window.
- `[defaults.llm.root]` and `[defaults.llm.sub]`: the
  `databricks-deepseek-v4-flash-0731` model, `DATABRICKS_TOKEN`, and
  `FLEET_LLM_BASE_URL`.
- `[defaults.rlm]`: 12 root iterations, 32 root LM calls, bounded output, four
  reserved child calls, and five-way child concurrency.
- `[defaults.storage]` and `[defaults.daytona]`: the `.fleet_rlm` data root,
  10 MiB byte caps, `FLEET_DATABASE_URL`, `FLEET_DAYTONA_API_KEY`,
  `fleet-rlm-python313-v5`, `fleet-volume`, and
  `/home/daytona/fleet`.
- `[defaults.mlflow]` and `[defaults.posthog]`: local MLflow tracing and
  policy-controlled analytics.

The profile matrix in `docs/reference/profile-matrix.md` is generated from the
same TOML file. A local operator can change non-secret policy, including
`default_profile` when multiple profiles exist, through the loopback
`/api/settings` surface. Changes apply after restart.

## Integration points

- `src/fleet_rlm/chat/capability_preparation.py` resolves selected Skills into
  the per-Turn execution specification.
- `src/fleet_rlm/rlm/program.py` combines selected Skill instructions and the
  optional custom Signature with the Root RLM contract.
- `src/fleet_rlm/config/loader.py` resolves the policy into `Settings` and a
  `ProfileEnvironmentContract`.
- [Progressive Skill disclosure](features--skills-progressive-disclosure)
  covers the user-visible selection and loading behavior.

## Entry points for modification

- Add a bundled Skill with a manifest and resources under
  `src/fleet_rlm/skills/bundled/`, then validate it through the catalog tests.
- Change Skill schemas or selection validation in
  `src/fleet_rlm/skills/models.py`, `manifest.py`, and `resolver.py`.
- Change runtime policy in `config/fleet.toml` and update the generated profile
  matrix with `make profile-matrix`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/skills/models.py` | Skill cards, definitions, resources, and selections |
| `src/fleet_rlm/skills/manifest.py` | Strict `SKILL.md` manifest parsing |
| `src/fleet_rlm/skills/catalog.py` | Bundled catalog construction |
| `src/fleet_rlm/skills/resolver.py` | Exact selection and version resolution |
| `config/fleet.toml` | Effective runtime policy and profile declaration |
| `src/fleet_rlm/config/loader.py` | Profile resolution and environment contract |
