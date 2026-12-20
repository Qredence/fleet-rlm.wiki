# Skills

Active contributors: Zachary Bensalem

## Purpose

Skills are bundled SKILL.md workflows that give the agent specialized procedures and, where shipped code provides them, host-side tools. Fleet combines bundled skills from the repository, installed skills from Postgres, and project-scoped skills. Each turn pins explicit skills from picker choices, API fields, and leading `@skill` tokens, then runs a standalone DSPy router once to decide which remaining skills materially help. The [agent runtime](systems--agent-runtime) receives the selected instructions and allowed tools for the turn.

## Directory layout

- `backend/src/fleet_rlm/skills.py` — registry, parsing, validation, routing, calibration, host tools, rendering.
- `backend/src/fleet_rlm/db/skills.py` — installed-skill persistence.
- `backend/src/fleet_rlm/http/dependencies.py` — `_skill_registry` composing bundles, project skills, and installed skills.
- `backend/src/fleet_rlm/http/workspace.py` — `/skills`, skill detail, artifact install.
- `backend/src/fleet_rlm/http/projects.py` — project policy and owned skills.
- `backend/src/fleet_rlm/http/chat.py` — pin validation and project policy admission.
- `backend/src/fleet_rlm/http/turn_context.py` — per-turn routing and skill evidence.
- `backend/src/fleet_rlm/skill_revision_eval.py` — built-in skill revision benchmark.
- `backend/skills/*/SKILL.md` — bundled skills (`chart-visualization`, `data-analysis`, `document-extraction`, `pdf`, `recursive-synthesis`, `report-writing`, `scientific-computing`, `skill-creator`, `web-research`, `xlsx`, `workflows/evaluate-memory`).
- `backend/skills/web-research/scripts/host_tools.py` — bundled host tools.

## Key abstractions

| Abstraction | Location | Responsibility |
| --- | --- | --- |
| `SkillDefinition` | `backend/src/fleet_rlm/skills.py` | Parsed skill: name, description, body, source path, allowed tools, MCP servers, revision digest, availability. |
| `SkillRegistry` | `backend/src/fleet_rlm/skills.py` | Immutable sorted set of skills; loads bundled/installed, validates installs, filters availability, exposes pin aliases. |
| `SkillSelection` | `backend/src/fleet_rlm/skills.py` | Active skills, scores, allowed tools, pins, automatic availability, decision model. |
| `SkillRouter` | `backend/src/fleet_rlm/skills.py` | Batched standalone DSPy `Predict` router with per-skill Noul questions and thresholds. |
| `SkillCalibration` | `backend/src/fleet_rlm/skills.py` | Version 2 thresholds bound to criteria digest and exact decision model. |
| `select_skills` | `backend/src/fleet_rlm/skills.py` | Entry point returning a selection from pins and automatic routing. |
| `load_host_tools` | `backend/src/fleet_rlm/skills.py` | Loads host callables from a bundled skill's `scripts/host_tools.py`. |
| `render_active_skills` | `backend/src/fleet_rlm/skills.py` | Builds the `active_skills` string with a bounded preview. |
| `SkillRegistry.pin_names` | `backend/src/fleet_rlm/skills.py` | Maps pin names to skills and adds the bundled `spreadsheet-audit` alias for `xlsx`. |
| `unavailable_reason` | `backend/src/fleet_rlm/skills.py` | Reports why a skill cannot run (web tools need bundled skill and `TAVILY_API_KEY`). |

## How it works

```mermaid
flowchart TD
    Docs["Bundled SKILL.md files"] --> Reg["SkillRegistry.load"]
    Inst["installed_skills rows"] --> With["SkillRegistry.with_installed"]
    Proj["project_skills rows"] --> With
    Reg --> With
    With --> Pins["explicit_skill_pins<br/>API pins + leading @tokens"]
    Pins --> Avail["available_skills minus pins"]
    Avail --> Router["SkillRouter batched Predict<br/>Noul per skill"]
    Cal["skill_selector_path<br/>SkillCalibration"] --> Router
    Router --> Sel["SkillSelection"]
    Pins --> Sel
    Sel --> Tools["load_host_tools"]
    Sel --> Render["render_active_skills"]
    Sel --> Turn["agent.Workspace selection"]
```

### Registry, validation, and sources

`SkillRegistry.load(skills_dir, fallback_to_bundled=True)` reads `*/SKILL.md`, falls back to `bundled_skills_dir()` when `FLEET_SKILLS_DIR` yields none, and rejects duplicate names. Bundled parsing is strict: frontmatter must be YAML with nonempty `name` and `description`, `name` must be lowercase kebab-case up to 64 characters and match the directory, the body must be nonempty, and the file must be at most 64 KiB (`MAX_SKILL_BYTES`). `allowed_tools` (or `allowed-tools`) and `mcp_servers` accept lists or whitespace-separated strings. `revision` is the SHA-256 of the exact SKILL.md bytes.

