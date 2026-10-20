# Lifecycle and leases

Active contributors: Zachary Bensalem

`DaytonaSandboxManager` in `src/fleet_rlm/sandbox/manager.py` is the single owner of a sandbox's
identity and limits. It is a slotted dataclass created per agent: one root manager for the Session,
and one manager for each delegated child. The manager's job is to keep exactly one warm Daytona
sandbox per agent while never duplicating a create, never letting a child outlive its Turn, and never
reporting a file or a budget number that the host did not observe.

Leases in this page mean two related things: the Session-level advisory lease in PostgreSQL that
decides which worker owns a runtime, and the per-agent sandbox allocations the manager journals so
expired resources can be found later. The advisory lease itself lives in `src/fleet_rlm/session.py`
and is described in [Session lifecycle](systems--session-and-workspace--session-lifecycle). This page
covers the sandbox side.

## Configuration surface

The dataclass fields are the supported knobs. Values come from `FleetSettings` when the Session
runtime constructs the root manager.

| Field | Default | Effect |
| --- | --- | --- |
| `api_key`, `org_id`, `volume_id` | required | Daytona credentials and the Volume that holds all workspaces |
| `session_id` | required | Validated by `validate_session_id`; the Volume subpath and resource labels derive from it |
| `snapshot` | `fleet-rlm-base` | Image used for the sandbox and its children |
| `auto_stop_minutes` | 30 | Provider idle auto-stop interval |
| `sub_lm`, `jev_lm` | `None` | Models used by bridged `llm_query` and `jev_decide_batched` |
| `max_llm_calls` | 150 | Shared Turn budget units for the whole agent tree |
| `max_depth` | 3 | Maximum child depth below the root |
| `max_children` | 8 | Total child allocations per Turn |
| `max_active_children` | 4 | Simultaneously live children |
| `turn_timeout_seconds` | 900 | Turn deadline and watchdog interval |
| `linked_children` | `True` | Whether children are linked to the root sandbox |
| `disposable` | `False` | Delete instead of stop the root on shutdown |
| `shared_notes_subpath` | `""` | Volume subpath mounted at `/learned`; empty disables learned notes |

`__post_init__` validates the session id, refuses missing credentials, rejects a non-positive
`max_llm_calls`, and validates the shared-notes subpath. Failures happen before any Daytona call.

## Root sandbox creation and resume

`ensure_sandbox` wraps `_ensure_sandbox` in a `sandbox.provision` span whose `action` attribute is
`create` or `reuse`. The inner method holds an `RLock` for the whole decision so two threads cannot
both create.

```mermaid
stateDiagram-v2
    [*] --> NoHandle
    NoHandle --> CreationPending: record requested + create
    CreationPending --> Ready: create returned
    CreationPending --> Uncertain: exception or lost response
    Uncertain --> Ready: exactly one labelled match adopted
    Uncertain --> Refused: zero or multiple matches
    Ready --> Settling: provider reports starting/stopping
    Settling --> Ready: stable state
    Ready --> Resumable: stopped/archived/paused
    Resumable --> Ready: client.start
    Ready --> Failed: error/build_failed/destroyed
    Failed --> [*]
```

The creation path is guarded against duplicates. Before the SDK call, the manager writes an
allocation journal entry with status `requested` and sets `_creation_pending`. If the create raises or
its response is lost, the next attempt lists sandboxes by the labels
`fleet_session=<session>` and `fleet_agent=<agent>`. It adopts the handle only when exactly one match
exists; otherwise it raises "Sandbox allocation outcome is uncertain" and refuses to create a second
one. Each sandbox carries `fleet_session`, `fleet_agent`, and `fleet_parent` labels, which is what
makes this recovery possible.

Root and child parameters differ:

| Parameter | Root | Child |
| --- | --- | --- |
| `ephemeral` | `disposable` | always `True` |
| `auto_delete_interval` | `-1` unless disposable | `0` |
| `ttl_minutes` | 120 | 30 |
| `linked_sandbox` | none | root sandbox id when `linked_children` |
| Volume mounts | session subpath plus optional `/learned` | only the child's agent subpath |

A child's create first calls `root.ensure_sandbox()` so the link target exists. A root create first
calls `reconcile_allocations` to delete expired, journaled allocations.

Resume is state-driven because the cached handle lags the provider. `_sandbox_state` calls
`refresh_data()` and reads `state`. The manager polls while the state is one of `starting`, `resuming`,
`restoring`, `creating`, `stopping`, `archiving`, or `pausing`, with a 1 second interval
and a 90 second settle bound (`_STATE_SETTLE_SECONDS`). `error`, `build_failed`, `destroyed`, and
`destroying` raise. `stopped`, `archived`, and `paused` trigger `client.start` under the retry helper,
and the namespace context cache is cleared because contexts do not survive a stop.

