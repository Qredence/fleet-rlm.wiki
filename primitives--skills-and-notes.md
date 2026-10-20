# Skills and notes

Active contributors: Zachary Bensalem

## Purpose

Three kinds of text reach the model as guidance, and they are easy to confuse.
A Skill is a reviewed instruction bundle that ships with Fleet or lives in the
user's `.fleet/skills` directory. A learned note is an observation a Turn wrote
about its own work, stored unreviewed on a shared mount. A memory record is a row
in PostgreSQL with a review flag and declared sources. This page describes each
one's identity, its validation, and how it reaches a prompt.

Skill synchronization and the sandbox helper API are covered in
[skills](systems--skills); scoring consequences are in
[artifacts and evidence](primitives--artifacts-and-evidence).

## Skills

### Identity

A Skill is a directory whose name matches `^[a-z0-9]+(?:-[a-z0-9]+)*$` and which
contains a `SKILL.md`. The frontmatter `name` must equal the directory name. This
is checked by `parse_and_validate_skill_md` in `src/fleet_rlm/skills.py`, which
also requires:

- `SKILL.md` starts at byte 0 with `---`-delimited YAML.
- The frontmatter parses to a mapping of string keys to string values.
- `description` is non-empty and at most 1,024 characters.
- The instruction body is non-empty.

An optional `scripts/`, `references/`, and `assets/` layout is supported. Each
skill directory is limited to 1 MB per file, 200 files, and 5 MB total. Symlinked
skill directories, `SKILL.md` files, and resources are rejected, and a resource
path must stay inside one of the allowed folders.

### Catalog shape

Stage 1 is progressive disclosure: the model sees only names and descriptions.
`catalog_xml` renders a stable, XML-escaped document:

```xml
<available_skills>
  <skill name="tabular-analysis">Analyze tabular files with bounded Python.</skill>
</available_skills>
```

With no Skills it emits `<available_skills>No Skills installed.</available_skills>`.
The catalog is built by executing `list_skills()` in the sandbox, which reads each
`SKILL.md` frontmatter and skips malformed entries rather than failing.

Stage 2 is activation. The TypeSafe Jev `SkillRelevance` predictor scores up to
three catalog entries after routing, and the relevant `SKILL.md` bodies are
preloaded into the prompt. In the sandbox, `use_skill(name)` returns instructions
and resource names; `read_skill_reference` and `run_skill_script` reach specific
resources with the same path checks.

### Sources and precedence

`SkillManager._skill_dirs` reads bundled Skills from
`src/fleet_rlm/bundled_skills/`, then local Skills from `.fleet/skills/`. A local
Skill with a bundled Skill's name replaces it, and the replacement is logged.
`.agents/skills/` is developer guidance and is never read or synchronized. Synced
content lands under `/workspace/skills`, which is part of every sandbox rather than
a task input, so it is copied to children but not receipted as a child input.

## Learned notes

### Producer

`FleetTask` has an optional `learned_skill_note` output. The Turn runner truncates
it to 10,000 characters, stores it in the Turn record, appends it to the Session's
memory summary, and writes it to the shared mount.

`write_learned_note` in `src/fleet_rlm/sandbox/manager.py` skips empty notes, skips
Sessions without a `shared_notes_subpath`, and skips sandboxes where `/learned` is
not a mount. Otherwise it writes `/learned/<session>-<turn8>.md` with frontmatter:

```text
---
session: <session id>
turn: <first 8 alphanumeric characters of the turn id>
trace_id: <trace or empty>
status: unreviewed
summary: <first non-empty line, 120 chars>
---
```

The body passes through `activity_text`, which redacts labelled credentials, drops
non-printable characters, and truncates. Redaction is best effort, not a data-loss
prevention boundary.

### Consumer

`turn_inputs(notes_limit=20)` lists `*.md` files on `/learned` sorted by mtime
descending, reads the first eight lines of each, and extracts `summary:`. Notes are
optional: an unreadable mount yields an empty list instead of failing the Turn.

`_distinct_notes` in `src/fleet_rlm/engine/turn.py` then:

- keeps newest-first order,
- drops a note whose word-set Jaccard similarity to an already kept note reaches
  0.5, so one recipe saved by many Turns does not crowd the prompt,