Installed skills come from `installed_skills` (`backend/src/fleet_rlm/db/skills.py`): rows are inserted once per name, identical bytes are idempotent, and different bytes raise `InstalledSkillConflictError`. `parse_installed_skill` enforces the same strict rules and strips NUL bytes; its `path` is synthetic (`installed/<name>/SKILL.md`) so installed files are data only and can never resolve to bundled host tools. `with_installed` overlays documents, skipping invalid entries and names that collide with bundled skills or reserved aliases. `validate_install` rejects names in `pin_names()` (including `spreadsheet-audit`).

`_skill_registry` in `backend/src/fleet_rlm/http/dependencies.py` loads the base registry, then each request reads all `installed_skills` rows and, when a project is specified, the project's `ProjectSkill` rows, calling `with_installed`. Project skill documents therefore resolve only for that project.

The worker startup loads the registry from `FLEET_SKILLS_DIR` (`backend/src/fleet_rlm/api.py`); per-request installed overlays make installs visible to every worker without a restart. Offline workers read a JSON snapshot via `FLEET_INSTALLED_SKILLS_FILE` (`read_installed_snapshot`, `SkillRegistry.discover`). `fleet-rlm import-installed-skills` imports legacy `FLEET_SKILLS_DIR/.installed/*.md` files into Postgres (`backend/src/fleet_rlm/maintenance.py`).

### Selection, pins, and routing

Explicit pins combine API `pinned_skills` and leading whitespace-delimited `@name` tokens (`leading_skill_pins`); `explicit_skill_pins` treats both as additive. Unknown pins fail admission. Each pinned skill must have no `unavailable_reason`. At routing time `pinned_skills_for_request` resolves pins, removes them from the automatic candidate pool, and routes only the remaining available skills.

Automatic routing calls `select_skills` in `backend/src/fleet_rlm/http/turn_context.py` with a twelve-second cap (or half the remaining turn time), bounded by `budgeted_model(lm, budget, "skill")`. `format_selector_task` builds a bounded JSON state containing current request, pinned skills, workspace filenames and kinds, brief prior exchanges, and optional project guidance. `SkillRouter` splits candidates into batches under `_ROUTING_QUESTIONS_BYTES`; each batch is a standalone `dspy.Predict` whose signature has a Noul output field per skill with yes/no descriptions and field names derived from the skill name. Each skill gets a threshold from calibration when the criteria digest matches, else `DEFAULT_SELECTION_THRESHOLD` (0.70). A Noul decision marks a skill selected when its value is true; scores are the Noul probabilities. `SkillSelection.scores` reports 1.0 for pins.

Routing failure is non-fatal: `select_skills` returns an explicit-pin selection with `automatic_available=False`, and `_route_turn_skills` does the same on timeout or errors. The turn records the selected names, pinned names, route mode (`pinned`, `mixed`, `automatic`), outcome (`selected`, `none`, `unavailable`), decision model, and skill revisions in Activity and trace attributes (`_record_skill_route`). `render_active_skills` joins selected bodies into sections; when the full string exceeds 4000 characters, `_ActiveSkills` exposes a preview that tells the model to read `active_skills` in bounded slices. Pinned skills that are selected do not require automatic routing.

During microgrid dispatch, routing is restricted to `DISPATCH_SKILL` (`scientific-computing`) in `backend/src/fleet_rlm/dispatch.py`; `_route_turn_skills` narrows the registry to that skill and uses at most one routing call.

### Calibration and promoted selector

`SkillCalibration` reads `FLEET_SKILL_SELECTOR_PATH` (`read_skill_calibration`). `validate_decision_model` requires an exact, non-floating decision model: `FLOATING_DECISION_MODELS` (`typesafe:jev-latest`, `typesafe:jev-preview`) and missing/whitespace models are rejected, and the calibration model must equal the resolved model. `_calibration_for_model` ignores missing or invalid files, and a threshold applies only when its `criteria_sha256` matches the current guidance and question text.

Promoted skill selectors go through `backend/src/fleet_rlm/opt_runner/artifacts.py`: an active promotion for target `skills` sets `settings.skill_selector_path` to a materialized artifact and resolves `skills_decision_lm` from the promotion's pinned provider and resolved model; turns pass that LM into routing. `resolve_active_artifacts` falls back to environment settings if materialization fails. The [optimization page](systems--optimization) describes ReAnchor fitting and promotion requirements.

`backend/src/fleet_rlm/skill_revision_eval.py` is the built-in skill revision benchmark: it confirms automatic routing can select `skill-creator`, runs a revision turn in an ephemeral sandbox, and probes a candidate SKILL.md against charts.

