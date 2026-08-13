# Skills and profiles
Active contributors: Zachary BENSALEM


Skills are bundled, model-facing product workflows exposed through bounded discovery metadata. Profiles are named runtime policies in `config/fleet.toml` that select the provider, model, recursion, and tracing settings for a Run. A Turn resolves zero to four exact Skill selections against an immutable catalog, and runs under the Profile chosen by `[config] default_profile`.

## Purpose

Skills give the RLM a bounded, trusted surface of instructions and resources without letting it register executable host tools. Profiles make runtime configuration explicit and policy-driven: only environment variables referenced by the selected Profile supply secrets or endpoints, and ambient selectors such as `FLEET_CONFIG_PROFILE` are ignored. The two primitives meet at Turn input, where `SkillSelectionRef` entries and the active Profile shape the fresh RLM for that Turn.

## Object model

`src/fleet_rlm/skills/models.py` defines the Skill types:

- **SkillCard**: bounded discovery metadata only: `id` (a stable UUID derived by `stable_skill_id`), `name`, `description` (max 512 chars), `version`, `resources_available`, and up to 8 `affordances`.
- **SkillSelectionRef**: a version-pinned selection (`id` + `expected_version`) persisted with a Turn input.
- **SkillResource**: one explicitly declared UTF-8 resource (`path`, `media_type`, `content`).
- **SkillDefinition**: the trusted host-only definition: `card`, `instructions`, `resources`, an optional `signature`, and `allowed_tools` (capability guidance only).
- **ResolvedSkills**: the deterministic result of exact Skill selection.

`src/fleet_rlm/skills/catalog.py` builds the immutable `SkillCatalog` from bundled manifests in `src/fleet_rlm/skills/bundled/`. The five bundled Skills are `dspy-rlm`, `long-context`, `workspace-files`, `data-analysis`, and `report-builder`. `src/fleet_rlm/skills/signatures.py` validates the `data-analysis` host Signature binding.

Profiles live in `config/fleet.toml`. The active one is selected by `[config] default_profile`. Bundled profiles include `daytona`, `daytona-recursive` (the default, with `recursion_enabled = true`), `daytona-managed`, `daytona-bench`, and `daytona-bench-40`. Each profile declares `[profiles.<name>.runtime]`, `[profiles.<name>.llm.root]`, `[profiles.<name>.llm.sub]`, optional `[profiles.<name>.rlm]` recursion tuning, and `[profiles.<name>.mlflow]` tracing. `src/fleet_rlm/config.py` resolves the required profile and referenced environment variables; `src/fleet_rlm/config_policy.py` and the loopback-only `/api/settings` routes edit non-secret policy for the next restart.

## Where it appears

| System | Appearance |
| --- | --- |
| Discovery surface | Skill Cards passed as bounded system context into every Signature (`src/fleet_rlm/skills/catalog.py`). |
| Turn input | Version-pinned `SkillSelectionRef` entries persisted in `TurnInput` (`src/fleet_rlm/sessions/models.py`). |
| Routes | Skill catalog route in `src/fleet_rlm/api/routes/skills.py`; settings routes in `src/fleet_rlm/api/routes/settings.py`. |
| Execution | `RLMExecutionSpec` builds explicit host-owned `dspy.Tool` objects from the selected Skills. |
| Durable parts | `SkillPart` records activation or load phases in committed Turns (`src/fleet_rlm/sessions/committed_turn.py`). |
| Configuration | Profile resolution in `src/fleet_rlm/config.py` from `config/fleet.toml`. |

## How Skills load

```mermaid
graph LR
    T[Turn input] --> S[SkillSelectionRef<br/>version-pinned]
    S --> C[SkillCatalog<br/>src/fleet_rlm/skills/catalog.py]
    C --> D{explicit selection?}
    D -->|yes, up to 4| P[Preload selected Skills]
    D -->|no| L[progressive load_skill, up to 4]
    P --> I[ResolvedSkills: instructions + resources]
    L --> I
    I --> R[RLMExecutionSpec: host tools]
```

Invariants: the catalog is immutable and keyed by stable UUID; bundled Skills never register executable tools themselves; and a selection mismatch (unknown id or version) fails closed with `InvalidSkillSelectionError`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/skills/models.py` | Skill Card, selection, resource, and definition types. |
| `src/fleet_rlm/skills/catalog.py` | Immutable bundled Skill catalog and manifest loading. |
| `src/fleet_rlm/skills/bundled/` | The five bundled Skill manifests and resources. |
| `src/fleet_rlm/skills/signatures.py` | Host Signature validation for the data-analysis Skill. |
| `src/fleet_rlm/config.py` | Strict profile and env-var resolution. |
| `src/fleet_rlm/config_policy.py` | Non-secret policy editing for restart. |
| `config/fleet.toml` | Bundled Profiles and defaults. |

See also [Skills](systems--skills) and [Configuration](systems--configuration) for implementation depth.
