# Workspace agent

Active contributors: Zachary BENSALEM

## Purpose

The Workspace Agent is a versioned, stdlib-only Python program Fleet installs and executes *inside* each Daytona Sandbox to perform all Session Workspace file and Workspace Memory mutations. Before P22, every operation retransmitted the full ~53 KiB remote source; P22 (`src/fleet_rlm/daytona/workspace_agent.py` + `src/fleet_rlm/daytona/workspace_agent_runtime.py`) turned it into an installed module uploaded once per Sandbox and guarded by a fail-closed handshake, cutting normal operations to a compact JSON request envelope. P23 (`src/fleet_rlm/daytona/memory_outbox_reconcile.py`) uses the same machinery to deliver crash-recoverable Memory promotion intents.

The agent exists for correctness, not just wire economy: Volume mutations must be atomic per call, and any host-side read-modify-write across separate SDK calls would reopen a cross-Sandbox TOCTOU window (two Fleet-owned Sandboxes can be mounted on the same subpath concurrently — the retained Run Sandbox and an ephemeral I/O Sandbox). Running the compare-and-mutate inside the Sandbox lets `fcntl.flock` plus inode revalidation serialize the callers at the storage layer.

## Directory layout

```
src/fleet_rlm/daytona/
├── workspace_agent.py           # host adapter, install + handshake, metrics, error mapping
├── workspace_agent_runtime.py   # remote program source (never imported on the host)
└── memory_outbox_reconcile.py   # P23 MemoryOutboxReconciler delivery worker
```

## Key abstractions

| Type / function | File | Description |
|---|---|---|
| `run_workspace_agent` / `run_workspace_agent_async` | `src/fleet_rlm/daytona/workspace_agent.py` | Host entry points for one remote operation |
| `build_installed_workspace_agent_source` | `src/fleet_rlm/daytona/workspace_agent.py` | Wraps the runtime into a versioned `handle(request)` module |
| `build_workspace_agent_request_code` | `src/fleet_rlm/daytona/workspace_agent.py` | Compact request shim (~700 B for a read/stat) |
| `WorkspaceAgentProtocolError` | `src/fleet_rlm/daytona/workspace_agent.py` | Fail-closed handshake / protocol violation |
| `WorkspaceAgentMetrics` | `src/fleet_rlm/daytona/workspace_agent.py` | Per-Sandbox P22 evidence counters |
| `handle(request)` manifest | `src/fleet_rlm/daytona/workspace_agent_runtime.py` | Remote dispatch over 14 operations |
| `MemoryOutboxReconciler` | `src/fleet_rlm/daytona/memory_outbox_reconcile.py` | Bounded outbox drain per Workspace |
| `MemoryOutboxReconcileReceipt` | `src/fleet_rlm/daytona/memory_outbox_reconcile.py` | Counts-only drain report |

## How it works

### Install and handshake (P22)

`workspace_agent.py` loads the runtime source as packaged text via `importlib.resources` (it is never imported as host code), splits it at the dispatch marker, and rewraps it as `build_installed_workspace_agent_source()`: module-level helpers plus a `handle(request)` function and an `_AGENT_HANDSHAKE` manifest declaring protocol version `fleet.workspace-agent/v1`, source SHA-256, the 14 supported operations (`list`, `stat`, `tail_read`, `read`, `read_page`, `append`, `memory_migrate`, `memory_append`, `memory_edit`, `memory_delete`, `unlink`, `delete`, `patch`, `write`), request/response bounds (both 16 MiB), and capability claims (`fcntl_flock_inode_revalidation` locking, `replace_overwrite_recreate` replacement, `non_atomic_overwrite_cleanup_warning` fallback).

```mermaid
graph TD
    HOST["host: run_workspace_agent_*"] --> SUPPORTS{"sandbox has fs.upload_file?"}
    SUPPORTS -->|no (test doubles)| LEGACY["legacy full-source code_run"]
    SUPPORTS -->|yes| ENSURE["ensure: handshake code_run"]
    ENSURE --> VALID{"handshake valid?"}
    VALID -->|yes| REQ["compact JSON request via code_run"]
    VALID -->|no| UPLOAD["upload installed module once"]
    UPLOAD --> ENSURE
    ENSURE -->|still invalid| FAIL["raise WorkspaceAgentProtocolError (fail closed)"]
    REQ --> AGENT["remote handle(request)"]
    AGENT --> LOCK["open_chain dir-fds + fcntl.flock + inode revalidation"]
    LOCK --> MUTATE["op: read/append/patch/memory_*"]
    MUTATE --> PUBLISH["publish: os.replace → recreate → overwrite fallback + fsync"]
    PUBLISH --> RESP["typed ok/error response"]
```

First use of a Sandbox sends a `__handshake__` request; a mismatch or transport hiccup installs the module to `/home/daytona/fleet_rlm_workspace_agent_v1.py` (non-Volume path, versioned by protocol) and retries the handshake once. Verification checks protocol version, source checksum, operation list, byte bounds, and capability claims — any deviation raises `WorkspaceAgentProtocolError` and never falls back silently. Verified state is cached per Sandbox id, so a retained Sandbox pays for one install while a replacement Sandbox installs independently. Sandboxes without an `fs.upload_file` surface (private test doubles) keep the legacy full-source transmission; that compatibility path is opt-in by shape, and real sandbox mismatches fail closed instead of degrading to it.

