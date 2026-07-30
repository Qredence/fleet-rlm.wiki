# Skills

Skills are trusted, versioned instruction bundles that extend what a Turn can do. They ship inside the package, are discovered through bounded Cards, and load progressively through host-mediated Tools; bundled Skills never register executable tools of their own.

## Purpose

- Ship a fixed, immutable catalog of bundled Skills with stable UUIDs.
- Resolve zero to four exact, version-pinned selections per Turn.
- Expose instructions and resources progressively through `load_skill` and `read_skill_resource`.
- Allow at most one selected Skill to supply a validated custom DSPy Signature.

## Key abstractions

| Abstraction | Role | Source |
| --- | --- | --- |
| `SkillCard` | Bounded discovery metadata (id, name, description, version, resource flag); no instructions or bodies | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/models.py` |
| `SkillDefinition` | Host-only full definition: card, instructions, resources, optional Signature | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/models.py` |
| `SkillSelectionRef` | Version-pinned selection persisted with the Turn input | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/models.py` |
| `SkillCatalog` / `build_bundled_skill_catalog` | Immutable catalog keyed by `stable_skill_id` (uuid5 over the bundled namespace) | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/catalog.py` |
| `resolve_selected_skills` / `resolved_signature` | Pure exact selection; folds selected instructions into the base `FleetRLMSignature` and derives the structured-result schema id | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/resolver.py` |
| `SkillToolHost` | Turn-bound tools with a 4-Skill load cap, per-Turn loaded set, and public activation/loaded events | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/tools.py` |
| `validate_skill_signature` | Requires the shared Fleet input fields plus one required `answer: str` output | `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/signatures.py` |

## Bundled catalog

`create_app()` installs one static in-memory catalog built by `build_bundled_skill_catalog()` from `skills/bundled/`. Current bundles: `dspy-rlm` 1.0.0 (defines `dspy.RLM` as Recursive LM/REPL, never RAG), `long-context` 2.0.0 (with `scripts/semantic_chunk.py` and `scripts/rank_chunks.py` resources), `workspace-files` 1.0.0, `data-analysis` 1.0.0 (with `DataAnalysisSignature`), and `report-builder` 1.0.0. The `data-analysis` Signature is validated at catalog build time.

## How it works

Discovery starts with bounded Cards delivered as `skill_cards` input to every Signature; bodies stay on the host. Exact selections are resolved before the Run: ids must exist and versions must match, duplicates are rejected, and at most one selected Skill may carry a Signature. `resolved_signature` appends selected instructions to the base Signature docstring, and `resolved_schema` yields `skill.{name}` + version (or `fleet.default` / `1`) for the committed `StructuredResultPart`.

```mermaid
flowchart LR
    subgraph Startup
      B[build_bundled_skill_catalog] --> CAT[SkillCatalog]
    end
    subgraph Turn
      SEL[SkillSelectionRef x0-4] --> RES[resolve_selected_skills]
      RES --> SIG[Signature with folded instructions]
      RES --> HOST[SkillToolHost preloaded]
      LLM[Generated code] -->|load_skill| HOST
      LLM -->|read_skill_resource| HOST
      HOST --> EV[skill.activated / skill.loaded events]
    end
```

With no selections, the RLM may call `load_skill` itself for up to four relevant Skills; with exact selections, the host is restricted to those ids, preloads them, and `mark_preloaded` emits the public `skill.activated` (trust `system`) and `skill.loaded` payloads that become `SkillPart` values in the committed Turn. `read_skill_resource` only succeeds for already-loaded Skills. Tool event views project only bounded metadata (ids, names, byte sizes), never instruction or resource bodies.

## Integration points

- Selections travel inside `TurnInput.skill_selections` and are fingerprinted for idempotency; see [Sessions and history](systems--sessions-history).
- One selected Skill may define the Turn Signature and structured output consumed by the Turn pipeline; see [Turn commit and replay](turn-pipeline/index.md).
- The public catalog and selection endpoints are part of the HTTP surface; see [REST endpoints](api--rest-endpoints).
- The operator experience is covered in [Skills progressive disclosure](features--skills-progressive-disclosure) and the type view in [Domain primitives](primitives).

## Entry points for modification

- New bundled Skill: add a directory under `src/fleet_rlm/skills/bundled/` with `SKILL.md`, register a `_BundledSpec` in `catalog.py`, and run `validate_skill_signature` for any new Signature.
- Signature contract: change `_REQUIRED_INPUTS` and the `answer` rule in `signatures.py` together with `FleetRLMSignature` in `rlm/`.
- Selection limits: the 0-4 bound is enforced in both `TurnInput` and `resolve_selected_skills`; change both together.

## Key source files

| File | Contents |
| --- | --- |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/catalog.py` | `SkillCatalog`, bundled specs, `stable_skill_id` |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/models.py` | `SkillCard`, `SkillDefinition`, `SkillResource`, `ResolvedSkills`, `SkillSelectionRef` |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/resolver.py` | Exact selection, signature folding, schema ids |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/tools.py` | `SkillToolHost`, progressive loading tools, events |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/signatures.py` | `DataAnalysisSignature` and `validate_skill_signature` |
| `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/skills/bundled/` | The five bundled Skill directories |

## Related pages

- [Sessions and history](systems--sessions-history)
- [Architecture](overview--architecture)
- [Skills progressive disclosure](features--skills-progressive-disclosure)
