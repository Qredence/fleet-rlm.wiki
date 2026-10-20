# Skill progressive disclosure

Active contributors: Zachary Bensalem

A Skill is a directory with a validated `SKILL.md` and optional `scripts/`, `references/`, and
`assets/`. Fleet does not paste every Skill into the prompt. It shows a compact catalog, then
loads full instructions only when the model chooses a Skill or a selector preloads it.

## Purpose

Whole Skill bundles can be large. Loading all of them would spend prompt budget on instructions
that do not apply and would make the catalog unstable as Skills grow. Progressive disclosure keeps
the catalog small, makes activation explicit, and leaves the model able to fetch a specific
reference or run a specific script.

The stages are:

1. Catalog: every Skill's name and description.
2. Activation: one Skill's instructions and a list of its resource files.
3. Selective reads: one reference or asset, or one script run.

## How it works

```mermaid
graph LR
    SYNC[Sync bundled and user Skills] --> CAT[Stage 1 catalog XML]
    CAT --> PROMPT[Skills catalog in FleetTask]
    PROMPT -->|model chooses, or TypeSafe preselect| ACT[Stage 2 use_skill]
    ACT --> BODY[Instructions plus resource names]
    BODY --> REF[Stage 3 read_skill_reference]
    BODY --> RUN[Stage 3 run_skill_script]
    BODY --> SAVE[save_skill writes a Session Skill]
    SAVE --> CAT
```

### Stage 1: catalog

`SkillManager.build_catalog_xml` runs the sandbox-side `list_skills()` helper and renders
`<available_skills>` with one `<skill name="...">description</skill>` entry per valid Skill. Names
and descriptions are XML-escaped. An empty catalog renders `No Skills installed.`

A Skill appears only when its directory name matches the `name` in `SKILL.md`, a non-empty
description exists, and the instructions are readable and under the size limit. Malformed Skills
are skipped rather than failing the Turn.

The catalog is one of the `FleetTask` inputs. It is rebuilt for each Turn after synchronization.

### Stage 2: activation

`use_skill(name)` resolves the directory with a name regex and common-path check, rejects
symlinked directories, validates the frontmatter name, and returns:

- The Skill name and description.
- A JSON object listing files under `scripts/`, `references/`, and `assets/`.
- The full `SKILL.md` body.

Resource directory walks are bounded. A Skill over the file or total-size bound raises instead of
returning a partial bundle.

### TypeSafe preselect

When a TypeSafe Jev backend is configured and the route is not `direct`, the engine's
`skill_selector` predictor (`SkillRelevance`) judges each catalog entry as `relevant` or
`not_relevant` in one batch.

- At most 20 catalog entries are considered.
- Selection consumes one `skill_selection` budget unit per considered Skill.
- At most three relevant `SKILL.md` bodies are appended to the prompt as
  `<preloaded_skill name="...">` blocks.
- Each body is truncated to 20,000 characters, and a literal closing tag is removed from the body.
- A failure in selection logs a warning and falls back to the catalog alone.

The `skill_selection` stream event reports the selected names and per-Skill decisions. Selection
affects prompt content only; it does not run a Skill or prove that instructions were followed.

### Stage 3: resources and scripts

| Helper | Reads or writes | Notes |
| --- | --- | --- |
| `read_skill_reference(name, rel_path)` | `references/` and `assets/` only | Text, under 1 MB; symlinks rejected |
| `run_skill_script(name, script_rel_path, args)` | `scripts/` only | `.py` or `.sh`, 60-second timeout, at most 20 arguments |
| `save_skill(...)` | Creates or updates a Skill in the Session Volume | Instructions at most 200,000 bytes |

`run_skill_script` returns the last 20,000 characters of stdout plus stderr, and does not raise on
a non-zero exit. A returned output is not proof of success.

`save_skill` writes into the Session's isolated `skills/` area. It does not modify the user's
`.fleet/skills/` directory; use `/skills push` or `/skills pull` for that exchange.

