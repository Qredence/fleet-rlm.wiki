# Project workspaces

Active contributors: Zachary Bensalem

## Purpose

A project is a durable container for work that several threads in a trusted workspace share. It owns versioned files, approved knowledge, and a reviewed Skill policy. Each thread (`Session`) can belong to at most one project, chosen at creation, and that membership never changes. Project files are published explicitly from a thread upload or a reviewed answer; they are never created by merely chatting. Generated results also stay in the thread until a person chooses to save them.

This page covers the project catalog, the publication protocol, pinned revisions, project Skills and policy, shared knowledge, archive and cleanup behavior, and the browser experience. Threads themselves belong to `features/turns.md`; uploads and thread artifacts belong to `features/workspace-files.md`; HTTP route details belong to `../api/endpoints.md`; tables and locks belong to `../systems/persistence.md`.

## Directory layout

| Layer | Path | Owns |
| --- | --- | --- |
| Migrations | `backend/alembic/versions/0016_projects.py` .. `0019_project_context.py` | Projects table, session membership trigger, project_files receipts, policy columns, project memories, project_skills, search text |
| Persistence | `backend/src/fleet_rlm/db/projects.py` | Locks, revisions, reserve/publish/abandon, freshness, catalog/search/excerpts, cleanup claims |
| Models | `backend/src/fleet_rlm/db/models.py` | `Project`, `ProjectSkill`, `ProjectFile` rows and check constraints |
| HTTP routes | `backend/src/fleet_rlm/http/projects.py` | Project CRUD, policy, file listing/save/download, search, project Skills |
| Turn integration | `backend/src/fleet_rlm/http/turn_workspace.py` | `ProjectFiles`: pinned staging, verified opens, discovery tools |
| Admission | `backend/src/fleet_rlm/http/chat.py`, `backend/src/fleet_rlm/http/turn_context.py`, `backend/src/fleet_rlm/http/turn.py` | Selected-file validation, policy gating, pinned turn context |
| Maintenance | `backend/src/fleet_rlm/maintenance.py`, `backend/src/fleet_rlm/cli.py` | `cleanup-project-files` command |
| Frontend pages | `frontend/src/pages/ProjectPage.tsx`, `frontend/src/components/Project*.tsx`, `frontend/src/components/SidebarProjects.tsx` | Project home, Threads and Context tabs, dialogs, sidebar rows |
| Frontend state | `frontend/src/hooks/use-projects.ts`, `frontend/src/hooks/use-project-knowledge.ts`, `frontend/src/lib/project-choice.ts`, `frontend/src/lib/context-place.ts`, `frontend/src/lib/project-knowledge.ts` | Save replay, revision conflicts, knowledge search, Context navigation |
| Tests | `backend/tests/test_projects.py`, `backend/tests/test_skill_workflow_fixtures.py`, `frontend/src/pages/ProjectPage.test.tsx`, `frontend/e2e/project-workspace.spec.ts` | Publication, races, retention, policy, UI flows |

## Key abstractions

| Abstraction | Where defined | Role |
| --- | --- | --- |
| `Project` | `backend/src/fleet_rlm/db/models.py` | Row with `name`, monotonic `revision`, `archived_at`, and policy columns (`instructions`, `skill_allowlist`, `default_pins`, `policy_version`) |
| `ProjectFile` receipt | `backend/src/fleet_rlm/db/models.py`, `backend/src/fleet_rlm/db/projects.py` | One save attempt keyed by `(project_id, request_id)`; becomes an immutable committed version with a unique `(project_id, revision)` |
| `Save`, `FileSource`, `AnswerSource` | `backend/src/fleet_rlm/db/projects.py` | The publication request: `request_id`, `path`, `expected_file_id`, and a typed source |
| Freshness verdict | `backend/src/fleet_rlm/db/projects.py` | `source`, `current`, `stale`, or `unknown`, computed from recorded lineage against path heads at a pinned revision |
| `Policy` | `backend/src/fleet_rlm/db/projects.py` | Bounded project guidance (`instructions` <= 2 KiB, `skill_allowlist` <= 64 names, `default_pins` <= 8) plus `policy_version` |
| `ProjectSkill` | `backend/src/fleet_rlm/db/models.py` | A `SKILL.md` owned by one project, resolved only for that project |
| `ProjectFiles` | `backend/src/fleet_rlm/http/turn_workspace.py` | One root turn's pinned view: verified staging, discovery tools, recorded inputs |
| `SaveToProjectDialog` | `frontend/src/components/ProjectDialogs.tsx` | Reviewed save of a thread file or final answer with conflict handling |

