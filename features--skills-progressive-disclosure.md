# Skill progressive disclosure
Active contributors: Zachary BENSALEM

## Purpose

Fleet ships five bundled Skills (`dspy-rlm`, `long-context`, `workspace-files`, `data-analysis`,
`report-builder`) under `src/fleet_rlm/skills/bundled/`, each a validated `SKILL.md` manifest.
Progressive disclosure is the context discipline for using them: the model starts every Turn with
only small Skill Cards (name, description, version, affordances), loads the full SKILL.md body
only when a card is relevant, and reads declared resource files only after that. Context cost
grows with actual need instead of front-loading five manuals into every prompt.

## How it works

### Three disclosure levels

1. Cards at startup. `build_bundled_skill_catalog()` in `src/fleet_rlm/skills/catalog.py` parses
   every bundled manifest once at process start (via `parse_bundled_skill_manifest` in
   `src/fleet_rlm/skills/manifest.py`, which validates frontmatter shape and requires every
   resource on disk to be declared and vice versa). Only the `SkillCard` fields enter
   `skill_cards` input for the Turn: no instructions, no resource bodies. Cards carry stable
   UUIDv5 identities derived from the skill name.
2. Full body on invocation. The model calls the host tool `load_skill` (bound per Turn by
   `SkillToolHost` in `src/fleet_rlm/skills/tools.py`). It returns the SKILL.md body as
   `skill_markdown` plus resource metadata, emits `skill.activated` / `skill.loaded` public
   events, and best-effort installs declared resources as read-only UTF-8 files under
   `skills/<name>/...` in the Session Workspace (a partial install never unloads the Skill, and
   `read_skill_resource` remains the canonical read path for every declared resource).
3. Resources after the body. `read_skill_resource` serves one declared resource body for a
   previously loaded Skill; reading resources for an unloaded Skill fails `skill_not_loaded`.

Two caps keep the feature bounded. At most four Skills may be loadable for one Turn: the
host clamps `max_loaded_skills` to 4 and a fifth `load_skill` fails `skill_limit_exceeded`, with
no explicit selection required from the caller. And an exact version-pinned HTTP selection
(`SkillSelectionRef` = id + expected version) restricts the Turn: `resolve_selected_skills` in
`src/fleet_rlm/skills/resolver.py` rejects unknown ids, duplicates, and version mismatches, and
when any selection is present only the selected cards are authorized for loading; unselected
cards resolve as `skill_not_found` inside the tool host.

At most one selected Skill may carry a validated DSPy Signature. Host-side bindings in
`_SIGNATURE_BINDINGS` map a skill name to a Signature class (today only `data-analysis` maps to
`DataAnalysisSignature` in `src/fleet_rlm/skills/signatures.py`), and
`validate_skill_signature` requires the four Fleet inputs (`request`, `session_context`,
`skill_cards`, `attachments`) plus a required text output. Resolving a selection with two
signature-bearing Skills fails closed. When a signature is active, it replaces the default
`FleetRLMSignature` for the Turn and the schema pair becomes `skill.<name>` at the card's version.

Skills never register executable tools. A manifest's `allowed-tools` list is model guidance only;
runtime authorization stays host-owned through the typed `RLMExecutionSpec`, and bundled Skills
ship no code that runs as a tool. Resources are data (markdown references, small python helpers),
read into context or staged in the Workspace, never imported by the host.

```mermaid
graph TD
  C[SkillCard set in Turn input] -->|relevant?| L[load_skill]
  L -->|skill_markdown + resource metadata| M[model reads SKILL.md body]
  M -->|need detail| R[read_skill_resource]
  L -->|best-effort| W[resources installed to workspace skills/]
  API[HTTP selection id + expected_version] -->|strict resolve| SEL[authorize selected cards only]
  SEL --> L
```

## Integration points

- `load_skill` / `read_skill_resource` are ordinary typed tools with bounded event projections
  (ids, names, versions, byte sizes), so activation appears on the SSE stream without leaking
  content; see [canonical events](features--canonical-events).
- Turn API callers pin skills per request; the resolved outcome rides the
  [turn execution](features--turn-execution) pipeline.
- The bundled README table is verified against canonical manifests
  (`bundled_skill_readme_diagnostics`), so docs and code cannot drift.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/skills/catalog.py` | Immutable catalog, manifest loading, signature bindings |
| `src/fleet_rlm/skills/manifest.py` | SKILL.md frontmatter + resource declaration validation |
| `src/fleet_rlm/skills/models.py` | `SkillCard`, `SkillSelectionRef`, `SkillDefinition`, `ResolvedSkills` |
| `src/fleet_rlm/skills/resolver.py` | Exact version-pinned selection, one-signature rule |
| `src/fleet_rlm/skills/tools.py` | `SkillToolHost`: load, resource reads, workspace install, events |
| `src/fleet_rlm/skills/signatures.py` | `DataAnalysisSignature` and signature validation |
| `src/fleet_rlm/skills/bundled/*/SKILL.md` | The five bundled skill manifests and resources |

See [Skills](systems--skills) for the systems-level catalog design and
[Skills and profiles](primitives--skills-and-profiles) for the shared domain types.
