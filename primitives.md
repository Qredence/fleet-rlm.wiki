# Primitives

Active contributors: Zachary Bensalem

## Purpose

Fleet RLM Lite has a small set of domain objects that carry meaning across several
subsystems. A Turn is written by the API, executed by the engine, observed by the
sandbox manager, and committed by the Store. A Route appears in triage, in the
FleetTask input, in persisted Turn records, in traces, and in gold labels. These
objects are the vocabulary the rest of the system shares; the pages in this
section describe each one at the level of its invariants rather than at the level
of one subsystem.

This index is a map, not an introduction to the architecture. For the runtime
boundaries, read `ARCHITECTURE.md` or the [architecture overview](overview--architecture).

## The primitives

| Primitive | What it identifies | Systems that use it |
| --- | --- | --- |
| Session and Turn | A private runtime and one request executed inside it | API, `SessionRuntime`, engine, sandbox manager, Store, replay, evaluation |
| Idempotency key and task digest | Which request a Turn is, and whether a retry matches it | API, `store/db.py`, Turn runner, TUI |
| Route | How a Turn is executed (`direct`, `flex`, `rlm`) | Triage signature, `AdaptiveFleetEngine`, persisted Turn, traces, datasets, gold labels |
| DSPy signature | A typed model contract with stable field names | Engine programs, GEPA, judges, Skill selection, batched Jev decisions |
| Workspace dataset | One content-addressed file handle passed as Turn context | API context selection, `SessionRuntime`, Flex, RLM, evidence |
| Skill | A reviewed instruction bundle the model may load | `skills.py`, sandbox `/workspace/skills`, triage, engine Skill selection, catalog |
| Learned note | An unreviewed observation produced by a Turn | Turn commit, shared `/learned` mount, memory summary, diagnostics |
| Memory record | A reviewed or unreviewed stored fact with sources | Store `fleet_lite_memories`, Turn preparation, API memory routes |
| Artifact | A file under the workspace `artifacts/` root | Workspace, promotion from children, Turn completion, evidence, GEPA |
| Execution evidence | Host-observed receipts about what actually ran | Sandbox manager, engine, Turn trace, `fleet_metric`, MLflow diagnostics |

## How the objects relate

```mermaid
graph LR
    Session --> Turn
    Turn --> Route
    Turn --> Signature
    Turn --> WorkspaceDataset
    Turn --> Skill
    Turn --> LearnedNote
    Turn --> MemoryRecord
    Turn --> Artifact
    Turn --> Evidence
    LearnedNote --> MemorySummary
    MemoryRecord --> MemorySummary
    Artifact --> Evidence
    Evidence --> FleetMetric
```

The relationships are containment and provenance, not inheritance. A Turn owns the
inputs it used and the outputs it produced; evidence is collected by the host and
attached to the Turn after the program returns; a LearnedNote is persisted as
unreviewed text on the shared mount while a MemoryRecord is a row with a review
flag and sources.

## Invariants shared by all primitives

- Identity strings that become filesystem paths or database keys are validated
  first. Session and memory IDs go through `validate_session_id`; workspace paths
  go through the root allowlist in `src/fleet_rlm/workspace.py`.
- Generated Python only runs in Daytona. Primitive objects that cross into the
  sandbox are serialized as metadata, not executed on the host.
- Unknown is a real state. A Turn whose remote work may have run is failed, not
  retried; an artifact whose deletion was not observed is `unknown`, not
  `deleted`.
- Candidate self-reports are not evidence. Usage counters and artifact digests are
  collected by the host, and scoring reads those.
- Redaction happens where user or model text is captured. Learned notes and
  traces pass through the redaction helpers in `src/fleet_rlm/observability.py`.

## Where each primitive is defined

| Primitive | Definition site |
| --- | --- |
| Session runtime | `src/fleet_rlm/session.py` |
| Turn lifecycle | `src/fleet_rlm/engine/turn.py`, `src/fleet_rlm/store/db.py` |
| Route, signatures, stopping rules | `src/fleet_rlm/engine/signatures.py` |
| Workspace paths and datasets | `src/fleet_rlm/workspace.py` |
| Skills | `src/fleet_rlm/skills.py` |
| Learned notes | `src/fleet_rlm/sandbox/manager.py`, `src/fleet_rlm/engine/turn.py` |
| Memories | `src/fleet_rlm/store/db.py` |
| Artifacts and evidence | `src/fleet_rlm/sandbox/manager.py`, `src/fleet_rlm/optimize/evidence.py` |

## Key source files

| Path | Role |
| --- | --- |
| `src/fleet_rlm/engine/signatures.py` | Route enum, choice types, every DSPy signature, `STOPPING_RULES` |
| `src/fleet_rlm/engine/turn.py` | Turn runner, input preparation, commit, learned-note write |
| `src/fleet_rlm/workspace.py` | ID/path validation, remote `Workspace`, `WorkspaceDataset` |
| `src/fleet_rlm/session.py` | `SessionRuntime` and the runtime registry |
| `src/fleet_rlm/store/db.py` | Sessions, Turns, memories, replay snapshots, migrations |
| `src/fleet_rlm/skills.py` | Skill validation, sync, catalog rendering |
| `src/fleet_rlm/optimize/evidence.py` | Gold schema and host evidence scoring |
| `src/fleet_rlm/api/schemas.py` | Wire shapes for Turn requests, Turn status, memories |

## Pages in this section

- [Sessions and turns](primitives--session-and-turn)
- [Routes and signatures](primitives--routes-and-signatures)
- [Workspace dataset](primitives--workspace-dataset)
- [Skills and notes](primitives--skills-and-notes)
- [Artifacts and evidence](primitives--artifacts-and-evidence)

## Related

- [Glossary](overview--glossary)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Session and workspace](systems--session-and-workspace)
- [Store schema and migrations](systems--store--schema-and-migrations)
- [Data models](reference--data-models)
- [API endpoints](api--endpoints)
