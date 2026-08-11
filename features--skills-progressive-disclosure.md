# Skill progressive disclosure
Active contributors: Zachary BENSALEM

Skills let a Turn opt into bounded, versioned workflows without putting every
instruction and resource body into the initial prompt. Fleet exposes Cards
first, loads exact Skills only when authorized and relevant, and reads
individual resources on demand.

## Discovery and selection

Start with `GET /api/skills`. Cards contain:

```text
id, name, description, scope, version, trust, affordances,
resources_available
```

The endpoint and optional ranking query never return instructions, Markdown,
resource bodies, arbitrary Tools, or hidden capability fields. The current
catalog contains five system-trusted bundles:
`data-analysis@1.0.0`, `dspy-rlm@1.0.0`, `long-context@2.0.0`,
`report-builder@1.1.0`, and `workspace-files@1.1.0`.

For deterministic behavior, include exact
`skill_selections` in the Turn request:

```json
{
  "skill_selections": [
    {
      "id": "card-uuid",
      "expected_version": "1.1.0"
    }
  ]
}
```

At most four unique selections are accepted. The resolver verifies both UUID
and version, preserves order, and restricts the Turn to the selected Cards.
Unknown, duplicate, over-limit, or version-mismatched selections produce a
closed `Invalid Skill selection` failure without reflecting private input.
With no selections, the full bounded Card set is visible and the model may
load relevant Skills progressively.

## Loading and resources

`load_skill` is a Run-bound Tool. It requires an authorized ID and optional
exact expected version, admits no more than four loaded Skills, and returns
the Skill Markdown plus declared resource metadata. It emits activation and
loaded evidence with only identity, version, trust, and affordances.

`read_skill_resource` requires that the Skill has already loaded and that the
path is explicitly declared. It returns one UTF-8 body and its media type.
Resources are also best-effort installed into Session Workspace at
`skills/<name>/<resource-path>` when Workspace capability is available.
Installation is idempotent: known successful paths are retained across
partial failures, later calls retry missing paths, and loading is never
undone. The direct resource Tool is always the fallback.

Use the model-facing pattern:

1. inspect Card description and affordances;
2. load only a relevant Skill;
3. read a resource only when its path is relevant;
4. use host Tools separately from Skill guidance; and
5. keep temporary files in Session Workspace and publish final outputs as
   Artifacts.

## Manifest and host boundaries

`SKILL.md` is parsed as a strict manifest. It validates safe names and
versions, bounded descriptions, compatibility, allowlisted affordances,
allowed-tool guidance, relative resource paths, declared bodies, and no
undeclared files. Manifest text supplies discovery and workflow content; it
does not own executable Signature bindings.

Only the host may bind a custom `dspy.Signature`. The binding must require
`request`, `session_context`, `skill_cards`, `attachments`, and a required
string `answer` output. A custom Signature can add JSON-compatible output
fields; `data-analysis` adds `findings`, `metrics`, and `anomalies`. Fleet
recomposes operating instructions around the selected output schema, recursion
availability, interpreter contract, bounded Tools, and exactly one typed
submission. Selecting two custom-Signature Skills is rejected.

## User-facing examples

**Analyze a supplied dataset.** Upload an Attachment, select
`data-analysis@1.0.0`, and ask for verified metrics. The Skill's custom
Signature preserves structured findings while the Attachment remains
immutable.

**Work with a large document.** Select or load `long-context@2.0.0`, then read
its declared chunking resources only if the request needs them. Do not expose
the whole Skill body in the initial request.

**Build a durable report.** Load `report-builder@1.1.0`, draft in Session
Workspace, read back the exact file, and publish an Artifact Candidate only
when the report is complete.

## Source map

| Responsibility | Source |
| --- | --- |
| Manifest parsing | `src/fleet_rlm/skills/manifest.py` |
| Catalog and stable Cards | `src/fleet_rlm/skills/catalog.py` and `src/fleet_rlm/skills/models.py` |
| Progressive Tools and Workspace installation | `src/fleet_rlm/skills/tools.py` |
| Exact selection and custom Signature binding | `src/fleet_rlm/skills/resolver.py` and `src/fleet_rlm/skills/signatures.py` |
| Discovery route and Turn request schema | `src/fleet_rlm/api/routes/skills.py` and `src/fleet_rlm/api/schemas.py` |
| Catalog/manifest behavior | `tests/unit/backend/test_skill_manifest.py` and `tests/unit/backend/test_skill_catalog.py` |
| Selection/Signature behavior | `tests/unit/backend/test_skill_resolver.py`, `tests/unit/backend/test_skill_signatures.py`, and `tests/contracts/backend/test_turn_skill_selections_api.py` |

See [Skills system](systems--skills), [Skills and profiles](primitives--skills-and-profiles),
and [Attachments](features--attachments).
