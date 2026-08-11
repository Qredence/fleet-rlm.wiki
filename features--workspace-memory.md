# Workspace memory workflows
Active contributors: Zachary BENSALEM

Workspace Memory stores explicit, reusable workspace learnings in
`memory/MEMORIES.md`. It is shared across Sessions in the same Workspace, but
it is separate from ordered Session History and from a Turn's commit-gated
assistant result.

## Remember something explicitly

Ask the model to remember a stable preference, workflow, or project fact. The
model should call:

```text
remember(
  key_learning="Prefers polars for dataframe joins.",
  category="Preference"
)
```

The operation normalizes whitespace, validates the category and record size,
appends a v3 provenance-aware row, and returns an eight-hex `memory_id`. The
write is immediate even if the enclosing Turn later fails. The legacy
`update_workspace_memory` name has the same behavior.

Do not use explicit memory for credentials, raw documents, temporary task
state, or ordinary conversational facts. If the user did not ask to remember
something, do not call the mutation Tool.

## Recall and manage

`read_workspace_memory` returns a bounded latest projection. For targeted
recall use `search_memories(query, category, limit)`; search normalizes Unicode
and whitespace, ranks lexical matches deterministically, and returns only
active rows. Use `list_memories(after, limit, category)` when chronological
history, provenance, inactive superseded rows, or pagination is needed.

To change one row, call `edit_memory(memory_id, key_learning, category)`.
The ID and creation timestamp remain stable, legacy rows upgrade to v3, and
the update timestamp advances. To remove one row, call `forget(memory_id)`.
Forgetting an active superseder can reactivate its prior target in the active
view.

Tool results include IDs, categories, timestamps, source, version, status,
scores, counts, cursors, and warning counts. Event projections intentionally
exclude learning text, query text, raw paths, and storage details.

## What enters the next Turn

Turn preparation composes a maximum 4 KiB `workspace_memory` digest. It first
uses the request as a bounded lexical query to select up to four relevant
active records, then appends up to four newest active records not already
selected. It emits whole canonical rows only. A search/storage failure or no
match falls back to the newest active tail; malformed rows are omitted and
warning counts are bounded.

The digest is context, not authority: the full Tool set remains available when
the request requires exact history or edits. A self-contained request should
not read or search Workspace Memory speculatively.

## Example workflow

1. User says, “Remember that release notes should be concise.”
2. The model calls `remember` with category `Preference`.
3. The next relevant Turn receives the bounded digest containing that active
   record.
4. A later user correction calls `edit_memory` using the returned ID.
5. If the preference is obsolete, `forget` removes it; any superseded target
   becomes active again if applicable.

## Source map

| Responsibility | Source |
| --- | --- |
| Memory Tools | `src/fleet_rlm/files/memory_tools.py` |
| Record and digest contract | `src/fleet_rlm/files/memory_models.py` |
| Daytona digest composition and store | `src/fleet_rlm/daytona/workspace_memory.py` |
| Turn preparation integration | `src/fleet_rlm/daytona/run_environment.py` |
| Memory Tool tests | `tests/unit/backend/files/test_memory_tools.py` |
| Mounted lifecycle and digest tests | `tests/unit/backend/daytona/test_workspace_memory.py` |

See [Workspace Memory system](systems--workspace-memory) and [Memory
Candidates](features--memory-candidates).