One Daytona client is shared per `(api_key, org_id)` pair. Each `Daytona()` instance opens its own
event-dispatcher connection and thread, so constructing one per manager would leak connections.

## Volume mounts and workspace layout

`volume_mounts(child=...)` returns the mounts for a create:

| Sandbox | Mount path | Subpath |
| --- | --- | --- |
| Root | `/workspace` | `session_volume_subpath(session_id)` |
| Root, when configured | `/learned` | `shared_notes_subpath` |
| Child | `/workspace` | `agents/<session_id>/<agent_id>` |

The supported workspace areas are `files`, `artifacts`, `memory`, `skills`, `buffers`, and
`sessions`. `src/fleet_rlm/sandbox/runtime/repl.py` creates them at import time when `/workspace`
exists, and puts `/workspace` on `sys.path`. Children never receive `/learned`; the shared mount is a
root-only view.

## Budgets

The root manager owns the budget for the entire agent tree. `consume_budget(count=1,
category="generation_query")` validates that `count` is a positive non-boolean integer and that the
category is known, calls `check_turn`, then charges under `_budget_lock`. Over-spending raises
`RuntimeError("Shared RLM budget exhausted (150 calls)")`; it does not silently truncate.

The four categories are fixed:

| Category | Charged by |
| --- | --- |
| `generation_query` | `llm_query` (1) and `llm_query_batched` (one per prompt, max 100) |
| `routing` | Hybrid triage decisions |
| `skill_selection` | `SkillRelevance` decisions, one per catalog Skill |
| `other_decisions` | `jev_decide_batched` (one per item) and other host decisions |

Each charge emits a `budget_update` event with `lm_calls`, `sandbox_errors`, `submit_rejections`,
`budget_breakdown`, and `max_llm_calls`. `tokens` and `estimated_cost` are emitted as `None`: the
host does not claim a cost it did not measure.

`reset_turn_budget` starts a fresh Turn. It ends the previous Turn, zeroes `_llm_calls_used`,
`_sandbox_errors`, `_submit_rejections`, and every breakdown category, clears child receipts and the
allocation counter, then sets `_deadline = monotonic() + turn_timeout_seconds` and arms a daemon
`threading.Timer` that calls `cancel_turn`. `end_turn` cancels the timer and clears the deadline.

Separate counters exist because they answer different questions. `record_sandbox_error` counts failed
remote Python executions. `record_submit_rejection` counts blocking host rejections of a SUBMIT. Both
roll up to the root and both appear in the persisted Turn outcome; neither is inferred from model
text.

## Deadlines and cancellation

`check_turn` is the cooperative cancellation point. It raises `RuntimeError("Turn cancelled")` when
the root's `_cancelled` event is set, and on deadline expiry sets the event and raises
`TimeoutError("Turn deadline exceeded")`. It is called before sandbox creation, before each
`run_code`, inside the host-tool invocation path, after each execution, and inside retry hooks.

`cancel_turn` is stronger. It sets the cancellation event, emits `cancellation_requested`, shuts down
every child, then stops the root sandbox under `with_retries` and clears the context cache. Stopping
the sandbox is what interrupts remote Python, including an infinite loop that a cell timeout might
not have reached. `run_namespace` also calls `cancel_turn` when the transport fails, so remote work
cannot continue after Fleet has lost the ability to observe it.

The remaining deadline bounds each execution: `repl.run` receives `max(1, int(remaining))`, and the
per-call host reply budget is `min(600, timeout)`.

## Child allocation

`allocate_child` wraps `_allocate_child` in a `sandbox.child_prepare` span and records the child agent
and sandbox ids. The inner method refuses before creating anything:

- `depth >= max_depth` raises "Agent recursion depth exhausted".
- `root._allocations >= max_children` or `len(root._children) >= max_active_children` raises
  "Child sandbox capacity exhausted; spawn refused to avoid a wait cycle". Refusing instead of
  queueing is intentional: a wait cycle between agents would deadlock the Turn.

With defaults, at most 8 children may be allocated per Turn, at most 4 may be live at once, and depth
stops at 3. The allocation counter resets each Turn.

Input selection is explicit when `input_paths` is given: at most 100 paths, normalized through
`_child_input_path`, and each must exist in the parent's workspace listing. Missing paths fail the
spawn. When `input_paths` is `None`, the default is every `files/` and `skills/` entry. In both cases
the parent's Skills are copied as ambient content rather than task inputs, so they are not recorded in
the input receipt.

