# Bundled and user skills

Active contributors: Zachary Bensalem

Fleet reads Skills from two locations and merges them per Turn: the three Skills shipped inside the
installed package, and user Skills under `.fleet/skills/` in the working directory. The merge is
deliberately narrow. A user Skill replaces a bundled Skill of the same name. A changed bundled file
replaces the session copy. A changed user file that conflicts with something already in the session
workspace fails synchronization instead of overwriting it.

## Purpose

The two-tier layout separates what Fleet maintains from what an operator maintains:

- **Bundled Skills** describe procedures Fleet expects to be available everywhere: tabular analysis,
  long-context search, and delegation. They are upgraded with the package.
- **User Skills** describe local procedures. They are versioned by the operator, may override a
  bundled Skill by name, and are the destination of `pull`.

`.agents/skills/` is reserved for developer-facing agent guidance and is never read as user Skill
content. It is excluded by construction: `SkillManager._skill_dirs` only consults the bundled
directory and `local_skills_dir`, which defaults to `.fleet/skills`.

## Directory layout

```text
<repo>/
├── .fleet/skills/               user Skills, default local_skills_dir
│   └── <skill-name>/
│       ├── SKILL.md
│       └── scripts/ references/ assets/
├── .agents/skills/              developer guidance only; never synchronized as user content
└── (installed package)
    └── bundled_skills/
        ├── tabular-analysis/SKILL.md
        ├── long-context-search/SKILL.md
        └── delegation/SKILL.md
```

On the Session Volume the merged set appears under `/workspace/skills/<skill-name>/`. The virtual
workspace path used in receipts and manifests is `skills/<skill-name>/...`.

## Validation rules

`parse_and_validate_skill_md` is applied to every selected Skill before anything is uploaded, and
again on export. It enforces:

| Rule | Detail |
| --- | --- |
| Folder name | Lowercase alphanumeric words separated by single hyphens, at most 64 characters |
| Frontmatter position | Must start at byte 0, delimited by `---` lines |
| Frontmatter shape | A YAML mapping whose keys and values are all strings |
| Name match | `name` must equal the folder name |
| Description | Nonempty after stripping, at most 1024 characters |
| Body | Nonempty Markdown instructions |

Synchronization adds structural rules on top: no symlinked Skill directory, no symlinked
`SKILL.md`, no symlinked resource file, no resource over 1,000,000 bytes, no more than 200 files, and
no more than 5,000,000 total bytes across the merged set. A failure raises before any upload, so a
Turn does not run with a partially synchronized Skill set.

The sandbox re-validates on use. `use_skill`, `read_skill_reference`, and `run_skill_script` in
`src/fleet_rlm/skills.py` repeat the name, size, and symlink checks so a file written directly into
the Volume by generated code cannot escape its Skill directory.

## How it works

```mermaid
sequenceDiagram
    participant T as Turn prepare
    participant SM as SkillManager
    participant SB as Daytona sandbox
    participant V as /workspace/skills

    T->>SM: sync_local_skills_to_volume()
    SM->>SM: _skill_dirs() merges bundled, then local
    SM->>SM: validate each SKILL.md, enumerate files, enforce bounds
    SM->>SB: exec_remote_python(inspection_code)
    SB->>V: hash existing regular files
    SB-->>SM: {relative_path: sha256}
    SM->>SM: changed = differing hashes
    SM->>SM: conflicts = changed minus bundled paths
    alt conflict exists
        SM-->>T: raise ValueError, list conflicting paths
    else no conflict
        SM->>SB: write_workspace_files(missing plus changed)
        SM-->>T: count of synchronized Skills
    end
    T->>SM: build_catalog_xml()
    SM->>SB: list_skills()
    SB-->>SM: name and description pairs
    SM-->>T: <available_skills> XML
```

The inspection executes in one remote call and returns the SHA-256 of every staged path that already
exists as a regular file. It raises if an existing path is a symlink or a non-regular file, so the
merge never writes through a link.

`_skill_dirs` builds a `dict[str, Path]` keyed by Skill name. It iterates bundled first, then local,
and assigns unconditionally, so a local Skill with the same name wins. It logs the replacement and
does not treat it as a conflict. It also rejects a symlinked Skills root.

The conflict rule follows from what Fleet can safely own. Every staged path records whether it came
from the bundled directory. A changed path that is not bundled raises
`Skill sync conflicts with existing session files: <paths>`. In other words, Fleet may refresh its own
files inside a live session, but it will not overwrite a file that a previous user Skill sync or a
runtime `save_skill` call put there. The operator resolves it by pulling, merging locally, and
pushing again.

