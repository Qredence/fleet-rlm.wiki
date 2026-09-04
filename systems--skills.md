# Skills
Active contributors: Zachary BENSALEM, Zochory


## Purpose

`src/fleet_rlm/skills/` implements Fleet's bundled Skill system: a fixed, trusted,
in-memory catalog of five Skills that ship inside the Python wheel, plus the
progressive-disclosure machinery that exposes them to the RLM as `dspy.Tool`
objects. Skills carry model-facing workflow instructions (`SKILL.md`), never
executable code: bundled Skills never register executable tools of their own.
Discovery, identity, and resources belong to validated manifests; the host
catalog binds only one optional DSPy Signature (for `data-analysis`).

## Directory layout

```
src/fleet_rlm/skills/
├── catalog.py          # Immutable SkillCatalog over stable UUIDs
├── errors.py           # Closed public error vocabulary
├── manifest.py         # SKILL.md parsing and bundle validation
├── models.py           # Frozen domain types (SkillCard, SkillDefinition, ...)
├── resolver.py         # Exact version-pinned selection, signature resolution
├── signatures.py       # DataAnalysisSignature + contract validation
├── tools.py            # SkillToolHost: load_skill / read_skill_resource
└── bundled/            # data-analysis, dspy-rlm, long-context,
                        # report-builder, workspace-files + README.md
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `SkillCatalog` | `src/fleet_rlm/skills/catalog.py` | Immutable definitions keyed by `uuid5` stable ids |
| `build_bundled_skill_catalog()` | `src/fleet_rlm/skills/catalog.py` | Loads and validates all bundled manifests at startup |
| `SkillManifest` | `src/fleet_rlm/skills/manifest.py` | Skill-owned discovery, workflow, and resource metadata |
| `SkillCard` | `src/fleet_rlm/skills/models.py` | Bounded discovery metadata without instructions or bodies |
| `SkillDefinition` | `src/fleet_rlm/skills/models.py` | Trusted definition retained only by the host |
| `SkillSelectionRef` | `src/fleet_rlm/skills/models.py` | Version-pinned selection persisted with a Turn input |
| `ResolvedSkills` | `src/fleet_rlm/skills/models.py` | Deterministic selection result: cards, instructions, signature |
| `resolve_selected_skills()` | `src/fleet_rlm/skills/resolver.py` | Pure exact selection for zero to four refs |
| `DataAnalysisSignature` | `src/fleet_rlm/skills/signatures.py` | The only custom validated `dspy.Signature` |
| `validate_skill_signature()` | `src/fleet_rlm/skills/signatures.py` | Requires Fleet inputs plus required `answer: str` output |
| `SkillToolHost` | `src/fleet_rlm/skills/tools.py` | Turn-bound `load_skill` / `read_skill_resource` host |
| `SkillError` hierarchy | `src/fleet_rlm/skills/errors.py` | Client-safe closed errors |

## How it works

The bundled catalog holds exactly five Skills, each with a directory under
`src/fleet_rlm/skills/bundled/` whose `SKILL.md` frontmatter declares
`name`, `description`, `compatibility`, `metadata.version`, `metadata.affordances`,
`allowed-tools`, and an optional `resources` list. The shipped set:

| Skill | Version | Notes |
|---|---|---|
| `data-analysis` | 1.0.0 | Only Skill with a host-bound DSPy Signature (findings, metrics, anomalies outputs) |
| `dspy-rlm` | 1.0.0 | Defines `dspy.RLM` as Recursive LM / REPL agent, never RAG |
| `long-context` | 2.0.0 | Bounded retrieval over large documents and datasets |
| `report-builder` | 1.1.0 | Create, save, read back, and verify reports |
| `workspace-files` | 1.1.0 | Correct use of workspace, project, Attachment, and Artifact tools |

Disclosure follows three levels. A Turn starts with bounded `SkillCard` values
as its discovery surface (embedded in `session_context`). With no explicit
selection, `load_skill` may progressively load up to four advertised Skills and
returns the full `skill_markdown` body plus a resource directory. Exact
version-pinned selections (zero to four `SkillSelectionRef` values) instead
preload and restrict the Turn to that set. `read_skill_resource` returns one
manifested UTF-8 resource body only after its Skill is loaded. When Session
Workspace capability exists, loading also best-effort installs resources at
`skills/<name>/<path>` so generated code can read them; `read_skill_resource`
remains the canonical fallback.

```mermaid
graph TD
  Catalog[SkillCatalog, in-memory] -->|cards at startup| SessionCtx[session_context SkillCards]
  Catalog --> Resolver[resolve_selected_skills]
  Resolver -->|0-4 pinned refs| Resolved[ResolvedSkills]
  Resolved --> Signature[resolved_signature]
  SkillToolHost -->|load_skill| Resolved
  SkillToolHost -->|read_skill_resource| Resources[SkillResource bodies]
  SkillToolHost -->|install| Workspace[Session Workspace skills/name/path]
  Signature --> Runner[RLM runner] 