Transfer uses two spans: `sandbox.input_read` on the parent (with target agent id, files requested,
files read, bytes read) and `sandbox.input_write` on the child (with source agent id, files requested,
bytes requested). A `sandbox.input_copy` span wraps the pair and records files copied and bytes read.
Receipts are recorded only after the whole batch lands, so a failed copy never leaves a partial
receipt. On any exception the child is marked failed and shut down before the error propagates.

Child receipts live on the root in `_child_receipts` and carry `agent_id`, `parent_agent_id`, an
`inputs` map of path to SHA-256, an `artifacts` list, and a `status` of `running`, `succeeded`, or
`failed`. `record_child_outcome` flips the status independently of whether the associated tool call
succeeded, which keeps "the agent ran" separate from "the agent's transport worked".

`collect_child_artifacts` promotes a child's new artifacts into `artifacts/<agent-id>/` on the parent.
It skips files whose bytes match the recorded input digest, so a copied-in artifact is not claimed as
child output. It enforces 25 MB and 100 files per child, rewrites promoted paths into root-relative
form, and then marks the child succeeded. `execution_evidence` observes real workspace bytes through
`src/fleet_rlm/optimize/evidence.py` before teardown; it never accepts a model-written manifest.

## Allocation journal and orphan cleanup

Every allocation is journaled at `.fleet/allocations/<agent_id>.json` with the agent id, session id,
sandbox id, status, and `expires_at = now + turn_timeout_seconds + 120`. Writes are atomic: a `.tmp`
file is replaced into place.

`reconcile_allocations` scans that directory before a root create. It considers only records for the
same Session whose `expires_at` has passed and whose agent id differs from its own. For each, it lists
sandboxes by `fleet_session` and `fleet_agent` labels and deletes every match with
`wait=True`. It never deletes resources it cannot identify through a journal entry. This is the
recovery path for a process that died between requesting and confirming a sandbox.

## Provider TTL, auto-stop, and eviction

Three independent time bounds apply:

| Bound | Value | Enforced by |
| --- | --- | --- |
| Turn deadline | 900 s (`turn_timeout_seconds`) | Host watchdog and `check_turn` |
| Provider idle auto-stop | 30 min (`auto_stop_minutes`) | Daytona |
| Provider TTL | 120 min root, 30 min child | Daytona |

Auto-stop is not deletion. A stopped root is resumed on the next `ensure_sandbox`; its contexts are
gone, so the next execution prepares a fresh namespace. Children are ephemeral with
`auto_delete_interval=0`, so they are removed by the provider even if the host failed to shut them
down.

`shutdown` is the eviction path. On a root it first calls `end_turn` and shuts down all children. Then
it swaps out `_sandbox`, `_contexts`, and `_interpreters` under the lock and marks every interpreter
closed. A child, or a disposable root, clears `/workspace` with a remote Python sweep that unlinks
files and symlinks and removes directories, then deletes the sandbox with `wait=True`, removes its
allocation journal file, drops itself from the root's child map, and emits `sandbox_deleted`. A
non-disposable root is stopped instead of deleted.

Two failure behaviors are preserved deliberately. If workspace cleanup fails, the manager emits
`workspace_cleanup_failed` and still deletes the sandbox, because a stopped sandbox cannot clean
itself. If the provider stop or delete fails, it logs, and for a child it restores the handle to
`_sandbox` so a later shutdown can retry. A child's running receipt becomes `failed` on shutdown, so
incomplete children are never reported as complete.

`reconcile_allocations` and `shutdown` are the only paths that delete Daytona resources. Both are
label- or journal-driven.

## Workspace file transfer

File transfer goes through the manager, never directly through the interpreter. Every operation
validates the relative path with `_workspace_relative_path` and checks the target remotely before
using Daytona's file API, because the SDK does not report symlinks.

| Method | Behavior |
| --- | --- |
| `list_workspace_files` | Remote walk, symlinks skipped and not traversed, sorted relative paths |
| `write_workspace_file` | Bytes only, 25 MB limit, parent checks, `fs.upload_file` with a 1,800 s timeout |
| `write_workspace_file_from_path` | Same limits, uploads a local path without loading it into memory |
| `read_workspace_file` | Remote metadata check first, then download; size mismatch raises |
| `read_workspace_file_to_path` | Path overload of the same flow |
| `stat_workspace_file` | Returns `size_bytes` and `sha256` without downloading |
| `delete_workspace_file` | Remote check rejects symlinks before `fs.delete_file` |
| `read_workspace_files` | One metadata check and one batched download, 100 MB total default quota |
| `write_workspace_files` | One metadata check and one batched upload |

