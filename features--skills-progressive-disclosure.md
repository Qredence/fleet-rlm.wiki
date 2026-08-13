# Skills progressive disclosure
Active contributors: Zachary BENSALEM


Skills give a Turn discoverable, model-facing workflows. Fleet ships five bundled Skills, and a Turn reveals them in stages: bounded Skill Cards first, full instructions only when a Skill is relevant and loaded, and resource bodies only on explicit request. Bundled Skills never register host tools; they are product workflows the model chooses to load.

## Purpose

A Turn does not want every Skill's full instructions in its context window. Progressive disclosure keeps the discovery surface small: the model sees bounded Skill Cards at startup, calls `load_skill` only for a Skill relevant to the request, and calls `read_skill_resource` for a specific resource. Exact, version-pinned selections preload and restrict the Turn to that set. This keeps context bounded while giving the model the detail it needs exactly when it needs it.

## How it works

Five bundled Skills ship in the static in-memory catalog built by `create_app()`:

| Skill | Version | Description |
| --- | --- | --- |
| `data-analysis` | 1.0.0 | Compute and verify descriptive statistics, trends, and qualified anomalies. |
| `dspy-rlm` | 1.0.0 | Analyze, explain, or implement `dspy.RLM`; not for RAG or `dspy.Retrieve`. |
| `long-context` | 2.0.0 | Use bounded retrieval to analyze large documents, transcripts, code, or datasets. |
| `report-builder` | 1.1.0 | Create, save, read back, and verify reports from trusted source data. |
| `workspace-files` | 1.1.0 | Use durable Session Workspace, Project, Attachment, and Artifact tools correctly. |

```mermaid
flowchart TD
    BOOT[create_app] --> CAT[build_bundled_skill_catalog<br/>parse SKILL.md manifests]
    CAT --> CARDS[bound Skill Cards]
    CARDS --> RLM[dspy.RLM Turn]
    RLM -->|no explicit selection| LOAD[load_skill, up to 4]
    RLM -->|exact version-pinned selection| PRE[preload + restrict]
    LOAD --> FULL[full SKILL.md instructions + resources]
    PRE --> FULL
    FULL --> RES[read_skill_resource<br/>one manifested UTF-8 resource]
    FULL --> WS[install resources at skills/name/path<br/>Session Workspace, best-effort]
```

Disclosure levels:

1. **Discovery.** A Turn starts with bounded system Skill Cards. `/api/skills` exposes the same metadata (id, name, version, description, `affordances`, `resources_available`) to clients.
2. **Selection.** With no explicit selection, the RLM may progressively load up to four advertised Skills via `load_skill`. Exact version-pinned selections preload the Turn and restrict it to that set. At most one selected Skill may provide a validated DSPy Signature (currently only `data-analysis`, whose custom Signature requires the shared inputs plus `answer`, `findings`, `metrics`, and `anomalies` outputs).
3. **Resource access.** Full `SKILL.md` instructions load only when a Skill is loaded. `read_skill_resource` returns exactly one declared UTF-8 resource after that Skill is loaded.

Restriction semantics:

- The fixed host tool set is unchanged: exactly the core Tools plus `load_skill` and `read_skill_resource`. Skills never register host tools.
- `allowed_tools` in a manifest is model guidance, not authorization; runtime authorization stays host-owned.
- While a Turn has Session Workspace capability, loading a Skill installs its resources at `skills/<name>/<path>` in the Session Workspace. Installs are idempotent per Turn and best-effort: a partial write returns only the paths known to have installed and does not unload the Skill. `read_skill_resource` remains the canonical fallback for every declared resource.
- Resource installs hold no host lock across brokered sandbox calls, so the service loop never blocks on the bookkeeping lock.
- `/api/skills` may recreate only the static in-memory catalog fallback; it never edits Skill definitions.

## Integration points

- Catalog construction and stable ids live in `src/fleet_rlm/skills/catalog.py`; manifests are parsed and validated in `src/fleet_rlm/skills/manifest.py`.
- Exact selection is resolved by `src/fleet_rlm/skills/resolver.py`, which produces cards, instructions, and an optional Signature.
- The turn-bound tools and resource installs live in `src/fleet_rlm/skills/tools.py` (`SkillToolHost`).
- Discovery is served by the routes in `src/fleet_rlm/api/routes/skills.py`.
- Skill selection metadata is persisted with a Turn input as version-pinned references.

## Entry points for modification

- Add or change a bundled Skill by editing its directory under `src/fleet_rlm/skills/bundled/` (SKILL.md frontmatter plus declared resource bodies).
- Change the Signature validation rules in `src/fleet_rlm/skills/signatures.py`.
- Change selection or restriction behavior in `src/fleet_rlm/skills/resolver.py`.
- Change load/resource/install behavior in `src/fleet_rlm/skills/tools.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/skills/catalog.py` | Immutable bundled catalog, stable ids, catalog build. |
| `src/fleet_rlm/skills/manifest.py` | Validated SKILL.md parsing and resource body checks. |
| `src/fleet_rlm/skills/resolver.py` | Exact version-pinned selection and Signature resolution. |
| `src/fleet_rlm/skills/signatures.py` | Custom validated DSPy Signature (data-analysis). |
| `src/fleet_rlm/skills/tools.py` | Turn-bound `load_skill` / `read_skill_resource` and resource installs. |
| `src/fleet_rlm/api/routes/skills.py` | `/api/skills` discovery routes. |
| `src/fleet_rlm/skills/bundled/` | The five bundled Skills and their README. |

Related: [Workspace memory](features--workspace-memory), [Workspace files](features--workspace-files), [Turn execution](features--turn-execution), and the [Skills system](systems--skills).