## How it works

### Project data model

```mermaid
erDiagram
    PROJECTS ||--o{ SESSIONS : "membership (immutable)"
    PROJECTS ||--o{ PROJECT_FILES : "versions and receipts"
    PROJECTS ||--o{ PROJECT_SKILLS : "owned SKILL.md"
    PROJECTS ||--o{ MEMORIES : "shared knowledge"
    SESSIONS ||--o{ RUNS : "threads"
    SESSIONS ||--o{ FILES : "uploads and artifacts"
    RUNS ||--o{ FILES : "origin_run_id"
    PROJECTS {
        uuid id PK
        text name
        bigint revision
        timestamptz archived_at
        text instructions
        jsonb skill_allowlist
        jsonb default_pins
        bigint policy_version
    }
    PROJECT_FILES {
        uuid id PK
        uuid project_id FK
        text path
        uuid request_id
        char64 request_digest
        uuid expected_file_id
        text object_key
        char64 sha256
        bigint size_bytes
        text source_kind
        uuid source_session_id
        uuid source_file_id
        uuid source_run_id
        jsonb dependency_ids
        text state
        bigint revision
        text search_text
    }
    RUNS {
        uuid id PK
        bigint project_revision
        jsonb project_inputs
        jsonb project_policy
        jsonb settings_snapshot
    }
```

Migration `0016_projects` adds `sessions.project_id` with `ON DELETE RESTRICT` and a trigger that rejects any membership change. `0017_project_files` creates receipts with state constraints (`committed` rows have a positive revision; `staging` and `abandoned` rows have none) and adds root-run pins and `files.origin_run_id`. `0018_project_policy` adds project policy columns, `runs.project_policy`, and the procedure scope check. `0019_project_context` moves shared memories onto projects, adds the detach trigger that keeps project knowledge when its thread is deleted, adds `project_skills`, and adds `project_files.search_text`.

### Path rules and publication

Every saved path is NFC-normalized and must be `<folder>/<name>` where the folder is `sources`, `results`, or `notes`. The filename must pass `_safe_component` (no path separators, colons, percent signs, or other unsafe characters) and must not start with `inline-message-`. Answers can only be saved under `notes/`; any other folder returns 422. Inline chat documents (`files/inline-message-`) cannot be published at all. The save limit is 256 MiB per object.

A publication request carries three things: a fresh `request_id`, the target `path`, and `expected_file_id` (`null` creates only; the current head ID replaces). The source is either a thread file (`session_id`, `file_id`, `sha256`, opaque `version`) or a completed root answer (`session_id`, `run_id`, and the SHA-256 of the UTF-8 answer). The source session must belong to the project, and a file source is rejected if its `version` or `sha256` no longer matches.

```mermaid
sequenceDiagram
    participant B as Browser / client
    participant R as POST /api/projects/{id}/files
    participant DB as Postgres (reserve + publish)
    participant S as Object storage
    B->>R: Save(request_id, path, expected_file_id, source)
    R->>R: Validate path and notes/ rule
    R->>DB: reserve: lock project, check receipt
    alt receipt exists, same digest, committed
        DB-->>R: committed row
        R-->>B: 200 Version
    else receipt exists, staging
        DB-->>R: staging row
        R-->>B: 202 Version + Retry-After: 2
    else receipt abandoned or lease expired
        DB-->>R: gone
        R-->>B: 410 Save abandoned, new request_id
    else new save
        DB->>DB: Validate source, check expected head, size, lineage
        DB-->>R: staging receipt + object_key / answer bytes
        R->>S: Copy verified object or put answer (240 s deadline)
        R->>DB: publish: lock project + receipt, recheck source and head, lease
        DB->>DB: project.revision += 1, assign version, state committed
        R-->>B: 201 Version
    end
```