The remote metadata check, built in `_workspace_files_metadata`, enforces all of the following for
each path:

- `root = realpath('/workspace')` and every intermediate component must be a directory, not a symlink.
- `commonpath((root, realpath(parent))) == root`, so a path cannot escape the mount.
- The target itself may not be a symlink.
- Reads refuse a missing target; writes refuse an existing non-file target.
- Sizes over `max_bytes` raise before transfer. The hard limit is 25,000,000 bytes.
- With `include_digest`, the file is hashed in 1 MiB blocks while `fstat` before and after must agree
  on size and on `(st_mtime_ns, st_ctime_ns)`; otherwise "workspace file changed while inspected".

Results are validated before use. A malformed metadata list, a wrong entry count, or a non-hex digest
raises "Invalid workspace file metadata". A download whose length differs from the checked size raises
"Workspace file changed or could not be downloaded". Batched reads reject the quota before any
download starts.

These rules are what make later features trustworthy: artifact digests, dataset revisions, and input
receipts all derive from the same checked metadata rather than from a model's claim.

## Learned notes

When `shared_notes_subpath` is set, a root sandbox mounts it at `/learned`. `write_learned_note` is
called after a committed Turn:

1. Return `None` when the mount is disabled or the note is blank.
2. Probe `os.path.ismount('/learned')` remotely. A sandbox created before the mount returns `None`
   without failing the Turn.
3. Build the file name from the sanitized session id and the first eight alphanumeric characters of
   the turn id.
4. Write YAML-ish front matter with `session`, `turn`, `trace_id`, `status: unreviewed`, and a
   one-line `summary` truncated to 120 characters, then the redacted body capped at 10,000
   characters.
5. Upload to `/learned/<session>-<turn>.md` with `fs.upload_file`.

`turn_inputs` reads them back in one remote exec together with workspace digests and a probed
environment description. Notes are optional hints: an unreadable mount yields an empty list and a
warning rather than a failed Turn. Only the newest `notes_limit` files (1 to 50) are read, and only
the `summary:` line is surfaced. Digests are required, and a malformed digest listing raises.

Learned notes are not Skills. They are never synchronized to `.fleet/skills`, and later Sessions see
them only as hints to verify. See [Bundled and user Skills](systems--skills--bundled-and-user-skills).

## Entry points for modification

| Change | Location |
| --- | --- |
| Creation parameters, labels, TTL, linked children | `_ensure_sandbox` in `src/fleet_rlm/sandbox/manager.py` |
| Resume states and settle bound | `_resume_if_needed` and the `_*_STATES` constants in `src/fleet_rlm/sandbox/manager.py` |
| Capacity limits | `_allocate_child` in `src/fleet_rlm/sandbox/manager.py` |
| Budget semantics | `consume_budget`, `reset_turn_budget`, `_usage_unlocked` |
| Deadline or watchdog | `check_turn`, `reset_turn_budget`, `cancel_turn` |
| File limits, symlink checks, digest rules | `_workspace_files_metadata` and the workspace methods |
| Orphan cleanup | `_record_allocation`, `reconcile_allocations` |
| Shutdown and workspace clearing | `shutdown` |

Because these are runtime invariants, changes here should come with focused tests in
`tests/sandbox/test_manager.py`. Live Daytona runs require explicit authorization.

## Key source files

| File | Role on this page |
| --- | --- |
| `src/fleet_rlm/sandbox/manager.py` | Everything described above except the transport internals |
| `src/fleet_rlm/workspace.py` | `session_volume_subpath`, `validate_session_id`, `_workspace_relative_path`, `_child_input_path` |
| `src/fleet_rlm/config.py` | `validate_shared_notes_subpath` and the settings that populate the dataclass |
| `src/fleet_rlm/sandbox/repl.py` | `create_context`, `delete_context`, `with_retries` used by lifecycle code |
| `src/fleet_rlm/sandbox/runtime/repl.py` | Creates the workspace area directories at import |
| `tests/sandbox/test_manager.py` | Lifecycle, budget, transfer, notes, and cleanup coverage |

## Related

- [Sandbox](systems--sandbox)
- [Interpreter and bridge](systems--sandbox--interpreter-and-bridge)
- [Session lifecycle](systems--session-and-workspace--session-lifecycle)
- [Workspace and datasets](systems--session-and-workspace--workspace-datasets)
- [Delegation](systems--engine--delegation)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Bundled and user Skills](systems--skills--bundled-and-user-skills)
- [Tracing](how-to-monitor--tracing)
