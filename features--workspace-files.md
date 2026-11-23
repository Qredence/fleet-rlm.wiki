# Workspace files

**Active contributors:** Zachary BENSALEM

Use a Session's **Files** panel to upload inputs and inspect outputs under `/workspace`. Postgres stores the file index (including path, kind, SHA-256, and size); file bytes live on the Daytona Volume. The browser lists registered files, not everything on the sandbox filesystem. See [Sandboxes](systems--sandboxes) and [Persistence](systems--persistence) for how they fit together.

## Upload inputs and find Artifacts

| Kind | Sandbox path | How it appears |
| --- | --- | --- |
| Input | `/workspace/files/<filename>` | Use **Upload files** or drop files in the Files panel. In chat, use **Add to chat → Files and attachments** or drop files onto the composer. |
| Artifact | `/workspace/artifacts/<path>` | Ask Fleet to write an output there. At the end of a successful Turn, Fleet discovers new or changed outputs, registers them, and shows Artifacts in the transcript and the Files panel. |

The browser uploads queued inputs one at a time as multipart requests to `POST /api/sessions/{id}/files`. A first upload can start the sandbox before you send a prompt. Uploading a file with the same name replaces that input path. The upload route rejects unsafe filenames and returns `409` if it finds a running Root Run. **In workspace** means the file was uploaded; it is not embedded in the chat payload. Retry failed uploads from their chips, or dismiss the chips to unblock Send. Dismissing an uploaded chip does not delete the file. Later Turns can use the Session's registered inputs without reattaching them.

## Preview or download

Select a file in the Files panel or the transcript's **Artifacts** section. Both preview and download read through `GET /api/sessions/{id}/files/{path}`. The **Download** action saves the full response under the file's basename. An Artifact link in an older Turn opens the current file at that path, not a saved copy of its earlier contents.

| Format | Browser preview |
| --- | --- |
| Supported text and code (for example CSV, JSON, Python, and logs) | First 128 KiB, displayed as text. |
| Markdown | First 128 KiB, rendered without raw HTML, links, or images. Generated `SKILL.md` previews show the raw text instead. |
| Supported images and PDF | Up to 20 MiB. Images display inline; PDFs are rendered one page at a time with PDF.js. |
| Other formats or oversized media | Download instead. |

These are browser preview limits, not upload limits. The file endpoint returns an attachment rather than serving workspace content as a web page.

## Install a generated Skill

Open an Artifact whose basename is exactly `SKILL.md`. Review the raw instructions and YAML. **Install skill** is available when the complete file is at most 64 KiB and the browser can compute its SHA-256 with Web Crypto. Clicking it posts the path and reviewed digest to `/api/sessions/{id}/skills`; the server compares the digest with both the stored record and current bytes before validating and installing the Skill. If the Artifact changed, reopen the preview to review the current contents. A successful installation refreshes the shared Skills list for all Sessions. See [Skills](systems--skills) for registry and deployment details.

**Key source files:** `frontend/src/hooks/use-workspace-files.ts`, `frontend/src/components/agent/WorkspaceSidePanel.tsx`, `frontend/src/components/agent/FileTree.tsx`, `frontend/src/components/agent/FilePreview.tsx`, `frontend/src/components/agent/PdfPreview.tsx`, `frontend/src/lib/api.ts`, `backend/src/fleet_rlm/api.py`, and `backend/src/fleet_rlm/interpreter.py`.
