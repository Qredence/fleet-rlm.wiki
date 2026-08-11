# Data models and durable payloads

Active contributors: Zachary BENSALEM

Fleet separates domain values, SQL rows, Volume bytes, and public transport
chunks. `CommittedTurn` is the replay source; an SSE frame is never the
storage schema.

## SQL row inventory

| Row | Main fields | Relationships and constraints |
| --- | --- | --- |
| `UserRow` | UUID, optional `external_subject`, `created_at` | Unique external subject |
| `WorkspaceRow` | UUID, name, `created_at` | Parent scope |
| `SessionRow` | UUID, user/workspace IDs, status, title, checkpoint, timestamps | Cascades from User/Workspace; status is active/archived in domain |
| `TurnRow` | UUID, Session/Run IDs, sequence, role, user JSON or committed JSON | Exactly one JSON body by role; unique sequence and Run role |
| `RunRow` | UUID, status, idempotency key, input fingerprint, checkpoints, claim/liveness, failure, recovery | Conditional unique indexes enforce one live idempotency key and one active Run |
| `SandboxBindingRow` | Session, Sandbox, Workspace, Volume, subpath, mount, provider state | One binding per Session |
| `AttachmentRow` | Scope IDs, filename/type, size, SHA-256, private storage ref | Metadata authorization is SQL; bytes are outside SQL |
| `ArtifactRow` | User/Workspace/Session/Run IDs, kind/title/type, size, SHA-256, private storage ref | Inserted only in successful Turn commit |
| `SkillRow` | Optional Workspace, name/version/trust/visibility, metadata JSON | Retained metadata; active bundled catalog is process memory |

## Domain values

| Value | Meaning |
| --- | --- |
| `SessionRecord` | Owned Session catalog projection |
| `TurnInput` | Request text and bounded input metadata, encoded into `user_input_json` |
| `CommittedTurn` | Durable assistant text, typed assistant parts, usage and result projection |
| `HistoryMessage` / `SessionHistory` | Ordered read projection used as bounded RLM context |
| `RunClaim` / `ClaimedRun` | Input fingerprint, access scope, proposed Run ID, claim token, history, cancellation probe |
| `CommittedTurnReceipt` | Run ID, checkpoint version, committed Turn, promoted Artifact refs |
| `ArtifactRef` | Public-safe Artifact identity, media type, size, checksum, and owning Session/Run |
| `RunFailure` | Terminal status, closed failure code, public message, bounded usage |
| `ReconciliationSummary` | Candidate, recovered, fence-failure, skipped, and budget-exhausted counts |

`TurnInputCodec` and `CommittedTurnCodec` validate JSON at the repository
boundary. Stored role shape is checked both by SQL constraints and by the
repository decoder. Invalid persisted shape fails closed instead of being
silently repaired.

## Run state model

```text
running --begin settlement--> settling --complete--> completed
   |                              |                  |
   |                              +----------------> failed/cancelled/timeout
   +------------------------------------------------> failed/cancelled/timeout
```

`running` owns a claim and heartbeat. `settling` retains a terminal intent and
recovery metadata while cleanup/commit settlement finishes. `completed` has a
checkpoint and durable Turns. Terminal failure releases the claim and retains a
bounded failure code. Cancellation may write a user row plus assistant
tombstone so Session history remains truthful.

## Storage references

Attachment and Artifact `storage_ref` values point to private Workspace
Volume or local storage locations. They are not returned as general filesystem
paths. Artifact metadata becomes visible only after `RunLifecycle.finish()`
promotes the candidate and commits the SQL rows. Session Workspace and
Workspace Memory are immediate Volume state and intentionally do not require a
successful Turn Commit.

The private successful-run `result.json` snapshot is a derivative for recovery
or debugging. It is commit-gated, is not an Artifact row, and is not a public
API resource.

## Public versus durable contracts

`src/fleet_rlm/rlm/events.py` defines transport-neutral Runtime Events.
`src/fleet_rlm/api/ui_stream.py` defines AI SDK UI v1 chunks. The SSE projector
serializes those chunks for the client, while
`src/fleet_rlm/sessions/assistant_parts.py` defines the separate durable
assistant-part union. The pi-tui reload path hydrates from committed Turns, not
from captured SSE frames.

## Source map

| Concern | Full path |
| --- | --- |
| SQL ORM rows | `src/fleet_rlm/persistence/models.py` |
| Session/Turn domain records | `src/fleet_rlm/sessions/models.py` |
| Durable Turn codec | `src/fleet_rlm/sessions/committed_turn.py` |
| Durable assistant parts | `src/fleet_rlm/sessions/assistant_parts.py` |
| Run lifecycle values | `src/fleet_rlm/chat/run_lifecycle.py` |
| SQL codecs/mappers | `src/fleet_rlm/persistence/repositories/run_codec.py` |
| Artifact domain values | `src/fleet_rlm/artifacts/models.py` |

See [Persistence](systems--persistence), [Sessions and history](systems--sessions-history),
and [Artifacts](systems--artifacts).
