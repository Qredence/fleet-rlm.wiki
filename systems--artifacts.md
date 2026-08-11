# Attachments and Artifacts storage
Active contributors: Zachary BENSALEM

Fleet has two complementary file lifecycles. An **Attachment** is immutable
user input that can be selected for a Turn. An **Artifact Candidate** is
generated output staged by one Run. An **Artifact** exists only after
`RunLifecycle.finish()` validates the candidate and the successful Turn commit
publishes its metadata.

## Volume layout

The Workspace Volume is addressed through validated logical paths, not host
paths:

```text
<volume>/
├── attachments/<attachment-id>/{blob,meta.json}
├── artifacts/<artifact-id>/{blob,meta.json}
└── sessions/<session-id>/runs/<run-id>/
    ├── attachments/<attachment-id>/<filename>
    ├── artifacts/<candidate-id>.<ext>
    └── result.json
```

`result.json` is an optional private result snapshot and is not an Artifact,
API resource, or replay source. The public API returns opaque IDs, metadata,
checksums, and content; it does not disclose these logical or host storage
references.

## Attachment lifecycle

1. `POST /api/attachments` streams an upload in bounded chunks.
2. The filename is sanitized, the byte limit is enforced, and SHA-256 is
   computed over the complete bytes.
3. The blob is written before catalog metadata. If metadata creation fails,
   the blob is removed best-effort.
4. `GET /api/attachments/{id}` returns metadata only, authorized against the
   local User and Workspace.
5. Turn preparation reauthorizes the selected IDs as one batch, reads each
   blob, verifies byte count and checksum, and stages a private copy under the
   Run.
6. `read_attachment` rechecks the staged opaque ID on every Tool call. Text is
   returned as UTF-8; binary data is returned as base64. Public evidence keeps
   only Attachment ID, filename, size, content type, and encoding.

Selection preserves request order. Duplicate IDs and missing or cross-scope
IDs fail closed. If staging one of several Attachments fails, already-staged
Run copies are rolled back.

## Artifact Candidate lifecycle

`create_artifact(kind, content, title)` accepts only text, markdown, or JSON.
It encodes and validates the body, sanitizes the title, writes the bytes under
the Run's private artifact staging directory, and returns a candidate ID,
kind, title, size, and checksum. `publish_workspace_artifact(path, kind, ...)`
performs the same staging step from an existing Session Workspace text file;
an optional expected SHA-256 guards against publishing a changed file.

Candidates carry ownership (`user_id`, `workspace_id`, `session_id`, `run_id`),
kind, media type, byte size, checksum, staging path, and durable path.
`ArtifactPromotion.validate()` checks the complete batch before publication:

- all ownership fields match the claimed Run;
- candidate IDs, staging paths, and durable paths are unique;
- staging and durable locations differ and contain no traversal, backslash, or
  NUL;
- size is between one byte and the configured artifact limit; and
- checksums are exactly 64 hexadecimal characters.

After validation, `RunLifecycle.finish()` reads staged bytes, verifies both
size and SHA-256, writes durable artifact blobs, builds the committed result,
and atomically commits Turn state plus Artifact metadata. A failure at any
pre-commit stage removes published bytes, staging bytes, and any snapshot
bytes best-effort, then records a closed commit failure. Staging cleanup may be
delegated to the cleanup supervisor after a successful commit.

```mermaid
flowchart LR
    T[Run Tool] --> S[private staging path]
    S --> V{ownership, size, path, checksum}
    V -- reject --> R[rollback]
    V -- accept --> P[durable artifact blob]
    P --> C[Turn Commit + ArtifactRow]
    C --> D[metadata/content download]
```

## Reading committed Artifacts

`ArtifactReader` first authorizes the opaque Artifact ID through the catalog,
then reads the private blob and verifies byte size and checksum again. Missing
or corrupt bytes are intentionally mapped to `artifact_not_found`; storage
failures use the closed unavailable category.

| Endpoint | Result |
| --- | --- |
| `GET /api/artifacts/{id}` | Metadata: Session, Run, kind, title, media type, size, checksum |
| `GET /api/artifacts/{id}/content` | Verified bytes with content type, length, ETag, attachment filename, and `nosniff` |

The ETag is the quoted SHA-256 checksum. Download filenames are derived from a
sanitized title and the kind extension (`.txt`, `.md`, or `.json`). There is
deliberately no public Artifact-create route: publication is a Run-owned
commit operation.

## Source map

| Responsibility | Source |
| --- | --- |
| Attachment domain values and staging ports | `src/fleet_rlm/files/models.py` |
| Attachment upload, authorization, integrity, and staging | `src/fleet_rlm/files/lifecycle.py` |
| Attachment and Artifact logical paths | `src/fleet_rlm/files/volume_paths.py` |
| Attachment/Artifact Tools | `src/fleet_rlm/files/tools.py` |
| Candidate policy | `src/fleet_rlm/artifacts/promotion.py` |
| Artifact metadata values and reader | `src/fleet_rlm/artifacts/models.py` and `src/fleet_rlm/artifacts/reader.py` |
| Commit ownership | `src/fleet_rlm/chat/run_lifecycle.py` |
| HTTP routes | `src/fleet_rlm/api/routes/attachments.py` and `src/fleet_rlm/api/routes/artifacts.py` |
| Lifecycle and integrity tests | `tests/unit/backend/test_attachment_lifecycle.py` and `tests/unit/backend/test_artifact_reader_and_promotion.py` |

See [Attachment workflows](features--attachments), [Artifact
publication](features--artifacts-publication), and [Turn
pipeline](turn-pipeline/index.md).