### Host tools and rendering

Only bundled skills can contribute host tools. `_host_tools_path` resolves the skill's `scripts/host_tools.py` only inside the bundled skills directory, and `load_host_tools` skips installed skills and skills without `allowed_tools`. Tools from `bind_tools(settings)` are included only when named in the skill's `allowed_tools`, and `owners` maps each tool back to its skill. The bundled web-research `bind_tools` returns an empty mapping unless `TAVILY_API_KEY` is configured; its `WebResearch` object enforces an eight-call allowance across the turn and children, a one-time cached reopen for truncated extracts, and public-URL checks. `SkillDefinition.unavailable_reason` therefore marks `web-research` unavailable when the skill is not bundled, its host tools are missing, or `TAVILY_API_KEY` is absent. The turn loads host tools with `load_host_tools(runtime.skills, selection, effective, owners=tool_skills)` and passes the selection to the agent, which binds `selection.allowed_tools` and renders active skills into the RLM input.

### Project policy and installation

Project policy (`backend/src/fleet_rlm/http/projects.py`) stores `instructions`, `skill_allowlist` (None means all current and future skills), and `default_pins`. Editing policy resolves names to installed skills, rejects unknown names, ensures default pins are allowed, and rejects defaults with an `unavailable_reason`. `_project_skills` in `backend/src/fleet_rlm/http/chat.py` applies `registry.only(policy["skill_allowlist"])` during admission, rejects pinned skills outside the allowlist, rejects missing or unavailable default pins, and appends defaults to pins.

Installing a generated skill (`POST /api/sessions/{session_id}/skills`) accepts only an artifact `artifacts/.../SKILL.md` whose stored SHA-256 matches the request and size is within 64 KiB. It validates the content against the base registry, then stores it either in `installed_skills` or, for a session in a project, in `project_skills` after locking the session member. Project-owned skills are removed with `DELETE /api/projects/{project_id}/skills/{name}`, which refuses if the skill is still in policy. `/api/skills` lists available skills for an optional `project_id`, and `/api/skills/{name}` returns the detail for an available skill. See [skill installation](features--skill-installation) for the user flow.

## Integration points

- [Agent runtime](systems--agent-runtime): receives `selection.active_skills`, `render_active_skills`, and bound host tools.
- [Persistence](systems--persistence): `installed_skills`, `project_skills`, and project policy columns.
- [Memory](systems--memory): procedures retain the selected skill name to match recall.
- [Optimization](systems--optimization): ReAnchor calibration, skill selector promotions, skill revision benchmark.
- [Project workspaces](features--project-workspaces): allowlist and default pins.
- [Skill installation](features--skill-installation): user install flow.
- [Configuration](reference--configuration): `FLEET_SKILLS_DIR`, `FLEET_SKILL_SELECTOR_PATH`, `FLEET_DECISION_MODEL`.

## Key source files

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/skills.py` | Registry, parsing, routing, calibration, host tools, rendering. |
| `backend/src/fleet_rlm/db/skills.py` | Installed-skill queries and idempotent install. |
| `backend/src/fleet_rlm/http/dependencies.py` | `_skill_registry` composition per request. |
| `backend/src/fleet_rlm/http/chat.py` | Pin validation and project skill policy admission. |
| `backend/src/fleet_rlm/http/turn_context.py` | Turn routing, evidence, availability fallback. |
| `backend/src/fleet_rlm/http/workspace.py` | Skill listing, detail, artifact install. |
| `backend/src/fleet_rlm/http/projects.py` | Project policy edit and owned skill removal. |
| `backend/src/fleet_rlm/agent.py` | Applies selection to tools and `active_skills`. |
| `backend/src/fleet_rlm/opt_runner/artifacts.py` | Promoted selector path and decision LM. |
| `backend/src/fleet_rlm/skill_revision_eval.py` | Skill revision benchmark. |
| `backend/skills/web-research/scripts/host_tools.py` | Bundled web search and open tools. |
| `backend/skills/*/SKILL.md` | Bundled skill instructions. |

## Entry points for modification

- Add or change a bundled skill under `backend/skills/<name>/` with a `SKILL.md` named to match the directory and following strict frontmatter.
- Change registry rules, routing, thresholds, or calibration in `backend/src/fleet_rlm/skills.py`.
- Change host-side tools only in the bundled `web-research` script `backend/skills/web-research/scripts/host_tools.py` (or a similar bundled `scripts/host_tools.py`) and list their names in that skill's `allowed_tools`.
- Change where installed and project skills are stored in `backend/src/fleet_rlm/db/skills.py`, `backend/src/fleet_rlm/http/workspace.py`, and `backend/src/fleet_rlm/http/projects.py`.