`reserve` hashes the whole request (`request_digest`) so reusing a `request_id` for different content returns 409. It also records lineage: a person's upload with no `origin_run_id` gets `dependency_ids = []` (a primary source); a derived file or answer gets the sorted IDs from its run's `project_inputs`; unknown lineage is stored as `NULL`. The bytes are copied outside SQL: file sources use `storage.copy_verified` with SHA-256 and size checks, answers are written to a temporary file and uploaded with `put_object`. Text files with safe extensions up to 64 KiB populate `search_text` for full-text search; unsupported formats stay discoverable by path. A transfer runs in a shielded task with a four-minute deadline; the comment in `backend/src/fleet_rlm/http/projects.py` notes a blocking SDK can outlive the deadline, so only the publishing request may commit. On failure the receipt is abandoned, except a lost commit acknowledgement is never treated as permission to delete a committed object.

`publish` runs a second transaction, locks the active project exclusively, re-validates the source, locks the receipt, re-checks the path head, and verifies the five-minute `retry_at` lease. It then increments `project.revision`, assigns that revision to the receipt, and flips the state to `committed`. Unique `(project_id, revision)` makes each committed version an unambiguous snapshot point.

Status codes summarize the protocol: 201 for a new commit, 200 for replaying a committed request, 202 with `Retry-After: 2` while a transfer is pending, 410 when the receipt was abandoned or its lease expired (only a new `request_id` can succeed), 412 when another save moved the path head (`Target changed. Review the current version or choose another path.`), 409 for other named causes (changed source, archived project, request ID reused, active work on archive), 413 for oversized objects, 404 for unknown sources, and 503 with `Retry-After: 2` when storage or the database is unavailable. The browser replays the same body for up to 30 attempts at two seconds (`frontend/src/hooks/use-projects.ts`); only 410 rotates `request_id`.

### Revisions, freshness, and search