## Bundled and user Skills

Fleet ships three bundled Skills in `src/fleet_rlm/bundled_skills/`: `tabular-analysis`,
`long-context-search`, and `delegation`.

Synchronization order is bundled first, then `.fleet/skills/`. A user Skill with the same name
replaces the bundled one. A changed bundled file replaces the session copy because it belongs to
the installed Fleet version. A changed user file that conflicts with an existing session file
raises a synchronization error instead of overwriting it.

`.agents/skills/` is developer guidance for coding agents. It is never read as Fleet user Skill
content and must not be configured as a synchronization source.

The sync writes into `/workspace/skills` on the Session Volume so root and child sandboxes can
list, activate, and run the same Skills.

## Receipts and limits

Skill helper calls are recorded in the sandbox result as `skill_activity`, separate from model
claims:

| Field | Meaning |
| --- | --- |
| `helper` | `list_skills`, `use_skill`, `read_skill_reference`, `run_skill_script`, or `save_skill` |
| `skill` | Skill name when one was supplied |
| `completed` | Whether the helper returned without raising |
| `skill_activity_truncated` | Set when more receipts occurred than the per-execution cap |

A `sandbox.exec` span holds at most 20 receipts. Bodies, script arguments, and results are excluded.
The receipts show that a helper ran and returned; they do not establish script exit status,
instruction compliance, or answer quality. This evidence is what the Skill disclosure scorer can
inspect when TypeSafe selection is absent.

| Limit | Value |
| --- | --- |
| One Skill file | 1 MB |
| Files per Skill | 200 |
| Total synchronized Skill bytes | 5 MB |
| Catalog entries considered for preselect | 20 |
| Preloaded Skills per Turn | 3 |
| Preloaded body characters | 20,000 |
| Receipts per execution | 20 |

## Integration points

- Synchronization runs before workspace inputs are hashed, so the Turn manifest includes Skill
  files and the replay snapshot records a Skill revision digest.
- The catalog is an input to triage and to `FleetTask`; GEPA can tune predictor instructions but
  not the catalog format.
- Child sandboxes always receive Skills, even when no other input is selected.
- `/skills` prints the catalog; `/skills push` uploads local Skills; `/skills pull` exports
  Session-authored Skills to `.fleet/skills/` with conflict checks.

## Entry points for modification

- Change validation or the remote helpers in `src/fleet_rlm/skills.py`.
- Change catalog rendering in `SkillManager.build_catalog_xml` and `catalog_xml`.
- Change synchronization order, conflict handling, or bounds in
  `SkillManager.sync_local_skills_to_volume`.
- Change preselect behavior in `AdaptiveFleetEngine._select_skills`.
- Change the relevance signature in `src/fleet_rlm/engine/signatures.py`.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/skills.py` | `SkillManager`, validation, sync, export, sandbox helpers, catalog |
| `src/fleet_rlm/engine/programs.py` | `_select_skills`, preload limits |
| `src/fleet_rlm/engine/signatures.py` | `SkillRelevance` and `SKILL_RELEVANCE` |
| `src/fleet_rlm/sandbox/runtime/repl.py` | Skill helper installation and receipts |
| `src/fleet_rlm/sandbox/interpreter.py` | Reserved helper names |
| `src/fleet_rlm/bundled_skills/` | Bundled Skill bundles |
| `src/fleet_rlm/api/routes/` | Skills listing and push/pull routes |
| `tests/lite/test_skills.py` | Validation and catalog behavior |
| `tests/lite/test_skill_sync.py` | Synchronization and conflict tests |

## Related

- [Skills subsystem](systems--skills)
- [Engine](systems--engine)
- [Hybrid routing](features--hybrid-routing)
- [Code-driven reasoning](features--code-driven-reasoning)
- [Skill catalog and activation](systems--skills--typesafe-selection)
- [Bundled and user Skills](systems--skills--bundled-and-user-skills)
- [Primitives](primitives)
