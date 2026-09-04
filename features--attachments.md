# Attachments
Active contributors: Zachary BENSALEM, Zochory


## Purpose

Attachments let a client upload a file once and reference it from any later
turn in the same workspace. Uploads are durable before any turn sees them,
and bytes are staged privately into each Run's sandbox. Storage topology and
volume layout detail lives in
[systems/files-workspace](systems--files-workspace).

## How it works

### Upload

`POST /api/attachments` accepts one multipart file
(`src/fleet_rlm/api/routes/attachments.py`). `AttachmentLifecycleService`
in `src/fleet_rlm/attachments/lifecycle.py` then:

1. **Sanitizes the filename** with `sanitize_filename` in
   `src/fleet_rlm/attachments/safety.py`: no path separators, no traversal, no
   hidden names, a 255-character allowlist pattern.
2. **Reads the body in 64 KiB chunks** and rejects the upload as soon as it
   exceeds the configured cap (default 10 MiB, `max_upload_bytes` in
   `src/fleet_rlm/config/loader.py`; `DEFAULT_MAX_BYTES` in
   `src/fleet_rlm/attachments/safety.py`). Empty files are rejected.
3. **Computes metadata**: id, byte size, and a SHA-256 checksum.
4. **Writes bytes before metadata.** The blob goes to the Workspace Volume
   first via the blob gateway (`src/fleet_rlm/workspace/storage.py`
   protocol), and only then does the catalog row get created. If catalog
   creation fails, the just-written blob is removed, so a failed upload
   leaves no orphaned bytes and no dangling metadata.

The route returns `AttachmentRef` metadata (id, filename, content type,
byte size, checksum) and never the storage path; storage references stay
private inside `files/lifecycle.py`.

### Authorization

Every operation takes an `AttachmentAccess(user_id, workspace_id)` from the
deterministic local scope (`src/fleet_rlm/api/dependencies.py`). Catalog
lookups are scoped to that pair, so attachments are never shared across
workspaces. Duplicate ids in one selection and references to missing ids
both fail closed.

### Run staging and integrity

When a turn lists `attachment_ids`, preparation calls
`AttachmentLifecycleService.prepare_run`, which:

- re-reads each blob and verifies byte size and SHA-256 against the stored
  metadata, raising `AttachmentIntegrityError` on any mismatch;
- writes the verified bytes to a private Run path
  (`sessions/{session_id}/.../attachments/{id}`) through a
  `RunAttachmentSink`, rolling back already-staged files in reverse order on
  failure;
- hands the RLM only the sandbox paths and bounded metadata, so the model
  sees attachment facts without host paths.

This is how turn-time reference validation works: an attachment id that
cannot be resolved, authorized, or integrity-verified fails the turn during
preparation with a closed public message, never mid-stream.

## Integration points

- [Turn execution](features--turn-execution): staging happens inside preparation.
- [systems/daytona-runtime](../systems/daytona-runtime/): the Workspace
  Volume gateway stores the bytes.
- [artifacts-publication](features--artifacts-publication): the opposite direction,
  outputs instead of inputs, sharing the volume/catalog split.

## Key source files

| Path | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/attachments.py` | Upload and metadata routes |
| `src/fleet_rlm/attachments/lifecycle.py` | Upload ordering, authorization, integrity, Run staging |
| `src/fleet_rlm/workspace/models.py` | `AttachmentRef`, `AttachmentAccess`, staging types |
| `src/fleet_rlm/workspace/storage.py` | Volume blob/tree storage protocols |
| `src/fleet_rlm/attachments/safety.py` | Filename sanitization and the 10 MiB default cap |
