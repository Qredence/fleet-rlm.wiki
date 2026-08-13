# Pitfalls
Active contributors: Zachary BENSALEM


These are the danger zones the backend defends against. Each entry names the trap, the failure mode it produces, and the concrete mitigation with the file path that carries it. Most mitigations fail closed: the system refuses rather than silently degrading. The single product rule from `docs/agent-harness/architecture-invariants.md` is that every check must never change a successful Turn outcome.

## No-progress loops

**The trap.** An RLM can repeat the same action forever. Without a guard, a Turn burns budget on an identical, unproductive step.

**The mitigation.** The interpreter returns bounded corrective feedback instead of stopping on recoverable mistakes. Empty or oversized code gets a direct repair message. A repeated identical action that makes no progress returns one bounded repair, and a second consecutive identical repeat raises `RunNoProgressError` and terminates the Turn. Any different action resets the counter. The error type is defined in `src/fleet_rlm/rlm/errors.py` and raised from `src/fleet_rlm/daytona/interpreter.py` and `src/fleet_rlm/rlm/tool_observer.py`.

**Where.** `src/fleet_rlm/rlm/errors.py`, `src/fleet_rlm/daytona/interpreter.py`, `src/fleet_rlm/rlm/tool_observer.py`.

## SSE ordering invariants

**The trap.** A stream with multiple starts or terminals, or a non-terminal last chunk, corrupts the client projection and the durable reload.

**The mitigation.** The stream opens with transient `data-status` preparation heartbeats (never recorded), then emits exactly one `start`, tool/artifact chunks, and exactly one terminal. Success ordering is `artifact.created*` then exactly one `run.completed`. Failure produces exactly one sanitized terminal with no history advance; cancellation produces one `abort` terminal with no `finish`/usage/checkpoint and a bounded cancelled tombstone pair in committed history. `src/fleet_rlm/chat/turn_coordinator.py` owns stream orchestration and terminal ordering, and `src/fleet_rlm/api/sse.py` validates each projected frame.

**Where.** `src/fleet_rlm/chat/turn_coordinator.py`, `src/fleet_rlm/api/sse.py`, `src/fleet_rlm/api/ui_stream.py`. See [Turn pipeline](systems--turn-pipeline) and [Native streaming](features--native-streaming).

## Cross-Sandbox TOCTOU on workspace files

**The trap.** A naive compare-then-mutate sequence reads a file from the host, then mutates it, letting another sandbox change the file between the two steps.

**The mitigation.** For write and append, checksum comparison and mutation run inside one mounted Workspace agent operation using target locks plus inode revalidation across I/O Sandboxes. There is no separate host read that rechecks after. Writes, appends, edits, and deletes accept optional SHA-256 preconditions and never recurse or follow symlinks. `src/fleet_rlm/daytona/workspace_agent.py` and `src/fleet_rlm/daytona/workspace_agent_runtime.py` own the read-modify-publish path.

**Where.** `src/fleet_rlm/daytona/workspace_agent.py`, `src/fleet_rlm/daytona/workspace_agent_runtime.py`.

## Volume backends that reject atomic `os.replace`

**The trap.** Some volume backends reject atomic rename and in-place overwrite of existing files, which can break a memory or workspace write and corrupt the log.

**The mitigation.** Memory mutation publication degrades in capability order: atomic `os.replace`, then direct `O_TRUNC` overwrite, then unlink-and-recreate for backends that reject both rename and every in-place write-open. A failed recreate restores the previous bytes before the bounded error surfaces, so a failed mutation never silently destroys the log. Reads are tolerant of torn files: an incomplete trailing record is omitted, and appends never repair or rewrite one.

**Where.** `src/fleet_rlm/daytona/workspace_memory.py`, `src/fleet_rlm/files/memory_*.py`.

## `max_upload_bytes` caps vs torn memory files

**The trap.** A memory file that grows past its cap, or is torn mid-append, must not be auto-repaired or compacted, because that would destroy data.

**The mitigation.** `max_upload_bytes` caps the whole memory file. Appends against a full or torn file fail closed, as does access to unsafe or invalid storage. There is no automatic compaction; deletion and edits require the explicit Tools. A read against a torn or oversized file omits the incomplete trailing record and surfaces a bounded warning count.

