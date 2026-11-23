# Memory

**Active contributors:** Zachary BENSALEM

Fleet stores durable facts or preferences separately from the conversation transcript. The `memories` table in `backend/src/fleet_rlm/db.py` holds the text, approval state, and optional Session ID. **Session Memory** is eligible only in its own Session and is deleted with it. **Global Memory** has no Session ID and is eligible across Sessions in the deployment.

## Recall during a Turn

Fleet searches the current prompt against an indexed English Postgres full-text vector. It ranks strict matches first, then fills remaining slots with relaxed matches that meet a minimum word-overlap rule. It supplies up to ten approved current-Session or Global matches to the RLM as fact text, separately from bounded conversation history. Pending candidates are excluded. Approval makes a fact eligible for retrieval; it does not guarantee a match or that the model will use the fact.

When `skill-creator` is active, Fleet instead passes up to ten recent approved memories from the current Session only, so reusable Skill instructions are not built from Global or pending records. See [Skills](systems--skills).

## After a successful Turn

1. After committing a completed Root Run, FastAPI schedules best-effort background consolidation. It considers up to three relevant existing records in the applicable scopes, including pending ones, using the task and answer as the search query. A failure here does not undo the completed Turn.
2. A standalone TypeSafe Jev `MemoryGate` decides whether the exchange is worth saving, whether to insert, update, or skip, and whether to use Session or Global scope. If it chooses to save, a separate sub-model prediction distills the fact or preference and may nominate an existing record to revise.
3. A candidate is automatically approved only when the gate's worth-saving probability is at least 0.90. Otherwise it enters pending review. Updates must refer to a supplied record in the same scope. A pending record can be refined in place, but an approved record can only be replaced by an automatically approved update; otherwise the candidate is inserted separately.

Gate calibration is optional and does not replace the distillation step. See [Optimization](systems--optimization).

## Review and manage

Open **Memories** (`/memories`) to filter by Session and by **Pending**, **Approved**, or **All statuses**. **All sessions and global** includes both scopes; picking a Session shows only its own rows. The page shows up to 100 recent matching records and provides manual refresh if background consolidation has not finished. Approve a candidate, revoke approval to remove it from recall, edit its text, or delete it. Editing alone leaves approval unchanged. Review controls do not move records between scopes.

| Source | Responsibility |
| --- | --- |
| `backend/src/fleet_rlm/db.py` | Storage, scoped full-text search, and update constraints |
| `backend/src/fleet_rlm/api.py` | Turn recall, background consolidation, and `GET`, `PATCH`, and `DELETE` memory routes |
| `backend/src/fleet_rlm/agent.py` | `MemoryGate`, `DistillMemory`, and approval/update rules |
| `frontend/src/pages/MemoriesPage.tsx` | Review filters and record actions |

Related: [Turns](features--turns) and [Persistence](systems--persistence).
