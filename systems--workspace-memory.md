# Workspace memory
Active contributors: Zachary BENSALEM

Workspace Memory is a small, human-browsable, workspace-wide learning log.
It is not Session History, not a Run transcript, and not an automatically
learned unrestricted profile. The canonical file is
`memory/MEMORIES.md`; a first-open migration moves the legacy root
`MEMORIES.md` when no canonical store already exists.

## Record format

The file may begin with the exempt header:

```text
# Fleet Memory v2
```

Historical v1 and v2 rows remain readable:

```text
- [2026-07-27T11:14:05Z] **General**: keep release notes short
- [2026-07-27T11:14:05Z] **General** <!-- id:d2c1b7a1 -->: keep release notes short
```

New explicit writes are provenance-aware v3 rows:

```text
- [2026-07-27T11:14:05Z] **Preference** <!-- id:6bef3b36 source:user_explicit updated:2026-07-27T11:14:05Z -->: Prefers polars for dataframes.
```

The format is one complete newline-terminated record per line. Category labels
are bounded plain labels; learnings are normalized to one line; each record is
at most 4 KiB. IDs are eight lowercase hexadecimal characters. A new ID is
the first eight characters of SHA-256 over the id-less v1 record text at
creation. Edits preserve both the ID and creation timestamp, so the ID is an
address, not a recomputed content hash.

V3 adds `source`, `updated`, and optional `supersedes` metadata. Sources are
`user_explicit`, `agent_candidate`, `operator_import`, and `legacy_unknown`.
Legacy rows project as `legacy_unknown` and use creation time as their update
time; editing upgrades them to v3 without changing identity.

## Tolerant reads, strict writes

Humans can edit the file. Reads preserve physical lines but skip malformed,
blank, or torn records and expose a bounded warning count (maximum 64). The
strict write boundary rejects malformed content, misplaced headers, blank
lines, invalid IDs, invalid timestamps, overlong learning text, duplicate
IDs, and invalid supersession geometry. A malformed existing line is therefore
visible as a warning but does not poison reading; a write never silently
repairs it.

The store has a configured total byte cap and a 256 KiB read budget. Tail
reads keep whole records, do not split UTF-8, omit an unterminated final line,
and report `truncated`, `bytes_returned`, `byte_budget`, and `total_bytes`.
Every Turn receives a separate maximum 4 KiB digest in `session_context`: the
digest includes up to four query-relevant active records, then up to four
newest active records, deduplicated on ID and bounded on whole-record
boundaries. Search failure or no match degrades to the recency-only fallback.

## Identity, active state, and supersession

The physical log is chronological history; `list_memories` returns both active
and superseded entries with `active` and `superseded_by_id` metadata. Search
and Turn injection use only active entries. A v3 row may supersede one active
target, and the target must already exist and be active. The parser builds the
graph in file order:

```mermaid
flowchart LR
    A["old id: aaaa0001"] -->|supersedes| B["new id: bbbb0002"]
    A -->|active=false| H["history remains listable"]
    B -->|active=true| Q["search and digest"]
```

Duplicate IDs, a dangling target, a cycle, or a second branch targeting an
already superseded row fail closed at the strict boundary. Forgetting the
active superseder removes that row and reactivates its target in the projected
view. Forgetting a superseded row removes only that row.

## Tools and atomic mutation

The authorized Workspace Memory Tool set is:

| Tool | Semantics |
| --- | --- |
| `read_workspace_memory` | Bounded latest content and warning metadata |
| `remember` | Explicit-user append; returns the stable memory ID |
| `update_workspace_memory` | Backward-compatible alias of `remember` |
| `list_memories` | Chronological pages, category filter, status/provenance fields |
| `search_memories` | Deterministic lexical ranking, optional category filter, max 32 results |
| `edit_memory` | One ID-targeted read-modify-publish, preserves identity/timestamp |
| `forget` | One ID-targeted deletion |

`remember`, edit, and forget are immediate durable operations independent of
Turn Commit. The model is instructed to call `remember` only when the user
explicitly asks to remember a preference or learning. Tool event views expose
sizes, categories, IDs, scores, and counts, never learning text or raw paths.

Each mounted mutation runs as one Workspace agent operation. A stable
`MEMORIES.md.lock` sidecar is opened with an exclusive POSIX lock, then the
agent reads, validates, composes, and publishes while holding that lock. Target
file identity is revalidated over opened descriptors. The process-local lock
cache bounds lock objects, and the mounted lock coordinates independent
Sandbox operations that honor POSIX locks. WORM-like Volumes use the same
fallback ladder as Workspace files and restore old bytes if recreation fails.

## Source map

| Responsibility | Source |
| --- | --- |
| Record grammar, IDs, provenance, graph, digest limits | `src/fleet_rlm/files/memory_models.py` |
| Memory Tools and lexical search | `src/fleet_rlm/files/memory_tools.py` |
| Mounted store, migration, locking, and digest composition | `src/fleet_rlm/daytona/workspace_memory.py` |
| Mounted agent operations | `src/fleet_rlm/daytona/workspace_agent.py` |
| Volume paths | `src/fleet_rlm/files/volume_paths.py` |
| Format and lifecycle tests | `tests/unit/backend/files/test_memory_models.py` and `tests/unit/backend/daytona/test_workspace_memory.py` |

See [Workspace Memory workflows](features--workspace-memory) and [Memory
Candidates](features--memory-candidates).
