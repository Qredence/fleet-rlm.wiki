# Skill catalog and progressive loading
Active contributors: Zachary BENSALEM

Fleet's runtime Skills are immutable bundled packages. Discovery metadata is
public and bounded; instructions, resource bodies, and optional execution
signatures stay behind the Turn's exact authorization and progressive-loading
boundary. Bundled Skills do not register arbitrary executable Tools.

## Manifest authority

Each bundle contains `SKILL.md` with YAML frontmatter and an instruction body.
The manifest requires `name`, `description`, `compatibility`, `metadata.version`,
`metadata.affordances`, and `allowed-tools`; optional `resources` entries
declare a relative path and media type. The parser rejects unknown fields,
unsafe or duplicate paths, invalid names/versions/affordances, missing
resource bodies, undeclared files, and symlinked resources. Every declared
resource is UTF-8 text.

The five current bundles are:

| Skill | Version | Resources | Host Signature |
| --- | ---: | --- | --- |
| `data-analysis` | 1.0.0 | none | `DataAnalysisSignature` |
| `dspy-rlm` | 1.0.0 | `references/rlm-contract.md` | none |
| `long-context` | 2.0.0 | three declared resources | none |
| `report-builder` | 1.1.0 | none | none |
| `workspace-files` | 1.1.0 | `references/filesystem-contract.md` | none |

Stable UUIDs are UUID5 values derived from the bundled namespace and Skill
name. The catalog is immutable and sorted by name/ID. `SkillCard` contains only
ID, name, description, version, affordances, and `resources_available`.

## Authorization and exact selections

`GET /api/skills` and `GET /api/skills/{id}` expose Cards only. An optional
query ranks the authorized static catalog but cannot add hidden Skills.

Turn input may carry zero through four unique
`{id, expected_version}` selections. The resolver requires every ID to exist
and every version to match exactly. It preserves selection order, restricts
the Turn's advertised cards to the selected set, and rejects duplicate IDs,
unknown Skills, version mismatches, more than four selections, or more than
one selected custom Signature. Invalid selection is surfaced as a closed
`Invalid Skill selection` stream failure without leaking the supplied version
or private manifest text.

With no explicit selections, the Turn sees the full bounded Card catalog and
may use the progressive `load_skill` Tool when a Card is relevant. A selected
Skill is preloaded and becomes the restricted authorized set.

## Progressive disclosure

The Turn-bound `SkillToolHost` owns two Tools:

1. `load_skill(skill_id, expected_version)` resolves only an authorized exact
   Skill, admits at most four loaded Skills, and returns the instructions plus
   resource metadata (path, media type, UTF-8 byte size). It emits bounded
   `skill.activated` and `skill.loaded` public events.
2. `read_skill_resource(skill_id, resource_path, expected_version)` requires
   the Skill to be loaded, then returns exactly one declared resource body.

The model is told not to load speculatively. Resource installation into the
Session Workspace is best-effort and idempotent at
`skills/<name>/<resource-path>`: a partial write keeps known successful paths,
does not unload the Skill, and can be retried. `read_skill_resource` remains
the canonical fallback for every declared resource. Workspace writes are
never performed while the host bookkeeping lock is held.

Tool event views report only Skill IDs, names, versions, resource paths, media
types, sizes, and closed error codes. They do not echo instruction or resource
bodies.

```mermaid
flowchart LR
    C[Skill Card] -->|relevant| L[load_skill]
    L --> I[instructions + resource metadata]
    I --> R[read_skill_resource]
    I --> W[Session Workspace install]
    S[exact Turn selection] --> A[authorized selected set]
    A --> L
```

## Custom Signature contract

The host may bind one code-owned `dspy.Signature` to a Skill. The manifest
cannot declare a Signature. `validate_skill_signature` requires the standard
required input fields:

- `request: str`;
- `session_context: dict` or `SessionContextInput`;
- `skill_cards: list[dict]` or `list[SkillCardInput]`; and
- `attachments: list[dict]` or `list[AttachmentInput]`.

It also requires a required `answer: str` output. Additional JSON-compatible
outputs are allowed. `data-analysis` adds `findings`, `metrics`, and
`anomalies`; Fleet then recomposes operating instructions for recursion,
interpreter use, bounded Tools, and exactly one typed `SUBMIT`. If recursion
is unavailable, recursive guidance is removed while the custom output schema
is preserved.

The selected custom Signature remains the output schema for committed
structured results. At most one selected Skill may own such a binding, keeping
selection deterministic.

## Source map

| Responsibility | Source |
| --- | --- |
| Manifest parser and resource validation | `src/fleet_rlm/skills/manifest.py` |
| Immutable cards and definitions | `src/fleet_rlm/skills/models.py` |
| Bundled catalog and stable IDs | `src/fleet_rlm/skills/catalog.py` |
| Exact resolver and Signature selection | `src/fleet_rlm/skills/resolver.py` |
| Progressive load/resource Tools | `src/fleet_rlm/skills/tools.py` |
| Custom Signature validation | `src/fleet_rlm/skills/signatures.py` |
| Discovery routes | `src/fleet_rlm/api/routes/skills.py` |
| Manifest and catalog tests | `tests/unit/backend/test_skill_manifest.py` and `tests/unit/backend/test_skill_catalog.py` |
| Selection and Signature tests | `tests/unit/backend/test_skill_resolver.py` and `tests/unit/backend/test_skill_signatures.py` |

See [Skill progressive disclosure](features--skills-progressive-disclosure),
[Skills and profiles](primitives--skills-and-profiles), and [Turn
preparation](turn-pipeline/preparation.md).
