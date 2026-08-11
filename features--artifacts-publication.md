# Artifact publication
Active contributors: Zachary BENSALEM

Artifacts are committed, integrity-checked generated outputs. The model does
not create a public Artifact directly: it creates a private Artifact Candidate
whose visibility is gated by successful Turn Commit.

## Create or publish

Use `create_artifact(kind, content, title)` for generated text, Markdown, or
JSON. Use `publish_workspace_artifact(path, kind, title, expected_sha256)` to
stage an existing Session Workspace text file. Both operations:

1. validate the kind and UTF-8 content;
2. enforce the configured maximum size;
3. sanitize the title;
4. compute byte size and SHA-256;
5. write bytes under the current Run's private staging directory; and
6. return candidate metadata, not a public download URL.

The workspace publication form optionally compares a supplied checksum before
staging, preventing an edit/write race from publishing an older revision.

## Commit gate

At `RunLifecycle.finish()` Fleet validates the complete candidate batch:
ownership must match the claimed Run, IDs and logical locations must be unique,
staging and durable paths must be distinct and safe, sizes must be within
limits, and checksums must have the required shape. It then reads every staged
candidate and verifies exact bytes and checksum before writing durable blobs.

The successful path is:

```mermaid
sequenceDiagram
    participant R as RLM Run
    participant V as Volume staging
    participant L as RunLifecycle
    participant DB as Turn store
    participant U as Client
    R->>V: create candidate
    R->>L: finish(outcome)
    L->>V: read + verify candidate bytes
    L->>V: write durable artifact blob
    L->>DB: commit Turn and Artifact metadata atomically
    DB-->>U: committed result includes Artifact part
    U->>V: GET /api/artifacts/{id}/content
```

If any validation, read, provider write, claim, or database commit step fails,
Fleet removes durable writes, staging bytes, and private result snapshots
best-effort and settles the Run as a closed commit failure. After the Turn is
committed, the optional `result.json` snapshot and post-commit Memory Candidate
promotion are fail-soft side effects; neither can undo the committed Turn.

## Download

`GET /api/artifacts/{id}` returns metadata. The committed assistant projection
may include an Artifact part containing ID, kind, title, media type, byte size,
and checksum. `GET /api/artifacts/{id}/content` reads through the ownership
catalog and verifies the stored blob again before returning bytes.

The response uses the kind media type, `Content-Length`, quoted SHA-256 ETag,
safe attachment filename, and `X-Content-Type-Options: nosniff`. Corrupt or
missing bytes are reported as not found rather than exposing storage details.
There is no public create endpoint; publication stays coupled to a successful
Run.

| Kind | Media type | Extension |
| --- | --- | --- |
| `text` | `text/plain` | `.txt` |
| `markdown` | `text/markdown` | `.md` |
| `json` | `application/json` | `.json` |

## User-facing pattern

Use Session Workspace for drafts and intermediate files. When the result is
ready, either call `create_artifact` with the final body or read back a
Workspace file and call `publish_workspace_artifact`. Wait for the Turn's
finish event before presenting the Artifact ID as durable. Download it through
the Artifact endpoint; do not infer or expose Volume paths.

## Source map

| Responsibility | Source |
| --- | --- |
| Artifact and candidate values | `src/fleet_rlm/artifacts/models.py` |
| Candidate validation | `src/fleet_rlm/artifacts/promotion.py` |
| Candidate Tools | `src/fleet_rlm/files/tools.py` |
| Commit and rollback | `src/fleet_rlm/chat/run_lifecycle.py` |
| Verified reader | `src/fleet_rlm/artifacts/reader.py` |
| HTTP route | `src/fleet_rlm/api/routes/artifacts.py` |
| Tests | `tests/unit/backend/test_artifact_reader_and_promotion.py` and `tests/contracts/backend/test_artifacts_api.py` |

See [Artifacts and Attachments storage](systems--artifacts) and [Turn
lifecycle and commit](systems--turn-pipeline--lifecycle-and-commit).
