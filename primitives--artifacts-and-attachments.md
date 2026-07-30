# Artifacts and attachments

Attachments are operator uploads that flow into a Run; Artifacts are Run outputs that become durable only at Turn Commit. Both are integrity-checked by SHA-256, and neither exposes host paths to API clients.

## Attachment

The domain types live in `src/fleet_rlm/files/models.py`. `AttachmentRef` is the safe public metadata: id, filename, content type, byte size, and checksum. `AttachmentUpload` wraps an async byte source at intake. The durable row (`AttachmentRow`, table `fleet_attachments`) enforces non-negative size and a 64-character checksum and keeps the storage reference private.

Attachments are staged per Run. `PreparedAttachment` is authorized, integrity-checked metadata for one Run, `StagedAttachment` is the Fleet-controlled sandbox path (for example under `.../attachments/{id}` on the mount), and `PreparedAttachments` carries both views. `RunAttachmentSink` abstracts the private byte access used during execution, and `AttachmentLifecycleService` orchestrates prepare, stage, and cleanup. Transfer into the sandbox rides a `dspy.SandboxSerializable` payload built in `src/fleet_rlm/rlm/inputs.py`, so the model sees staged paths rather than raw bytes. Up to 32 unique Attachments may be selected per [TurnInput](primitives--sessions-and-turns).

## Artifact

Domain types sit in `src/fleet_rlm/artifacts/models.py`. `ArtifactKind` is closed to `text`, `markdown`, and `json`, each with a fixed media type and extension. `ArtifactRef` is the safe metadata handed to API clients and turn context; `ArtifactContent` pairs that metadata with verified bytes on download.

The lifecycle has two halves:

1. **Candidate.** During a Run, output that should outlive the Turn exists privately as an `ArtifactCandidate` with staging and durable paths, identity for user, workspace, session, run, size, and checksum.
2. **Promotion.** At Turn Commit, `ArtifactPromotion` in `src/fleet_rlm/artifacts/promotion.py` validates the entire batch before any durable byte write: ownership must match the Turn, ids and paths must be unique, staging and durable paths must differ, paths must be clean POSIX without `..` or backslashes, size must be between 1 byte and the configured cap, and the checksum must be a well-formed SHA-256. Only then are bytes written and the `ArtifactRow` written in the same atomic state transaction as the Turn rows. Content validation in `src/fleet_rlm/artifacts/safety.py` caps bodies at 10 MiB by default, rejects empty content, sanitizes titles, and requires JSON kinds to parse as JSON.

## Invariants and boundaries

- Nothing becomes an Artifact outside a successful commit; failed and cancelled Runs leave no durable output.
- Downloads are verifiable: `ArtifactContent` checksums match the stored `checksum_sha256`.
- The private `result.json` snapshot from `src/fleet_rlm/result_snapshot.py` is not an Artifact and is not downloadable.
- Deno Runs cannot promote Artifacts; the reduced local runtime has no durable promotion path.

For sandbox-side staging and workspace storage details see [Artifacts](systems--artifacts) and [Files and workspace](systems--files-workspace).
