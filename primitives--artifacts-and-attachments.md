# Artifacts and attachments
Active contributors: Zachary BENSALEM

## Purpose

An **Attachment** is user-provided input selected for a Turn. An **Artifact**
is an authorized generated output. They share Workspace ownership and bounded
byte storage, but have opposite trust direction: Attachments enter a Run,
while Artifact Candidates leave it privately and become public only at Turn
Commit.

## Key abstractions

| Abstraction | Responsibility |
| --- | --- |
| `ArtifactAccess` | Deterministic User and Workspace authority used for every artifact operation. |
| `ArtifactRef` | Safe public metadata: identity, Session/Run lineage, kind, media type, size, and SHA-256 checksum; never a host path. |
| `ArtifactCandidate` | Run-private staged output with ownership, bounded metadata, staging location, and future durable location. |
| `ArtifactPromotion` | Pure validation of candidate ownership, uniqueness, safe locations, size, and checksum before writes. |
| `ArtifactContent` | Authorized metadata plus verified bytes returned by a content read. |
| Attachment lifecycle service | Upload, authorization, integrity validation, and Run staging for user inputs. |

## Invariants

- Attachments and Artifacts are Workspace-owned; access requires the matching
  deterministic User and Workspace scope. A Session or Run ID alone is not
  authorization.
- Attachment IDs in `TurnInput` are unique and bounded. Attachment bytes are
  stored before metadata is published and are staged only for the referenced
  Run.
- Public artifact kinds are `text`, `markdown`, and `json`, with fixed media
  types. Content must be non-empty, within the configured byte limit, and
  represented by its SHA-256 checksum.
- Candidates must belong to the current User, Workspace, Session, and Run.
  Candidate IDs, staging paths, and durable paths are unique; paths are safe,
  and staging and durable locations differ.
- Candidate bytes are read back and checked for exact size and checksum before
  publication. Failed, cancelled, or commit-failed Runs do not publish Artifact
  rows or identities; cleanup may leave only private GC-eligible bytes.
- A committed `ArtifactRef` is the durable output contract. It is separate
  from live Tool/SSE evidence, Session Workspace files, private result
  snapshots, and the original Attachment.

## Related pages

- [Domain primitives](primitives)
- [Sessions and Turns](primitives--sessions-and-turns)
- [Runs and Claims](primitives--runs-and-claims)
- [Artifacts system](systems--artifacts)
- [Lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit)
- [Workspace files](systems--files-workspace)
- [Turn execution](features--turn-execution)

## Key source files

| Source | Role |
| --- | --- |
| `src/fleet_rlm/artifacts/models.py` | Public artifact metadata, private candidates, access scope, and content values. |
| `src/fleet_rlm/artifacts/promotion.py` | Candidate validation and promoted metadata contract. |
| `src/fleet_rlm/artifacts/local_catalog.py` | Local durable artifact catalog and authorized reads. |
| `src/fleet_rlm/artifacts/safety.py` | Kind, title, path, and content-size validation. |
| `src/fleet_rlm/chat/run_preparation.py` | Attachment validation and staging during Turn preparation. |
| `src/fleet_rlm/chat/run_lifecycle.py` | Candidate promotion and commit-gated publication. |
| `src/fleet_rlm/persistence/repositories/artifacts.py` | Durable artifact metadata persistence. |
| `src/fleet_rlm/persistence/repositories/attachments.py` | Durable Attachment metadata persistence. |
| `tests/unit/backend/test_artifact_reader_and_promotion.py` | Candidate integrity and promotion policy coverage. |
| `tests/unit/backend/test_attachment_artifact_durability.py` | Attachment and Artifact durability coverage. |
