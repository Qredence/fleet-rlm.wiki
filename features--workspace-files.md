# Workspace files
Active contributors: Zachary Bensalem

## Purpose

A session owns a durable file set: uploaded inputs and generated artifacts. Postgres (the `files` table) records each path, SHA-256, size, kind and object key; private object storage holds the bytes; the Daytona sandbox holds a materialised copy at `/workspace/files` and `/workspace/artifacts`. The browser lists, previews and downloads those files from the Workspace side panel and the chat composer.

## Directory layout

- `backend/src/fleet_rlm/http/workspace.py` — upload, list, browse, preview and download routes.
- `backend/src/fleet_rlm/workspace_files.py` — sandbox-side staging, reconciliation, artifact scanning and downloading helpers plus the Python scripts run inside Daytona.
- `backend/src/fleet_rlm/http/turn_workspace.py` — per-turn hydration, inline document retention, artifact publication and workspace retirement.
- `backend/src/fleet_rlm/storage.py` — `ObjectStorage` S3 adapter with checksum verification.
- `backend/src/fleet_rlm/db/files.py` — file manifest writes, inline document registration and the object cleanup queue.
- `frontend/src/hooks/use-workspace-files.ts` — upload queue, merged file list, download.
- `frontend/src/lib/workspace-browser.ts` — Workspace/Artifacts tab selection state.
- `frontend/src/components/agent/` — `FileTree.tsx`, `frontend/src/components/agent/FilePreview.tsx`, `PdfPreview.tsx`, `InlineMessagePreview.tsx`, `WorkspaceAttachments.tsx`, `WorkspaceSidePanel.tsx`, `ChatComposer.tsx`, `SessionWorkspace.tsx`.

## Key abstractions

| Concept | Where | Meaning |
| --- | --- | --- |
| `File` record | `backend/src/fleet_rlm/db/models.py` | One row per `(session_id, path)` with `kind` (`input` or `artifact`), `sha256`, `size_bytes`, `object_key` and optional `origin_run_id`. |
| `StagedFile` | `backend/src/fleet_rlm/db/models.py` | Typed dict used to publish files into the manifest. |
| `ObjectStorage` | `backend/src/fleet_rlm/storage.py` | Session-prefixed S3 storage (`sessions/<session_id>/<hex>`), multipart upload with SHA-256 metadata, read-back verification. |
| `ObjectCleanup` | `backend/src/fleet_rlm/db/files.py` | Durable queue of object keys that may be unreferenced (failed uploads, replaced manifests). |
| `WorkspaceEntry` | `backend/src/fleet_rlm/http/workspace.py` | Browse row: `path`, `size_bytes`, `revision`. |
| `ArtifactPublicationLimit` / `ArtifactScanLimit` / `ArtifactSizeMismatch` | `backend/src/fleet_rlm/workspace_files.py` | Publication and scan budget failures. |
| `WorkspaceFileEntry` | `frontend/src/lib/messages.ts` | Browser row merging registered files (`input`/`artifact`) and live sandbox entries (`workspace`). |

## How it works

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as http/workspace.py
    participant DB as Postgres
    participant O as ObjectStorage
    participant D as Daytona
    B->>W: POST /api/sessions/{id}/files (multipart, 1 file)
    W->>DB: lock_member, require idle, set upload_key (session lease)
    W->>O: put(key, local, register=upload_id)
    O->>DB: register_object_write (ObjectCleanup row)
    O-->>W: sha256, size (read-back verified)
    W->>DB: upsert_file_record (path files/{name}, kind input)
    W-->>B: FileView
    Note over W,DB: On failure release_upload clears the lease; _try_object_cleanup reclaims stale keys.