**Where.** `src/fleet_rlm/daytona/workspace_memory.py` and the `memory/` helpers under `src/fleet_rlm/files/`.

## Oversized `SUBMIT` output

**The trap.** A model can try to publish an answer larger than the public Turn output budget, which would either fail cryptically or leak oversized content.

**The mitigation.** An oversized or invalid final output maps to closed public messages. `src/fleet_rlm/chat/run_execution.py` translates `"Turn output is too large"` and `"Turn output is invalid"` into the public `RunFailedMessage`. Long operator reports are expected to be written to Session Workspace and then `SUBMIT` a short summary instead.

**Where.** `src/fleet_rlm/chat/run_execution.py`, `src/fleet_rlm/daytona/broker_source.py`, `src/fleet_rlm/daytona/interpreter_output.py`.

## Interpreter context does not persist across Runs

**The trap.** Assuming Python globals persist across Runs, or that a replaced Sandbox keeps them.

**The mitigation.** Within one Run, interpreter calls reuse one context so Python state persists across RLM iterations. Every later Run receives a fresh context, and replacing a Daytona Sandbox remounts the Workspace Volume Scope but does not preserve Python globals. Caller-owned interpreters are never shared across Runs or concurrently, and Fleet owns shutdown for caller-provided interpreters.

**Where.** `src/fleet_rlm/daytona/interpreter.py`, `src/fleet_rlm/rlm/dspy_contract.py`, `docs/architecture.md`.

## Profile mismatch fails before runtime services start

**The trap.** A profile that references a provider or environment that is not configured could start services and fail halfway, or leak an endpoint.

**The mitigation.** Production startup resolves one required profile from `config/fleet.toml`. Runtime settings resolve only environment names explicitly referenced by the selected policy; ambient selectors and unreferenced variables are ignored. `src/fleet_rlm/config.py` owns strict resolution, and a mismatch fails closed before runtime services start.

**Where.** `src/fleet_rlm/config.py`, `src/fleet_rlm/config_policy.py`. See [Profiles and policy](features--profiles-and-policy).

## Alembic schema drift

**The trap.** Live startup applies schema changes implicitly, or a database drifts from the canonical head and runs against a mismatched schema.

**The mitigation.** Alembic owns the live schema through one canonical baseline; live startup never calls `create_all`. `ensure_database_compatible` fails closed if the database is not at the canonical Alembic head. `create_tables` exists only for explicit SQLite test/offline helpers. Run `alembic check` against an upgraded empty database to detect drift.

**Where.** `src/fleet_rlm/persistence/database.py`, `alembic.ini`, `migrations/versions/`. See [Persistence](systems--persistence).

## Generated-contract drift

**The trap.** Hand-editing `openapi.yaml` or the generated TUI types, or letting the HTTP contract drift from them.

**The mitigation.** `make api-sync` owns both `openapi.yaml` and `tools/fleet-tui/src/generated/openapi.ts`. `make api-check` fails when the generated artifacts drift from the contract. Do not hand-edit either artifact.

**Where.** `openapi.yaml`, `tools/fleet-tui/src/generated/openapi.ts`, `make api-sync`/`make api-check`.

## Key source files

| File | Guards |
| --- | --- |
| `src/fleet_rlm/rlm/errors.py` | `RunNoProgressError`, `RunTerminalError` |
| `src/fleet_rlm/chat/run_execution.py` | Public Turn output budget messages |
| `src/fleet_rlm/chat/turn_coordinator.py` | Stream ordering, terminal ordering, cleanup |
| `src/fleet_rlm/api/sse.py` | Frame and chunk validation |
| `src/fleet_rlm/daytona/workspace_agent.py` | Cross-Sandbox compare-and-mutate, locking, inode revalidation |
| `src/fleet_rlm/daytona/workspace_memory.py` | Degraded publication, restore-on-failure, file caps |
| `src/fleet_rlm/config.py` | Strict profile resolution, fail-closed startup |
| `src/fleet_rlm/persistence/database.py` | Alembic compatibility, `create_tables` restriction |
