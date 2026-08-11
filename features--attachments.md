# Attachment workflows
Active contributors: Zachary BENSALEM

Attachments are immutable user-provided inputs owned by the current local
User and Workspace. They are uploaded once, selected by opaque ID for a Turn,
and copied into the Run only after authorization and integrity checks.

## Upload and select

Upload a file with `POST /api/attachments` as multipart form data. Fleet
sanitizes the filename, streams bounded chunks, rejects content over the
configured Attachment limit, and returns:

```json
{
  "id": "opaque-uuid",
  "filename": "report.txt",
  "content_type": "text/plain",
  "byte_size": 6,
  "checksum_sha256": "..."
}
```

The catalog records ownership and an opaque storage reference. A catalog
failure rolls back the already-written blob. `GET /api/attachments/{id}`
returns metadata only and enforces the same User/Workspace scope.

Include up to 32 unique IDs in the Turn request. Turn preparation fetches the
catalog rows as one authorized batch, preserves request order, reads each blob,
and compares both byte size and SHA-256 against metadata. Missing, cross-scope,
duplicate, or corrupt selections fail closed before native execution.

## Read during a Run

Preparation stages verified bytes under the Run-private path
`sessions/{session_id}/runs/{run_id}/attachments/{attachment_id}/{filename}`.
The model receives bounded Attachment metadata, not the full body. It may call
`read_attachment(attachment_id)` when the body is relevant. Every call checks
the opaque ID against the authorized and staged maps.

UTF-8 data is returned as text unless it contains a NUL; binary data is
base64-encoded. Public evidence records Attachment ID, filename, size, and
encoding only. Body content and storage paths stay private. If a later stage
fails, previously staged copies are removed.

## User-facing pattern

1. Upload once and retain the returned ID.
2. Inspect metadata before choosing it for a Turn.
3. Submit the Turn with the IDs and an idempotency key.
4. Ask the model to read a specific Attachment when needed rather than
   exploring all uploads.
5. Treat the Attachment as immutable input; use Workspace files for edits and
   Artifacts for published output.

| Surface | Purpose |
| --- | --- |
| `POST /api/attachments` | Create owned immutable input |
| `GET /api/attachments/{id}` | Read metadata |
| Turn `attachment_ids` | Select up to 32 IDs |
| `read_attachment` | Run-scoped body access |

## Source map

| Responsibility | Source |
| --- | --- |
| Upload and staging service | `src/fleet_rlm/files/lifecycle.py` |
| Attachment DTOs | `src/fleet_rlm/files/models.py` |
| Attachment Tool | `src/fleet_rlm/files/tools.py` |
| HTTP route | `src/fleet_rlm/api/routes/attachments.py` |
| Lifecycle tests | `tests/unit/backend/test_attachment_lifecycle.py` |

See [Attachment and Artifact storage](systems--artifacts) and [Turn
execution](features--turn-execution).