```

### Uploads and limits

`POST /api/sessions/{session_id}/files` accepts one `UploadFile`. The filename must pass `_safe_component`; the stored path is `files/{name}` and the `files/inline-message-` prefix is rejected as reserved. The route declares `max_body_size=100 * 1024 * 1024` and `form_limits={"max_files": 1, "max_fields": 4, "max_part_size": 64 * 1024}`. The session must be idle and must not already have an upload lease; conflicts return 409. The upload is written to a temporary directory, uploaded to object storage, and recorded with `kind="input"`.

`GET /api/sessions/{session_id}/files` lists committed records ordered by path.

### Workspace browsing, preview and download

`GET /api/sessions/{session_id}/workspace` merges registered input records with a live listing of the sandbox workspace. `_browsable_workspace_path` excludes the `artifacts` root and any `.git` component. The sandbox scan runs a Python `os.fwalk` script and refuses more than 5,000 files with 413 (`WorkspaceBrowseLimit`). If the sandbox is gone or cleanup is pending, only registered records are returned.

`GET /api/sessions/{session_id}/workspace/{file_path:path}` serves an inline preview. It first checks for a committed `File` record and enforces a 1 MiB cap (413 above it); otherwise it reads from the sandbox with a component-by-component `O_NOFOLLOW` open, which blocks symlink escapes, again with a 1 MiB cap. Responses use `application/octet-stream` with `Content-Disposition: attachment`.

`GET /api/sessions/{session_id}/files/{file_path:path}` downloads a committed record. It copies from object storage into a temporary file and streams it through `_TemporaryFileResponse`, which unlinks the file after the response completes. Missing objects trigger one retry against the current manifest row for that path.

### Sandbox hydration

Before a turn runs, `_hydrate_workspace` in `backend/src/fleet_rlm/http/turn_workspace.py` makes `/workspace/files` and `/workspace/artifacts` match the manifest. On a fresh sandbox it calls `reset_managed_workspace`, which removes both directories and recreates them. On a reused sandbox it calls `reconcile_managed_workspace`: a Python script keeps only regular, single-link files whose path and `(sha256, size)` match the manifest, deleting everything else. Manifests over 64 KiB skip reconciliation and reset instead. Remaining files are downloaded with up to four concurrent workers and uploaded with `upload_workspace_file`, which verifies the SHA-256 and size inside the sandbox after upload.

### Inline large messages

Messages longer than `INLINE_DOCUMENT_MIN_CHARS` (16,384 characters) are saved as input files under `files/inline-message-<run_id>.txt` (`INLINE_DOCUMENT_PREFIX` is `files/inline-message-`). `_retain_inline_documents` also backfills unpublished inline documents for older completed turns in the session, then publishes them as root inputs. In the browser `isInlineDocument` routes these to `InlineMessagePages`, which paginates the full text instead of truncating it. The chat request body cap is 1 MiB by default; `FLEET_CHAT_MAX_BODY_BYTES` raises it (see the runbook).

### Artifact publication

After a turn, `_stage_turn_artifacts` scans `/workspace/artifacts`. `list_new_artifacts` writes the known manifest to `/tmp/fleet-manifest-*.json` and runs a Python walk that hashes only files whose `(sha256, size)` differ from the manifest. Budgets:

- scan: `artifact_scan_max_entries` (default 10,000), `artifact_scan_max_bytes` (default 2 GiB hashed), depth 64 nested directories; exceeding any raises `ArtifactScanLimit`.
- publication: `artifact_max_files` (default 32), `artifact_max_file_bytes` (default 64 MiB), `artifact_max_total_bytes` (default 128 MiB); exceeding any raises `ArtifactPublicationLimit`.

`publication_candidates` keeps only paths under `artifacts/` with no `:` or `%` components. Each artifact is streamed out with a progress callback that cancels if the file exceeds its scanned size (`ArtifactSizeMismatch`), re-verified in object storage, then published with `kind="artifact"`. `required_paths` lets a dispatched turn reject publication when expected artifacts are missing.

### Manifest integrity and storage across VM replacement

Every download or hydration checks the size and SHA-256 against the recorded `sha256`. A reused sandbox is reconciled rather than trusted, so a replaced or stale Daytona VM is repopulated from object storage on the next turn. `_retire_workspace` deletes the Daytona VM and logs failures without failing the turn; `_chat_sandbox` retires a sandbox flagged with `sandbox_needs_cleanup` before reusing a session.

### Replaced files, deletion and retention

`_publish_files` upserts on the unique `(session_id, path)` constraint. `replaced_file_paths` rejects a manifest that makes a path both file and directory and returns shadowed paths for deletion. Every superseded `object_key` (replaced content or shadowed path) is inserted into `ObjectCleanup` inside the same transaction; keys that are referenced again are removed from the queue. `_try_object_cleanup` reclaims keys that are no longer referenced by any `File` row and either belong to no active root or are not the current upload lease.

Deleting a session marks it `deleting` after checking idleness and upload state. `release_deleting_session` deletes the VM, reclaims discarded objects, deletes all `sessions/<id>/` objects (including pending multipart uploads) and finally removes the row; `File` rows cascade. The CLI `fleet-rlm resume-session-deletes` retries interrupted deletions.

## Integration points

- Turn execution calls `_hydrate_workspace` and `_stage_turn_artifacts`; see `features/turns.md`.
- Project files are a separate store (`features/project-workspaces.md`); a thread upload can be reviewed and saved into a project through `SessionWorkspace`.
- Download routes feed the skill installer (`features/skill-installation.md`) and the browser previews.
- Persistence and object-storage models are described in `systems/persistence.md`.

## Key source files

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/http/workspace.py` | File upload/list/browse/download routes and `FileView`. |
| `backend/src/fleet_rlm/workspace_files.py` | Sandbox staging scripts, reconciliation, scanning, budgets. |
| `backend/src/fleet_rlm/http/turn_workspace.py` | `_hydrate_workspace`, `_retain_inline_documents`, `_stage_turn_artifacts`, `_retire_workspace`. |
| `backend/src/fleet_rlm/db/files.py` | Manifest upserts, inline documents, cleanup queue. |
| `backend/src/fleet_rlm/storage.py` | `ObjectStorage` put/download/delete and verification. |
| `backend/src/fleet_rlm/config.py` | `artifact_scan_max_*`, `artifact_max_*` settings. |
| `frontend/src/hooks/use-workspace-files.ts` | Upload queue, file list merging, downloads. |
| `frontend/src/lib/workspace-browser.ts` | Tabs, selection reducer, inline document detection. |
| `frontend/src/components/agent/SessionWorkspace.tsx` | File panel state, project save review. |

## Entry points for modification

- Change upload constraints: the `upload_file` route decorator and `store.INLINE_DOCUMENT_*` constants.
- Change artifact or scan limits: the `Settings` fields prefixed `artifact_` in `backend/src/fleet_rlm/config.py`.
- Change what appears in browsing: `_browsable_workspace_path` and `list_workspace_files`.
- Change preview behaviour or size limits: `frontend/src/components/agent/FilePreview.tsx` (`textLimit` 128 KiB, `mediaLimit` 20 MiB, `skillLimit` 64 KiB) and `read_browsable_workspace_file` (1 MiB).
- Change hydration or reconciliation: `reconcile_managed_workspace` and `_hydrate_workspace`.
