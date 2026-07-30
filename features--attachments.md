# Attachments

Attachments are files an operator uploads before a Turn and passes in by ID. The backend owns integrity and staging; the RLM reads them through a host tool, and durability differs per Run Environment. Internals live in [Files and workspace internals](systems--files-workspace).

## Upload

Uploads go through `POST /api/attachments` before the Turn starts (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/api/routes/attachments.py`). `AttachmentLifecycleService.upload()` streams the body in 64 KiB chunks, rejects anything over the 10 MiB `max_upload_bytes` default, computes a SHA-256 checksum, and stores the blob plus catalog entry with rollback on partial failure (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/lifecycle.py`, defaults in `/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/config.py`). The response returns an opaque `attachment_id` with filename, content type, byte size, and checksum. `GET /api/attachments/{attachment_id}` returns the same metadata later.

## Turn-time staging

A Turn references attachment IDs, not paths. During preparation, `prepare_run()` re-reads every selected blob, verifies byte size and SHA-256 against the catalog, and stages it privately for that Run (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/lifecycle.py`). Duplicate selections are rejected, and failed verification fails preparation before any streaming begins. Bounded attachment metadata also enters the RLM context directly.

## Read tools

The RLM reads attachment content one ID at a time through the `read_attachment` host tool (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/files/tools.py`). The host re-authorizes the ID against the Turn's prepared attachment set on every call, so an invented or cross-Session ID fails. The public `attachment.read` event records the read but omits the body.

## Per-environment behavior

- **Daytona**: attachments are staged into the Sandbox and persisted durably under the Workspace Volume Scope; the RLM can also publish Artifacts derived from them.
- **Deno**: attachments are prepared and readable by the RLM for that Turn, but nothing is persisted durably and there is no Artifact promotion channel.

The difference shows up only at durability and publication: the upload endpoint, validation, and `read_attachment` tool behave the same in both Run Environments. See [Artifact publication](features--artifacts-publication) for the output side.

## Related pages

- [Turn execution](features--turn-execution)
- [Artifact publication](features--artifacts-publication)
- [Files and workspace internals](systems--files-workspace)
- [REST endpoints](api--rest-endpoints)
