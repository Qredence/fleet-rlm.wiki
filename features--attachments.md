# Attachments
Active contributors: Zachary BENSALEM


Attachments are durable files the operator uploads once and then references from a Turn. This page covers the upload flow, integrity verification, Run staging, and byte budgets. See [artifacts publication](features--artifacts-publication) for committed Run outputs and [workspace files](features--workspace-files) for the Session Workspace.

## Purpose

A Turn often needs input files: data, documents, or reference material. The operator uploads an Attachment once, the backend stores it durably, verifies its integrity, and stages a private copy into the Run's sandbox before the RLM starts. The RLM can then read the staged file and reason over it.

## How it works

Upload goes through `POST /api/attachments`, handled by `AttachmentLifecycleService`.

1. **Upload bytes.** The streamed body is read in chunks (`chunk_bytes=64 KiB`). If the total exceeds `max_upload_bytes` (default 10485760, about 10 MiB) the upload fails. The filename is sanitized and the size is validated.
2. **Compute metadata.** The service generates an Attachment id, computes the SHA-256 checksum and byte size, and builds an `AttachmentRef` with the sanitized filename and content type.
3. **Write bytes before metadata.** The blob is written to Workspace Volume Scope first, then the catalog row is created. If the catalog write fails, the blob is rolled back. This ordering means a metadata row never points at missing bytes.
4. **Serve metadata.** `GET /api/attachments/{attachment_id}` returns the metadata record.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant R as POST /attachments
    participant S as AttachmentLifecycleService
    participant Vol as Volume Scope
    participant Cat as Attachment Catalog
    Op->>R: upload file (streamed)
    R->>S: upload(access, upload)
    S->>S: chunked read + size check
    S->>S: sha256 + AttachmentRef
    S->>Vol: write blob
    S->>Cat: create metadata row
    Cat-->>S: ok
    S-->>R: AttachmentResponse (201)
```

### Run staging

When a Turn references Attachment ids, preparation stages them into the Run's sandbox:

- `prepare_run()` reads each referenced blob and re-verifies that the byte size and SHA-256 match the stored metadata. A mismatch raises an integrity error and fails the Turn.
- Staged files are written to private Run paths via `write_private` and registered as `PreparedAttachments`. If staging fails midway, already-written staging paths are rolled back.
- The staged paths are exposed to the RLM through the interpreter context capsule, so the model can read them during execution.

### Budgets

- `max_upload_bytes` caps the total size of one uploaded Attachment (default 10485760 bytes).
- Duplicate Attachment ids in one selection fail validation.
- The same `max_upload_bytes` value also bounds the Workspace and memory file sizes across the runtime (`src/fleet_rlm/config.py`).

## Integration points

- `src/fleet_rlm/api/routes/attachments.py` owns the upload and metadata routes.
- `src/fleet_rlm/files/lifecycle.py` is `AttachmentLifecycleService` (upload, authorization, integrity, staging).
- `src/fleet_rlm/chat/run_preparation.py` stages referenced Attachments during `prepare_run`.
- `src/fleet_rlm/daytona/run_environment.py` wires the blob gateway and size limits.

## Entry points for modification

- To change the upload cap, edit `max_upload_bytes` in `src/fleet_rlm/config.py`.
- To change upload or staging policy, edit `AttachmentLifecycleService` in `src/fleet_rlm/files/lifecycle.py`.
- To change the attachment routes, edit `src/fleet_rlm/api/routes/attachments.py`.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/api/routes/attachments.py` | Upload and metadata HTTP routes |
| `src/fleet_rlm/files/lifecycle.py` | `AttachmentLifecycleService` lifecycle |
| `src/fleet_rlm/chat/run_preparation.py` | Run staging of referenced Attachments |
| `src/fleet_rlm/files/models.py` | Attachment models (`AttachmentRef`, `PreparedAttachments`) |
| `src/fleet_rlm/config.py` | `max_upload_bytes` setting |
