# Skills and profiles
Active contributors: Zachary BENSALEM

## Purpose

A **Skill** is a trusted, versioned instruction package discovered through a
bounded Skill Card and loaded progressively by the host. A **profile** is the
explicit TOML runtime policy that selects the Run Environment, model roles,
limits, and declared environment references. Neither is caller-supplied
executable code or an ambient environment override.

## Key abstractions

| Abstraction | Responsibility |
| --- | --- |
| `SkillSelectionRef` | Exact UUID plus expected version persisted in Turn input and included in its fingerprint. |
| `SkillCard` | Bounded discovery identity, name, description, version, resources flag, and affordances. |
| `SkillDefinition` | Host-retained validated instructions, declared resources, and optional code-owned Signature binding. |
| `SkillCatalog` | Immutable stable-ID catalog used as the selection authority. |
| `ResolvedSkills` | Deterministic selected cards, instructions, resources, and at most one validated Signature. |
| `ProfileEnvironmentContract` | Non-secret facts derived from one selected TOML profile and its explicit environment names. |
| `Settings` / `LLMRoleBundle` | Fully resolved runtime limits and separate Root/Sub model role policy with secret values protected. |

## Invariants

- The bundled catalog is immutable and host-owned. Current bundles are
  `data-analysis`, `dspy-rlm`, `long-context`, `report-builder`, and
  `workspace-files`; identity is a stable UUID derived from the Skill name.
- Discovery exposes only bounded Cards. Full `SKILL.md` instructions and
  declared UTF-8 resources load progressively. Skill Markdown cannot register
  host Tools; executable capabilities remain fixed host-owned `dspy.Tool`
  bindings.
- Turn requests select zero to four unique Skills by exact ID and expected
  version. Resolution fails closed for an unknown ID, version mismatch, or
  malformed resource. At most one selected Skill may supply a validated
  custom DSPy Signature.
- Names, versions, affordances, descriptions, and resource paths have strict
  formats. Resource paths are relative POSIX paths with no traversal,
  absolute path, symlink, or undeclared-body escape.
- `config/fleet.toml` is required and `config.default_profile` chooses the
  profile. Defaults merge with the selected profile; ambient
  `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` do not select policy.
- Profiles expose only the public `daytona` Run Environment. Provider tokens,
  base URLs, database URLs, and optional MLflow values resolve only through
  environment names explicitly declared by the selected policy. Secret values
  are held as protected settings and never become client-facing context.
- Runtime limits, heartbeat/staleness constraints, recursion policy, and
  Root/Sub model roles are policy values. Missing prerequisites fail closed;
  private deterministic test composition is not a public fallback profile.

## Related pages

- [Domain primitives](primitives)
- [Sessions and Turns](primitives--sessions-and-turns)
- [Turn pipeline](systems--turn-pipeline)
- [Skills system](systems--skills)
- [Configuration](systems--configuration)
- [Turn execution](features--turn-execution)
- [Runtime profiles](features--profiles-and-policy)

## Key source files

| Source | Role |
| --- | --- |
| `src/fleet_rlm/skills/models.py` | Immutable Skill selection, Card, Definition, Resource, and resolution values. |
| `src/fleet_rlm/skills/manifest.py` | Strict manifest and resource-path parsing. |
| `src/fleet_rlm/skills/catalog.py` | Stable IDs and immutable bundled catalog construction. |
| `src/fleet_rlm/skills/resolver.py` | Exact selection/version resolution and bounded loading. |
| `src/fleet_rlm/skills/signatures.py` | Code-owned custom Signature validation and binding. |
| `src/fleet_rlm/chat/run_preparation.py` | Skill selection validation and execution-context preparation. |
| `src/fleet_rlm/config.py` | TOML policy validation, profile resolution, and secret-safe settings. |
| `config/fleet.toml` | Required non-secret runtime profile policy. |
| `tests/unit/backend/test_skill_manifest.py` | Manifest, catalog, resource, and binding contracts. |
| `tests/contracts/backend/test_runtime_profiles.py` | Explicit profile and environment-selection contracts. |