### What runs inside the Sandbox

The remote program (`workspace_agent_runtime.py`) implements:

- Safe path handling: `open_chain`/`open_parent` walk with `dir_fd` and `O_NOFOLLOW`, rejecting symlinks and non-regular nodes such as FIFOs; deletes target regular files and EMPTY directories only and never recurse.
- Locking: `fcntl.flock` on the target (or a memory-scoped lock file) with inode revalidation, serializing mutations across independent Sandboxes mounted on the same subpath.
- Capability-ordered publish: atomic `os.replace` from a temp file; on unsupported errno families (`EPERM`/`EXDEV`/`EOPNOTSUPP`/`ENOSYS` plus numeric 38/95), fall back to recreate/overwrite, always ending with file and directory `fsync`. A Volume backend rejecting atomic replace keeps the new content even if only the final fsync fails.
- Memory operations: `memory_append` (with `memory_id_collision` and `supersedes_not_active` conflict details), `memory_edit` (one read-modify-publish that upgrades v1 rows to v3 preserving id and timestamp), `memory_delete`, and `memory_migrate` (move legacy root `MEMORIES.md` into `memory/`).
- `expected_sha256` preconditions evaluated inside the same locked operation, closing the cross-Sandbox TOCTOU window that a host stat/read would leave open.

Remote error vocabulary is closed and maps host-side: `conflict` (with a stable `detail` such as `checksum_mismatch`, `not_empty`, `ambiguous`), `not_found`/`is_directory`/`not_directory` to the Python builtins, bounded `ValueError` variants, `protocol_mismatch`/`request_invalid` to `WorkspaceAgentProtocolError`, and `unsupported_storage` to `WorkspaceAgentStorageError`.

### Memory promotion outbox (P23)

`MemoryOutboxReconciler` (`src/fleet_rlm/daytona/memory_outbox_reconcile.py`) delivers rows from the SQL outbox (`persistence/repositories/memory_promotion_intents.py`) so Memory Candidate promotion survives host crashes. `reconcile_once` claims one bounded batch (`claim_due`, default limit 100) with a unique claim owner, groups intents by Workspace, drops (completes with `REASON_POLICY_DENIED`) intents whose category left the allowed set, then opens one ephemeral mounted Sandbox per Workspace via `gateway.open_sandbox(purpose="memory-outbox-reconcile")` and replays each pinned v3 record through `DaytonaWorkspaceMemoryStore.append_record`.

Byte-identical replay makes delivery idempotent at the mounted agent: a duplicate append hits the store's same-record idempotence or the closed conflict vocabulary (`memory_id_collision`, `supersedes_not_active`) and is completed, never retried. Store-full/unavailable and unexpected failures are requeued with bounded attempts until the row dead-letters; a provider/gateway failure requeues the whole unattempted batch and marks the receipt `provider_unavailable`. Receipts carry counts only — never Memory content. See [Memory candidates](features--memory-candidates).

## Integration points

- Every workspace file op in `src/fleet_rlm/daytona/workspace_fs.py` and every memory op in `src/fleet_rlm/daytona/workspace_memory.py` funnels through `run_workspace_agent`; see [Volumes and workspace](systems--daytona-runtime--volumes-and-workspace).
- The outbox reconciler is scheduled by the composition; intents are produced by `src/fleet_rlm/files/memory_candidates.py` after Turn commit.
- P22 transport evidence comes from `workspace_agent_metrics(sandbox)`.

## Entry points for modification

- Add or change an operation: edit the dispatch in `src/fleet_rlm/daytona/workspace_agent_runtime.py`, add the name to `WORKSPACE_AGENT_SUPPORTED_OPERATIONS`, and bump `WORKSPACE_AGENT_PROTOCOL_VERSION` in `src/fleet_rlm/daytona/workspace_agent.py` — the handshake rejects old installs automatically.
- Adjust wire bounds: `WORKSPACE_AGENT_REQUEST_MAX_BYTES` / `WORKSPACE_AGENT_RESPONSE_MAX_BYTES`.
- Adjust outbox batch shape: `batch_size` on `MemoryOutboxReconciler`.

## Key source files

| File | Role |
|---|---|
| `src/fleet_rlm/daytona/workspace_agent.py` | Versioned install, fail-closed handshake, error mapping |
| `src/fleet_rlm/daytona/workspace_agent_runtime.py` | Remote locking/atomic mutation program |
| `src/fleet_rlm/daytona/memory_outbox_reconcile.py` | Crash-recoverable promotion delivery (P23) |
| `src/fleet_rlm/persistence/repositories/memory_promotion_intents.py` | SQL outbox claim/complete/requeue |

Related: [Daytona runtime](systems--daytona-runtime) for where the agent sits in a Turn, and [Sandbox lifecycle in this package](systems--daytona-runtime--sandboxes-and-leases) for the Sandboxes it runs in.
