# Skills
Active contributors: Zachary BENSALEM


## Purpose

This page covers the immutable bundled Skill catalog in `src/fleet_rlm/skills/`: catalog construction, disclosure levels, progressive loading, the optional DSPy Signature extension, the five bundled Skills, and the capability seam between model-facing workflows and host-owned tools. Bundled Skills contain model-facing product guidance only. They never register host tools; the fixed core tools plus exactly `load_skill` and `read_skill_resource` are installed per Turn by the host.

## Directory layout

```
src/fleet_rlm/skills/
├── __init__.py
├── catalog.py                 # SkillCatalog, manifest loading, catalog build
├── errors.py                  # SkillNotFoundError, InvalidSkillSelectionError
├── manifest.py                # SkillManifest parsing/validation
├── models.py                  # SkillCard, SkillDefinition, SkillResource, ResolvedSkills
├── resolver.py                # exact selection resolution + signature binding
├── signatures.py              # DataAnalysisSignature + validation
├── tools.py                   # SkillToolHost -> load_skill, read_skill_resource
└── bundled/
    ├── README.md              # catalog table + conventions
    ├── data-analysis/         # 1.0.0, validated DSPy Signature
    ├── dspy-rlm/              # 1.0.0, instruction-only
    ├── long-context/          # 2.0.0
    ├── report-builder/        # 1.1.0
    └── workspace-files/       # 1.1.0
```

The HTTP surface is `src/fleet_rlm/api/routes/skills.py` (Skill Card discovery).

## Key abstractions

| Type | File | Description |
| --- | --- | --- |
| `SkillCatalog` | `src/fleet_rlm/skills/catalog.py` | Immutable Skill definitions keyed by stable UUID. |
| `build_bundled_skill_catalog` | `src/fleet_rlm/skills/catalog.py` | Parses all bundled manifests and binds optional Signatures. |
| `SkillManifest` | `src/fleet_rlm/skills/manifest.py` | Validated Skill-owned discovery, workflow, and resource metadata. |
| `SkillCard` | `src/fleet_rlm/skills/models.py` | Bounded discovery metadata without instructions or resource bodies. |
| `SkillDefinition` | `src/fleet_rlm/skills/models.py` | Trusted bundled definition retained only by the host. |
| `SkillResource` | `src/fleet_rlm/skills/models.py` | One explicitly declared UTF-8 Skill resource. |
| `SkillSelectionRef` | `src/fleet_rlm/skills/models.py` | Version-pinned Skill selection persisted with a Turn input. |
| `resolve_selected_skills` | `src/fleet_rlm/skills/resolver.py` | Pure exact Skill selection to `ResolvedSkills`. |
| `DataAnalysisSignature` | `src/fleet_rlm/skills/signatures.py` | Custom validated DSPy Signature for data analysis. |
| `SkillToolHost` | `src/fleet_rlm/skills/tools.py` | Turn-bound progressive `load_skill` and `read_skill_resource`. |

## How it works

At startup `create_app()` builds the static in-memory bundled catalog via `build_bundled_skill_catalog`. It loads every manifest from `src/fleet_rlm/skills/bundled/`, verifies the manifest name matches its directory, confirms host Signature bindings reference known Skills, validates each bound Signature, and constructs a `SkillCatalog` keyed by a stable UUID (`uuid5` over the namespace and name). Resources are read from disk and must be explicitly declared; `parse_bundled_skill_manifest` rejects undeclared resource bodies and unsafe resource paths.

```mermaid
flowchart TD
    START[create_app] --> BUILD[build_bundled_skill_catalog]
    BUILD --> LOAD[load_bundled_skill_manifests]
    LOAD --> MAN[parse_bundled_skill_manifest per dir]
    MAN --> VAL[validate bound Signatures]
    VAL --> CAT[SkillCatalog by stable UUID]
    CAT --> CARDS[Skill Cards at startup]
    CARDS --> SEL{explicit selection?}
    SEL -- yes --> PRE[preload + restrict to pinned set]
    SEL -- no --> PROG[load_skill up to 4 advertised]
    PROG --> INST[install resources at skills/<name>/<path>]
    INST --> READ[read_skill_resource one UTF-8 resource]
    PRE --> SPEC[optional validated DSPy Signature]
```

Disclosure follows three levels. First, a Turn starts with bounded system Skill Cards as its discovery surface. Second, with no explicit selection the RLM may progressively `load_skill` up to four advertised Skills; exact version-pinned selections preload and restrict the Turn to that set. Third, `read_skill_resource` returns one explicitly manifested UTF-8 resource only after that Skill is loaded. The full `SKILL.md` body loads only when a Skill is invoked or preselected; resources load after the body.