```

Lock discipline in `SkillToolHost` (documented as RC-7): the `RLock` guards
book-keeping only and is never held across brokered sandbox `write_text` calls,
avoiding deadlock against the service loop's `drain_public_events`.

## Integration points

- `src/fleet_rlm/app.py` installs the static catalog on `app.state.skill_catalog`
  via `build_bundled_skill_catalog()` inside `create_app()`; readiness routes
  report catalog availability.
- `src/fleet_rlm/api/routes/skills.py` exposes card-only `GET /api/skills` and
  `GET /api/skills/{id}` (see [api/policy-and-settings](api--policy-and-settings)
  for the settings side).
- `src/fleet_rlm/chat/capability_preparation.py` (`prepare_host_capabilities`)
  creates the Turn-bound `SkillToolHost` and merges `load_skill` /
  `read_skill_resource` into `RLMExecutionSpec` when no pins are present.
- Signature shape hooks into the runner via
  [RLM runtime](rlm-runtime/index.md): `FleetRLMSignature` is the default;
  a selected custom Signature swaps the output fields.
- The P23 Memory outbox and runtime wiring reference the catalog from
  [Composition](systems--composition); the bundled README table is drift-checked by
  `bundled_skill_readme_diagnostics()`.

## Entry points for modification

- Add or change a Skill: edit its directory under `src/fleet_rlm/skills/bundled/`
  (manifest plus resources), then update `bundled/README.md` so the drift check
  passes. Names must match the directory name.
- Bind a new custom Signature: add a class like `DataAnalysisSignature` in
  `signatures.py` and map it in `_SIGNATURE_BINDINGS` in `catalog.py`; bundle
  validation requires it to define the four Fleet inputs and a required
  `answer: str` output.
- Change selection rules (limit, pinning semantics): `resolver.py`.
- Change tool exposure or resource installation behavior: `tools.py`
  (`SkillToolHost`, `event_views`).
- Manifest validation rules (frontmatter fields, pip bytecode tolerance): `manifest.py`.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/skills/catalog.py` | Catalog construction, stable ids, README drift check |
| `src/fleet_rlm/skills/manifest.py` | SKILL.md frontmatter validation, bundle resource checks |
| `src/fleet_rlm/skills/models.py` | Frozen Skill domain types |
| `src/fleet_rlm/skills/resolver.py` | Exact selection and signature/schema resolution |
| `src/fleet_rlm/skills/signatures.py` | `DataAnalysisSignature` and signature contract validation |
| `src/fleet_rlm/skills/tools.py` | `SkillToolHost` progressive tools and event views |
| `src/fleet_rlm/skills/bundled/README.md` | Human catalog table, validated against manifests |

See [features/skills-progressive-disclosure](features--skills-progressive-disclosure)
for the operator-facing narrative and [primitives/skills-and-profiles](primitives--skills-and-profiles)
for the shared types.