- stops at 8 notes (`_MAX_SHARED_NOTES`).

The kept notes are appended to `memory_summary` under a header that states they are
unreviewed hints and never a verification reference. `STOPPING_RULES` repeats that
rule, and the metric's feedback treats a value that only matches a note as
unverified.

A learned note is not a Skill. It is never synchronized into `.fleet/skills`, and
it carries no executable instructions.

## Memory records

A memory is a row in `fleet_lite_memories` keyed by `(session_id, memory_id)`:

| Column | Meaning |
| --- | --- |
| `memory_id` | Validated with `validate_session_id` |
| `content` | Non-empty, at most 10,000 characters |
| `kind` | `observation`, `preference`, `hypothesis`, or `procedure` |
| `sources` | Up to 100 workspace path to digest entries, each validated |
| `reviewed` | Boolean; defaults to false |

Writes go through `VolumePostgresHarness.save_memory`, which validates content,
kind, and every source path before calling the Store. Reads use
`Store.memories`, a PostgreSQL full-text search:

- The query becomes `OR`-joined words, at most 32 words and 2,000 characters.
- `websearch_to_tsquery('english', ...)` matches against `to_tsvector` of content.
- Results are ranked by `ts_rank_cd`, then by update time, and capped at 20.
- `reviewed_only=True` adds `reviewed = TRUE`.

Turn preparation calls `memories(task, reviewed_only=True)` and appends the first
12,000 characters of the rendered result to `memory_summary`. Unreviewed memories
are therefore visible through the API and the TUI but do not enter prompts.

The API accepts `reviewed` on `MemoryRequest`, so a reviewer can promote a record
by re-saving it with the flag set. There is no separate approval workflow; the
flag is the workflow.

## How the three differ

| Aspect | Skill | Learned note | Memory record |
| --- | --- | --- | --- |
| Author | Human, reviewed | A Turn, automatically | A caller or reviewer |
| Storage | `SKILL.md` on the Volume under `skills/` | Markdown file on the shared `/learned` mount | `fleet_lite_memories` row |
| Reviewed | Yes, validated on sync | No, frontmatter says `status: unreviewed` | Optional flag; only reviewed enter prompts |
| Scope | All Sessions with the Skill synced | Shared mount, filtered by Session prefix | One Session |
| Shape | Frontmatter plus instructions and optional resources | Frontmatter plus free text | Content, kind, sources, review flag |
| Enters prompt | Catalog always, body after Jev selection | Top 8 distinct notes in the memory summary | Reviewed matches, up to 12,000 characters |
| Executable | May include scripts and references | No | No |
| Lifecycle | Replaced by sync, exported on request | Never edited; newest wins on read | Insert or replace by ID; deletable |

## Boundaries worth keeping

- A note or memory is never a known reference value for a supporting check. The
  instructions say so, the header says so, and scoring feedback says so.
- Reviewing a memory is the only way model-produced text becomes prompt guidance
  with a source trail. A learned note never gains that status automatically.
- Skill content is trusted because it was validated and synced from a directory
  the operator controls. A Turn cannot create a Skill during execution; `save_skill`
  is an explicit helper call whose effects stay in the sandbox workspace.

## Key source files

| Path | Role |
| --- | --- |
| `src/fleet_rlm/skills.py` | Frontmatter validation, `SkillManager`, sandbox helpers, catalog rendering |
| `src/fleet_rlm/bundled_skills/` | Three shipped Skills |
| `src/fleet_rlm/sandbox/manager.py` | Learned-note write, note listing, shared mount |
| `src/fleet_rlm/engine/turn.py` | Note filtering, memory summary assembly |
| `src/fleet_rlm/engine/programs.py` | `SkillRelevance` selection and preload |
| `src/fleet_rlm/store/db.py` | `fleet_lite_memories` schema, save, search, delete |
| `src/fleet_rlm/observability.py` | `activity_text` redaction |
| `src/fleet_rlm/api/routes/sessions.py` | Memory and Skill catalog routes |

## Related

- [Skills](systems--skills)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Routes and signatures](primitives--routes-and-signatures)
- [Artifacts and evidence](primitives--artifacts-and-evidence)
- [Store schema and migrations](systems--store--schema-and-migrations)