While a Turn has Session Workspace capability, loading a Skill installs its declared resources at `skills/<name>/<path>` in the Session Workspace, idempotently and best-effort: a partial Workspace write returns only the paths known to have installed without unloading the Skill. `read_skill_resource` remains the canonical fallback for every declared resource.

The tool host in `src/fleet_rlm/skills/tools.py` binds exactly two tools per Turn: `load_skill` and `read_skill_resource`. These sit alongside the fixed core tools. `load_skill` resolves a skill id and optional expected version against the catalog (respecting an explicit allowed set), enforces the `max_loaded_skills` cap (4), and returns `skill_markdown`, `allowed_tools`, and resource metadata. `read_skill_resource` requires the skill to be loaded and returns one manifested UTF-8 resource. Both have bounded metadata-only event views. Skill Markdown and resources never register host tools; manifest `allowed-tools` are model guidance, not authorization.

The Signature seam is narrow. At most one selected Skill may provide a validated DSPy Signature. `validate_skill_signature` in `src/fleet_rlm/skills/signatures.py` requires the Fleet input fields (`request`, `session_context`, `skill_cards`, `attachments`) and one canonical required `answer` output. `resolver.py` then wraps the selected Signature with Fleet operating instructions through `root_signature_for_recursion`, and `resolved_schema` reports `skill.<name>` plus the Skill version.

## The five bundled Skills

| Skill | Version | Notes |
| --- | --- | --- |
| `data-analysis` | 1.0.0 | Custom validated DSPy `DataAnalysisSignature` (`answer`, `findings`, `metrics`, `anomalies`); deterministic computation over request or attachment data. |
| `dspy-rlm` | 1.0.0 | Instruction-only; explains or implements `dspy.RLM` as a Recursive LM/REPL code agent, never RAG or `dspy.Retrieve`; ships `references/rlm-contract.md`. |
| `long-context` | 2.0.0 | Bounded retrieval over large documents, transcripts, code, or datasets; ships chunk/rank scripts and `references/chunking-strategies.md`. |
| `report-builder` | 1.1.0 | Creates, saves, reads back, and verifies reports from trusted source data using workspace/project/artifact tools. |
| `workspace-files` | 1.1.0 | Uses durable Session Workspace, Project, Attachment, and Artifact tools correctly; ships `references/filesystem-contract.md`. |

The catalog table in `src/fleet_rlm/skills/bundled/README.md` is verified against the canonical manifests by `bundled_skill_readme_diagnostics` in `src/fleet_rlm/skills/catalog.py`.

## Integration points

- **Catalog lifecycle**: `create_app()` in `src/fleet_rlm/app.py` installs the bundled catalog; see [Backend service](applications--backend-service).
- **Turn input**: `TurnInput` carries version-pinned `skill_selections` resolved by `resolve_selected_skills`; see [Sessions and history](systems--sessions-history).
- **Files and workspace**: loading a Skill installs resources into Session Workspace; see [Files and workspace](systems--files-workspace).
- **Runtime**: the resolved Signature and instructions drive the fresh native `dspy.RLM`; see [Turn pipeline](turn-pipeline/index.md).
- **Discovery API**: `src/fleet_rlm/api/routes/skills.py` exposes Skill Cards over HTTP.

## Entry points for modification

- Add or change a bundled Skill by editing `src/fleet_rlm/skills/bundled/<name>/SKILL.md` (and declared resources), then update `bundled_skill_readme_diagnostics` expectations.
- Change catalog construction or stable ids in `src/fleet_rlm/skills/catalog.py`.
- Change manifest parsing or resource validation in `src/fleet_rlm/skills/manifest.py`.
- Add a validated DSPy Signature in `src/fleet_rlm/skills/signatures.py` and bind it in `src/fleet_rlm/skills/catalog.py` (`_SIGNATURE_BINDINGS`).
- Change progressive loading or resource installation in `src/fleet_rlm/skills/tools.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/skills/catalog.py` | `SkillCatalog`, manifest loading, catalog build. |
| `src/fleet_rlm/skills/manifest.py` | `SkillManifest` parsing and resource body validation. |
| `src/fleet_rlm/skills/models.py` | `SkillCard`, `SkillDefinition`, `SkillResource`, `ResolvedSkills`. |
| `src/fleet_rlm/skills/resolver.py` | Exact selection resolution and Signature binding. |
| `src/fleet_rlm/skills/signatures.py` | `DataAnalysisSignature` and Signature validation. |
| `src/fleet_rlm/skills/tools.py` | `SkillToolHost` progressive loading tools. |
| `src/fleet_rlm/skills/bundled/` | The five bundled Skill manifests and resources. |
| `src/fleet_rlm/api/routes/skills.py` | Skill Card discovery routes. |