Listing project files (`GET /api/projects/{id}/files`) pins a `revision` (default: the project's current revision; a future revision is rejected). Without `path` it returns the newest committed version per path (heads) ordered by path; with `path` it pages full history newest-first. Pages default to 20 entries (maximum 100) and echo the pinned revision so the client can continue without drifting.

Each returned version carries a freshness verdict computed for the pin. A committed upload with empty lineage is `source`. Otherwise the verdict walks recorded dependencies transitively up to eight hops: if any dependency's path has a newer head at the pin, the result is `stale`; if the dependency is missing, unresolved, or cyclic, it is `unknown`; otherwise it is `current`. Missing `dependency_ids` means inputs are unknown, so no freshness claim is made. The UI marks stale rows with a "Source changed" badge and offers **Recompute**; opening an older version shows "Revision N is available" with **Show latest**.

Project search (`GET /api/projects/{id}/search?q=&offset=`) is one SQL query over the visible heads at a pin, approved project memories, and completed root exchanges from sibling threads (excluding the caller's own thread and any deleting session). File entries combine path tokens with `search_text`; exchange entries use the prompt (first 8,192 characters) and answer (first 65,536); memory entries use content. `websearch_to_tsquery('simple', ...)` ranks matches, returns at most 20 leads per page, caps titles at 256 characters and snippets at 480 characters, and gives exchanges a link to `#/sessions/{thread}?run={run}`. Exchange excerpts (`exchange_excerpt`) return at most 4,000 characters per call with `next_offset` for paging and 4,000-character steps.

### Pinned revisions in turns

Admission (`_acquire_root` in `backend/src/fleet_rlm/http/chat.py`) locks the project before the thread, snapshots the project's `revision` and policy, and stores `project_revision`, `project_policy`, and `settings_snapshot` on the root `Run`. Selected project file IDs from the chat payload (maximum 16, one per path in the UI's `project-choice.ts`) are validated before admission: they must be committed files in the session's project (`require_versions`). A selected non-project session returns 422.

Inside `TurnExecution`, `ProjectFiles` stages selected versions into the Daytona sandbox via verified download and `stage_verified_file` before Skill routing, so the Skill selector sees selected project filenames. Staging is bounded to 16 opens and 256 MiB per turn; a failed transfer still counts against the byte budget. A non-selected file can only be opened when it is the path's head at the turn's pinned revision, unless the user selected that older version explicitly. Verified copies are recorded with path, revision, SHA-256, and freshness, and `project_inputs` commits these opened versions on the root run when it finishes.

When a root turn has no workspace files and no selected inputs, it receives up to five pinned catalog entries in `files_manifest` (`project_path`, `file_id`, `revision`) as remote metadata only; child runs omit these entries. The RLM tools return `items`, `revision`, and `next_cursor`:

| Tool | Behavior |
| --- | --- |
| `list_project_files(query, cursor)` | Pinned heads paged 20 at a time by path, optional case-insensitive substring filter |
| `search_project_context(query, cursor)` | The 20-lead search above, offset as an integer cursor |
| `open_project_file(file_id)` | Verified download and staging; returns `path`, `project_path`, `revision`, `freshness`, `sha256` |
| `open_project_excerpt(exchange_id, offset)` | 4,000-character slices of a sibling exchange with its link |

A root turn retains at most 32 discovery pages and excerpts. Cached pages are rechecked for exchange visibility before reuse (deleted threads disappear), and pages containing memory hits are never cached because approval and text change. Activity records every invocation, and only completed file or excerpt opens populate Sources; search matches alone are leads, not citations.

### Project Skills and policy

Policy (`PUT /api/projects/{id}/policy`) replaces `instructions`, `skill_allowlist`, and `default_pins` guarded by `expected_version`; a mismatch returns 409. The HTTP layer canonicalizes Skill names against the registry visible to the project (bundled, globally installed, and the project's own `project_skills`) and rejects unknown or unavailable default pins with 422. `null` allowlist means all available Skills including later installs; `[]` disables Skills. Default pins must be a subset of an explicit allowlist.

Each new root turn applies the frozen policy under the project lock: `_project_skills` narrows the registry to the allowlist, rejects explicitly pinned Skills outside it (422), and rejects missing or unavailable default pins (409) with a message pointing to the project's Skills. Default pins are merged into the turn's pins. A running turn keeps the policy snapshot it started with. Project Skills are validated `SKILL.md` documents installed from a thread artifact when that thread belongs to a project (`_install_project_skill`); their names must not collide with the workspace registry, and claiming an existing name with different bytes returns 409. Deleting a project Skill (`DELETE /api/projects/{id}/skills/{name}`) locks the active project and returns 409 if the Skill is still in `default_pins` or `skill_allowlist`. Project ownership survives deletion of the source thread.

### Shared knowledge

Migration `0019_project_context` gives project memory its own ownership: `memories.project_id`, `origin_session_id`, and `origin_run_id`. Saving into a project thread locks the project before the thread (matching publication lock order). Facts still require approval; sharing a procedure with the project requires explicit approval (`procedure_scope: "project"` needs `approved: true`). On turn retrieval, project turns exclude legacy global facts, and procedure recall prefers local procedures, then project-scoped, then matching global ones. Project search includes only approved project memories.

When a source thread is deleted, the `retain_project_memories` trigger clears live `session_id` and `source_run_id` on project memories while keeping `project_id` and the origin IDs, so shared knowledge and files outlive the thread; sibling exchanges disappear. The Context view labels detached knowledge as "Deleted thread <id>" and offers **Approve for project** or **Remove**.

### Archive, rename, and cleanup

`PATCH /api/projects/{id}` takes `expected_revision` and either a new `name` or `archive: true` (at least one; names are 1–120 characters without control characters). A stale revision returns 409. Archive is refused with 409 "Project still has active work" while any project thread has a running root run, any project thread has an upload within the five-minute `_UPLOAD_LEASE`, or any staging receipt still holds a live `retry_at` lease. Archive sets `archived_at` and still bumps `revision`. Archived projects refuse new saves and Skill removal but all committed versions stay readable; listing accepts `archived=true`.

Abandoned and expired receipts leave tombstones whose objects are removed by the host command `uv run fleet-rlm cleanup-project-files --limit 20`. `claim_cleanup` picks due non-committed receipts ordered by `retry_at` with `FOR UPDATE SKIP LOCKED`. A row older than the one-hour `LATE_COPY_WINDOW` is leased for ten minutes for its final delete (catching late copies from an in-flight transfer); a younger row is scheduled for its final delete at the window's end. After deleting objects outside SQL, `finish_cleanup` retires successful keys by pushing `retry_at` to year 9999, and `retry_cleanup` reschedules failures for another ten minutes. The command exits nonzero on any failure; a crash mid-pass leaves rows leased so the next pass retries.

### Frontend experience

The sidebar's Projects section (`frontend/src/components/SidebarProjects.tsx`) renders each project as one row that opens `/projects/:id`, like a folder. The row stays active inside any of its threads, shows a dot while a thread is working or a thread count otherwise, and offers a menu for **New thread**, **Rename**, and **Archive**. Search in the sidebar matches project names and thread titles. Creating a project, renaming, and archiving go through `ProjectActionDialogs`; the archive confirmation states that archived projects take no new chats or saves but keep files and sessions.

`ProjectPage` splits into a main column for starting a thread and an aside for the project overview with two tabs. The composer collects a task, uploads (which are shared as sources automatically), Skill pins filtered by `skill_allowlist`, a model override, and selected project files shown as `ProjectChoiceChips`. Enter sends the task; Shift+Enter adds a newline. The **Threads** tab renders `ProjectThreads`, grouping the project's threads into Needs you (failed last turn or pending deletion), Working, and Idle, each row linking to the thread. The **Context** tab renders `ProjectContext`, an explorer opening on folders derived from current heads (`sources`, `results`, `notes`) plus Memories, Skills, Recent conversations, and — inside a thread — that thread's Workspace and Draft artifacts.

Context navigation is a place stack (`frontend/src/lib/context-place.ts`): opening a folder or file advances the trail, and back returns focus to the row that led there. Search over Context calls the project search endpoint after a 250 ms pause; because server search matches whole words, local path matches are merged ahead of hits. File rows show size, revision, freshness text, and a destructive "Source changed" badge for stale results with a **Recompute** action that preselects the file and prefills a recompute prompt. Opening a file shows a preview with **Versions** (selected per-version toggles and per-version download), **Use in the next message**, **Download**, and a notice when a newer head or a stale dependency exists. Memories and Skills can be approved, removed, or inspected for ownership (`This project`, `Always used`).

Saving from a thread works through `SaveToProjectDialog` in `ProjectDialogs.tsx`, opened from a file preview, an upload review, or the **Save to project** button beside a completed answer. Uploads and artifacts default to `sources` or `results`; answers default to `notes` and carry only the final answer text plus a SHA-256 computed in the browser. The dialog generates a `request_id` per target, sets `expected_file_id` to the matching head, warns when it will replace an existing revision, and on 412 keeps the dialog and draft open, reloads heads, and offers **Download draft**, **Review replacement** (then a fresh `request_id`), or a different name. After a save, the project revision advances in the sidebar state via `published(id, revision)`. Turn **Sources** (`frontend/src/components/agent/MessageParts.tsx`) appear under a saved answer and list completed project file opens as download links with revision and freshness, consulted threads, and supplied memories; search hits alone never appear.

## Integration points

- Persistence and locking: `../systems/persistence.md` covers pooled runtime connections, project-before-session lock order, and the root unique index. `backend/src/fleet_rlm/db/memories.py` uses the same lock order.
- Turn context: `../systems/agent-runtime.md` describes how `TurnExecution` combines workspace files, skills, memories, and project tools.
- Skills: `../systems/skills.md` covers registry composition, `registry.only(...)`, and project Skill installation.
- Memory: `../systems/memory.md` covers approval, scopes, and consolidation; `../systems/optimization.md` notes that offline dataset replay preserves eligible instructions and excludes unreconstructable project inputs.
- Browser threads and files: `features/turns.md` and `features/workspace-files.md` cover the SessionWorkspace save entry points (Save to project from a file preview, upload, and final answer).
- API reference: `../api/endpoints.md` lists the project routes and payloads.
- Runbooks: `docs/runbooks/operating-fleet-rlm.md#test-project-publication`, `#recover-a-save`, and `#replay-project-actions-offline` describe hosted verification, save recovery, and offline trace replay; `docs/architecture.md#project-storage` is the narrative summary.

## Key source files

| File | Contents |
| --- | --- |
| `backend/src/fleet_rlm/db/projects.py` | `lock_active_project`, `edit_project`, `Policy`, `policy_snapshot`, `edit_policy`, `reserve`/`publish`/`abandon`, cleanup claims, `catalog`, `freshness`, `pinned_version`, `pinned_heads`, `search_context`, `exchange_excerpt`, `visible_exchanges` |
| `backend/src/fleet_rlm/http/projects.py` | Project and policy routes, `_path`, `_transfer`, save status mapping, download, search, project Skills |
| `backend/src/fleet_rlm/db/models.py` | `Project`, `ProjectSkill`, `ProjectFile`, `INLINE_DOCUMENT_PREFIX`, `_UPLOAD_LEASE` |
| `backend/alembic/versions/0016_projects.py`, `0017_project_files.py`, `0018_project_policy.py`, `0019_project_context.py` | Schema and triggers for projects |
| `backend/src/fleet_rlm/http/turn_workspace.py` | `ProjectFiles.open`, `stage_selected`, `inputs`, `catalog_preview`, discovery tools and cache |
| `backend/src/fleet_rlm/http/chat.py` | `_project_skills`, `_admit_root` selected validation, root admission |
| `backend/src/fleet_rlm/http/turn_context.py` | Project-scoped memory retrieval, Skill selection inputs, dispatch exclusion for project turns |
| `backend/src/fleet_rlm/http/turn.py` | `stage_and_route`, manifest preview, `project_inputs` commit |
| `backend/src/fleet_rlm/http/workspace.py` | `_install_project_skill`, project-scoped Skill listing, memory sharing guards |
| `backend/src/fleet_rlm/maintenance.py` | `cleanup_projects` operator flow |
| `frontend/src/pages/ProjectPage.tsx` | Project home: start-thread composer, Threads and Context tabs |
| `frontend/src/components/ProjectContext.tsx`, `ProjectContextLists.tsx`, `ProjectFileView.tsx` | Context navigation, folder and knowledge lists, file preview, versions, freshness actions |
| `frontend/src/components/ProjectDialogs.tsx`, `ProjectPolicyDialog.tsx`, `ProjectKnowledge.tsx`, `ProjectThreads.tsx`, `RemoveKnowledgeDialog.tsx` | Save dialog, policy editor, knowledge lists, grouped threads, removal confirmation |
| `frontend/src/hooks/use-projects.ts`, `use-project-knowledge.ts` | Project CRUD and revision reload, `saveToProject` replay, file pages, knowledge and search loading |
| `backend/tests/test_projects.py` | Publication isolation, races, expiry, cleanup, freshness, pinned tiles, policy gating, memory scope, Skill retention, large pages |
| `backend/tests/test_skill_workflow_fixtures.py` | Project pilot schedule, case fixtures, live-run verdict and telemetry checks |
| `frontend/src/pages/ProjectPage.test.tsx`, `frontend/e2e/project-workspace.spec.ts` | Thread grouping, policy editor, 412 race with draft preservation and download, reload |

## Entry points for modification

- **Change path rules or size limits:** edit `_path` and the `size > 256 * 1024**2` check in `backend/src/fleet_rlm/http/projects.py`, keep `_safe_component` in `backend/src/fleet_rlm/http/dependencies.py` in sync, and update the path tests in `backend/tests/test_projects.py`.
- **Change the publication protocol:** start in `Save`/`reserve`/`publish`/`abandon` in `backend/src/fleet_rlm/db/projects.py` and the status mapping in `save_file` in `backend/src/fleet_rlm/http/projects.py`; then update `saveToProject` and `SaveToProjectDialog` for new statuses.
- **Change policy fields or limits:** update `Policy._bounded` in `backend/src/fleet_rlm/db/projects.py`, the mirrored checks in `frontend/src/components/ProjectPolicyDialog.tsx`, and the column constraints in `backend/src/fleet_rlm/db/models.py` plus a new migration if the shape changes.
- **Add or modify RLM discovery tools:** edit `ProjectFiles` and its `tools()` list in `backend/src/fleet_rlm/http/turn_workspace.py`; remember the 20-item page size, 16-open and 256 MiB turn caps, cache invalidation rules, and activity evidence.
- **Change freshness semantics:** edit `_Verdicts` and `_ancestors` in `backend/src/fleet_rlm/db/projects.py`; the UI consumes the same four strings in `ProjectContextLists.tsx` and `ProjectFileView.tsx`.
- **Change cleanup behavior:** edit the claim/window/lease functions in `backend/src/fleet_rlm/db/projects.py` and `cleanup_projects` in `backend/src/fleet_rlm/maintenance.py`, then rerun `make check-backend`.
- **Change the project UI:** the route lives in `frontend/src/App.tsx`; sidebar rows in `frontend/src/components/SidebarProjects.tsx`; page composition in `frontend/src/pages/ProjectPage.tsx`. Follow the frontend design policy (local UI primitives and semantic tokens) and run `make check-frontend`; exercise flows with `pnpm e2e` against a live stack.
