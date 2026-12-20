# Skill installation
Active contributors: Zachary Bensalem

## Purpose

A turn can create a `SKILL.md` artifact with the bundled `skill-creator` skill. The user installs that artifact into the shared skill registry from the file preview. Installed skills are stored once in Postgres (`installed_skills`) so every worker lists, previews and pins the same bytes. Project sessions can install into a project's own skill set instead. Installation is explicit and reviewed; the artifact must match the previewed SHA-256 and pass validation.

## Directory layout

- `backend/src/fleet_rlm/http/workspace.py` — `GET /api/skills`, `GET /api/skills/{name}`, `POST /api/sessions/{session_id}/skills` and project-skill storage.
- `backend/src/fleet_rlm/http/projects.py` — project skill listing/removal and policy references.
- `backend/src/fleet_rlm/skills.py` — registry, `validate_install`, `parse_installed_skill`, `with_installed`, `MAX_SKILL_BYTES`.
- `backend/src/fleet_rlm/db/skills.py` — `installed_skills` reads/inserts and conflict detection.
- `backend/src/fleet_rlm/maintenance.py` — `fleet-rlm import-installed-skills` legacy migration.
- `backend/skills/skill-creator/SKILL.md` — guidance for generating a candidate.
- `frontend/src/components/agent/FilePreview.tsx` — Install skill / Install in project button and digest.
- `frontend/src/pages/CapabilitiesPage.tsx`, `frontend/src/components/ProjectContext.tsx` — skill catalog and project skill UI.

## Key abstractions

| Concept | Where | Meaning |
| --- | --- | --- |
| `SkillDefinition` | `backend/src/fleet_rlm/skills.py` | Parsed `SKILL.md`: name, description, body, path, `allowed_tools`, `mcp_servers`, revision SHA-256. |
| `SkillRegistry` | `backend/src/fleet_rlm/skills.py` | Immutable list of skills; `with_installed` overlays installed documents without shadowing bundled names. |
| `InstalledSkill` / `installed_skills` | `backend/src/fleet_rlm/db/models.py` (migration `0015_installed_skills`) | `name` primary key, `markdown`, `sha256`, `created_at`; check constraints require 1–65,536 octets. |
| `ProjectSkill` | `backend/src/fleet_rlm/db/models.py` | `(project_id, name)` row with `markdown`, used for project-scoped installs. |
| `SkillInstall` | `backend/src/fleet_rlm/http/workspace.py` | Request body `{path, sha256}`; sha256 must be 64 lowercase hex characters. |
| `MAX_SKILL_BYTES` | `backend/src/fleet_rlm/skills.py` | 64 KiB install size cap. |
| `InstalledSkillConflictError` | `backend/src/fleet_rlm/db/models.py` | Raised when a name exists with different bytes. |

## How it works

```mermaid
sequenceDiagram
    participant U as User (FilePreview)
    participant S as GET files/workspace
    participant I as POST /api/sessions/{id}/skills
    participant DB as Postgres
    U->>S: read artifacts/<name>/SKILL.md prefix
    S-->>U: bytes; browser computes SHA-256 digest
    U->>I: {path, sha256}
    I->>I: require artifacts/.../SKILL.md and kind artifact
    I->>I: size <= 64 KiB, stored sha256 matches, read verified bytes
    I->>I: validate_install (strict frontmatter, bundled/alias collision)
    alt session has project_id
        I->>DB: insert ProjectSkill (on conflict do nothing, compare body)
    else no project
        I->>DB: insert InstalledSkill by name (on conflict do nothing, compare sha256)
    end
    I-->>U: SkillView {name, description}
```

### Candidate creation

The bundled `skill-creator` skill instructs the agent to write the candidate to `/workspace/artifacts/<name>/SKILL.md` (or an installable alternative under `/workspace/artifacts/` named `SKILL.md` whose parent directory equals the skill name) and to report what was checked. The candidate is a normal artifact published at turn end; it appears in the Artifacts tab.

### Validation rules

`parse_installed_skill` → `_parse_skill(..., strict=True)` enforces:

- No NUL bytes.
- At most 64 KiB.
- YAML frontmatter delimited by `---` lines, parsed as a mapping.
- `name` and `description` are non-empty strings.
- `name` matches `[a-z0-9]+(?:-[a-z0-9]+)*` and is at most 64 characters.
- `description` is at most 1,024 characters.
- Non-empty body after the frontmatter.
- `allowed-tools` (or `allowed_tools`) and `mcp_servers` are lists of non-empty names; a string splits on whitespace.

Installed skills are data only: their path is set to `installed/<name>/SKILL.md` so no installed file can point at a shipped skill directory or load host code. `validate_install` rejects names in `pin_names()`, which includes every bundled name plus the `spreadsheet-audit` alias of bundled `xlsx`, raising `FileExistsError` (mapped to 409).

