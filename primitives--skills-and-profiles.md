# Skills and profiles

Skills are immutable, versioned instruction bundles the operator pins onto a Turn. Profiles are named TOML policy sections that resolve every runtime setting, endpoint, and secret reference for one process.

## Skill

The immutable bundled types live in `src/fleet_rlm/skills/models.py`:

- `SkillCard` is bounded discovery metadata: id, a safe kebab-case name of at most 64 characters, a printable description of at most 512 characters, a version string, and a `resources_available` flag. Cards never carry instructions or resource bodies.
- `SkillDefinition` is the trusted host-only form: the card plus instructions text, a frozen mapping of `SkillResource` entries, and an optional custom `dspy.Signature`. The card's resource flag must agree with the actual resources.
- `SkillResource` is one explicitly declared UTF-8 file with a clean relative POSIX path (no absolute paths, no `..`).
- `ResolvedSkills` is the deterministic selection result: bounded cards, the selected definitions, their instructions, and the optional signature.

Selection is exact and version-pinned. A `SkillSelectionRef` pairs the Skill id with an `expected_version`, and `stable_skill_id` keeps ids stable across catalog builds. Up to 4 unique selections are allowed per TurnInput, and a mismatch between stored expectations and the catalog is a hard failure rather than a silent upgrade. Instructions and resources load progressively: cards ride into the model prompt while bodies are read only when requested, and bundled Skills never register executable tools. The static in-memory bundled catalog (including `dspy-rlm`) is installed once at application startup; the retained `SkillRow` SQL table in `src/fleet_rlm/persistence/models.py` is legacy and not the active store. Runtime execution uses explicit host-owned `dspy.Tool` objects through a typed `RLMExecutionSpec`.

## Profile

Runtime policy is required from `config/fleet.toml`; `[config] default_profile` names the single active profile. Resolution is strict in `src/fleet_rlm/config.py`: the `Settings` model and its `LLMRoleSettings` (separate root and sub model roles, each with model id, an `api_key_env` variable reference, optional base URL, and bounded values such as max tokens and reasoning effort) are built only from that profile. Only environment variables explicitly named by the policy supply secrets or endpoints; ambient selectors like `FLEET_CONFIG_PROFILE` and `FLEET_RUN_ENVIRONMENT` are deliberately ignored so stale deployment values cannot override policy. Secrets use `SecretStr`, so public dumps never expose plaintext. The loopback-only `/api/settings` routes can edit non-secret TOML policy for the next restart and never return referenced secret values.

## Where they surface

Skill selections persist on the [TurnInput](primitives--sessions-and-turns) and appear as `skill` parts (activated or loaded) in the CommittedTurn, letting clients replay exact evidence of which bundled version the run used. Profile selection decides the run environment (`daytona` or `deno`), database URL, Daytona mounts, model wiring, and whether optional MLflow tracing is enabled. For deeper mechanics see [Skills](systems--skills) and [Configuration](systems--configuration).