Removal is not propagated. Synchronization writes missing and changed files; it never deletes a
session file whose local counterpart disappeared.

## Push, pull, and the catalog

Three HTTP endpoints on the Session router expose the same code:

| Endpoint | Function | Effect |
| --- | --- | --- |
| `GET /skills` | `get_skills_catalog` | Synchronizes, then returns the Stage-1 catalog XML |
| `POST /skills/push` | `push_skills` | Synchronizes local and bundled Skills, returns the count |
| `POST /skills/pull` | `pull_skills_to_local` | Exports runtime-authored Skills to `.fleet/skills/`, returns names |

All three return 409 while another worker holds the Session lock. In the terminal client they are
`/skills`, `/skills push`, and `/skills pull`.

Pull is conservative. It walks `/workspace/skills` without following symlinks, rejects files over
1,000,000 bytes, rejects a total over 5,000,000 bytes or more than 200 files, and base64-encodes each
file. Locally it re-validates every path and requires each exported directory to contain a valid
`SKILL.md`. It refuses to write through a symlink or outside `.fleet/skills/`. If a destination file
already exists with different bytes, the whole export fails with
`Skill export conflicts with existing local file`. Existing identical files are skipped. Pull adds
new content; it is not a mirror and does not delete local Skills.

Catalog limits are enforced by the engine, not by the catalog renderer:

| Limit | Value | Where |
| --- | --- | --- |
| Skills considered for optional selection | 20 | `_MAX_SELECTABLE_SKILLS` in `src/fleet_rlm/engine/programs.py` |
| Skills preloaded into the prompt | 3 | `_MAX_PRELOADED_SKILLS` in `src/fleet_rlm/engine/programs.py` |
| Characters per preloaded `SKILL.md` | 20,000 | `_MAX_PRELOADED_SKILL_CHARS` in `src/fleet_rlm/engine/programs.py` |

All Skills remain visible in the catalog even when only the first 20 are candidates for preloading.

## Integration points

- Turn preparation calls sync and catalog generation; see [Turn pipeline](systems--engine--turn-pipeline).
- The catalog is an input to routing and to the Skill selector; see
  [Routing and programs](systems--engine--routing-and-programs).
- The Skills revision hash is captured in replay snapshots, so a GEPA rollout restores the same
  catalog the reviewed Turn saw. See [Replay](systems--session-and-workspace).
- `.fleet/skills` is configurable through `local_skills_dir` / `FLEET_LOCAL_SKILLS_DIR`; see
  [Configuration](reference--configuration).

## Entry points for modification

- Add or rename a bundled Skill under `src/fleet_rlm/bundled_skills/`. The folder name and the
  frontmatter `name` must match.
- Change the default user Skill directory through configuration rather than hardcoding a path. The
  dataclass field is `local_skills_dir` on `SkillManager`.
- Change conflict semantics only in `sync_local_skills_to_volume`. The `bundled_paths` set is the
  entire allow-list for replacing an existing session file.
- Change export behavior in `export_volume_skills_to_local`. Preserve the rule that a differing
  local file is an error, not an overwrite.
- Keep the inspection and catalog code strings in sync with the module constants. They are executed
  inside the sandbox and cannot import Fleet.

## Key source files

| File | Contents |
| --- | --- |
| `src/fleet_rlm/skills.py` | `_skill_dirs`, `sync_local_skills_to_volume`, `export_volume_skills_to_local`, `build_catalog_xml`, `catalog_xml` |
| `src/fleet_rlm/bundled_skills/tabular-analysis/SKILL.md` | Bundled tabular Skill |
| `src/fleet_rlm/bundled_skills/long-context-search/SKILL.md` | Bundled long-context Skill |
| `src/fleet_rlm/bundled_skills/delegation/SKILL.md` | Bundled delegation Skill |
| `src/fleet_rlm/api/routes/sessions.py` | Skill catalog, push, and pull endpoints |
| `src/fleet_rlm/tui/commands.py` | `/skills`, `/skills push`, `/skills pull` |
| `src/fleet_rlm/engine/turn.py` | Calls synchronization and catalog generation during preparation |

## Related

- [Skills](systems--skills)
- [TypeSafe skill selection](systems--skills--typesafe-selection)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Routing and programs](systems--engine--routing-and-programs)
- [Configuration](reference--configuration)