### Install route and response codes

`POST /api/sessions/{session_id}/skills`:

- Path must start with `artifacts/` and end with `/SKILL.md`; otherwise 400.
- The referenced record must be a committed `artifact`; otherwise 400.
- File size over `MAX_SKILL_BYTES` returns 413.
- If the committed `sha256` differs from the request's `sha256`, or storage integrity fails, 409 "The artifact changed. Reopen its preview and try again."
- Validation failure returns 422; bundled or alias name collision returns 409.
- Storing into `installed_skills`: a new row returns 201; an existing row with identical SHA-256 succeeds and returns 201; a row with different bytes returns 409 and leaves the stored row unchanged.
- Project sessions lock the session member row, insert `ProjectSkill` with `ON CONFLICT DO NOTHING`, then compare the stored markdown: identical bytes succeed, different bytes or a bundled name return 409.
- Success returns `SkillView` (`name`, `description`).

Project skill management:

- `GET /api/projects/{project_id}/skills` lists project skill names.
- `DELETE /api/projects/{project_id}/skills/{name}` returns 409 if the name is a project default pin or in `skill_allowlist`, 404 if missing, otherwise deletes the row.

### Registry overlay and listing

`_skill_registry(runtime, project_id)` collects installed rows from Postgres (and optionally `ProjectSkill` markdown for a project) and calls `runtime.skills.with_installed(documents)`. `with_installed` parses each document, skips invalid records and names already reserved or present (warning logged), and returns a sorted registry. Because the registry is built per request, a new install is visible to the next turn without restart.

`GET /api/skills` (optional `project_id`) lists `available_skills`, which excludes skills with an unavailable reason such as `web-research` without `TAVILY_API_KEY`. `GET /api/skills/{name}` returns the skill body.

The browser preview in `frontend/src/components/agent/FilePreview.tsx` treats a file as an installable skill artifact only for a session-owned path `artifacts/.../SKILL.md`. It computes the SHA-256 of untruncated bytes up to 64 KiB with `crypto.subtle` and shows "Install skill" (or "Install in project" for project threads). After install it reports "Installed @<name>" and calls `onSkillInstalled` so the app's skill list refreshes. Files loaded from another owner (for example a saved project version) do not show install.

### Legacy files and migration

Releases before migration `0015_installed_skills` stored installs as `FLEET_SKILLS_DIR/.installed/*.md`. Workers no longer read that directory. From `backend/` on the host holding those files, run:

```sh
uv run fleet-rlm import-installed-skills
```

`import_installed_skills` visits files in name order, validates each with the bundled registry's `validate_install`, inserts with `store.install_skill`, and never changes the files. The first valid file for a name wins; a later file with different bytes is a conflict. The JSON report lists `imported`, `unchanged`, `conflicts`, and `invalid`, and the command exits nonzero when conflicts or invalid files remain. Rerunning is safe.

## Integration points

- Skill loading, selection and pinning: `systems/skills.md`.
- Artifact creation and preview: `features/workspace-files.md`.
- Project policy and allowlists: `features/project-workspaces.md`.
- Endpoint reference and permissions: `api/endpoints.md` and `security.md`.

## Key source files

| Path | Role |
| --- | --- |
| `backend/src/fleet_rlm/http/workspace.py` | Skill listing, install route, project install transaction. |
| `backend/src/fleet_rlm/skills.py` | Parsing, validation, registry overlay, reserved names. |
| `backend/src/fleet_rlm/db/skills.py` | Installed skill persistence and conflict rules. |
| `backend/src/fleet_rlm/http/projects.py` | Project skill routes and policy guards. |
| `backend/src/fleet_rlm/maintenance.py` | Legacy import command. |
| `backend/alembic/versions/0015_installed_skills.py` | `installed_skills` table. |
| `backend/skills/skill-creator/SKILL.md` | Candidate authoring guidance. |
| `frontend/src/components/agent/FilePreview.tsx` | Install action and digest check. |

## Entry points for modification

- Change validation rules: `_parse_skill` and `MAX_SKILL_BYTES` in `backend/src/fleet_rlm/skills.py`; also update `installed_skills` check constraints if size changes.
- Change conflict or retry semantics: `install_skill` in `backend/src/fleet_rlm/db/skills.py` and `_install_project_skill` in `backend/src/fleet_rlm/http/workspace.py`.
- Change reserved names or aliases: `pin_names` in `backend/src/fleet_rlm/skills.py`.
- Change the browser flow: the `isSkillArtifact`, `skillLimit`, `install` and button block in `frontend/src/components/agent/FilePreview.tsx`.
- Change legacy import: `import_installed_skills` in `backend/src/fleet_rlm/maintenance.py`.
