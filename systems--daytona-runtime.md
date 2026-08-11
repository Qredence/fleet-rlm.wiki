# Daytona runtime
Active contributors: Zachary BENSALEM

The Daytona runtime is Fleet RLM's provider-backed execution subsystem. It
turns a Run into a fresh, scoped Daytona Interpreter Lease while keeping
Workspace-owned bytes on a durable Volume. The subsystem is deliberately
narrow: Daytona SDK imports, provider state normalization, Sandbox lifecycle,
interpreter mediation, and mounted-volume access live under
`src/fleet_rlm/daytona/`.

This is not a second application composition. The FastAPI lifespan installs one
complete [Daytona composition](systems--composition), and routes receive its
provider-neutral services through the runtime inventory. The maintained client
does not talk to Daytona directly; it consumes Runtime Events projected by the
API. See [system architecture](overview--architecture) for the wider
Turn path.

## Production and private-test composition

| Composition | Provider behavior | State and purpose |
| --- | --- | --- |
| `daytona` | `AsyncDaytona`, real Sandboxes, scoped Volume mounts, native Daytona interpreter | Production/local BYOK runtime; requires the selected TOML policy, Daytona credentials, a fixed Snapshot, database, and model credentials |
| deterministic private composition | `TestingRunEnvironmentProvider`, `TestingInterpreter`, in-memory sink and `HostVolumeMirror` | Credential-free unit/contract/e2e tests; not a public Run Environment and not a Daytona fallback |

The private composition is intentionally explicit in
`src/fleet_rlm/composition/testing.py`.
It does not emulate provider availability, Sandbox replacement, or the HTTP
broker. Tests that need those contracts use focused fakes under
`tests/unit/backend/`.

## Resource graph

```mermaid
flowchart TD
    APP["FastAPI lifespan"] --> INV["RuntimeInventory"]
    INV --> RES["DaytonaRuntimeResources"]
    RES --> CLIENT["one process-scoped AsyncDaytona"]
    RES --> MANAGER["DaytonaSessionManager"]
    MANAGER --> ADMIT["DaytonaAdmission<br/>max 8 active leases"]
    MANAGER --> BIND["SandboxBinding store"]
    MANAGER --> SANDBOX["retained root Sandbox"]
    SANDBOX --> LEASE["fresh InterpreterLease per Run"]
    LEASE --> RLM["native DSPy RLM"]
    RLM --> INTERP["DaytonaCodeInterpreter"]
    INTERP --> BROKER["HTTP-in-Sandbox host-tool broker"]
    RES --> VOL["Workspace Volume"]
    VOL --> SCOPE["workspaces/<workspace UUID>"]
    SCOPE --> DATA["files, projects, sessions, attachments, artifacts, memory"]
    GATEWAY["DaytonaWorkspaceGateway"] --> IO["ephemeral mounted I/O Sandbox"]
    IO --> VOL
```

The root execution Sandbox is retained by Session binding and normally stopped
after five minutes of idleness. The Interpreter object is never reused across
Runs: release shuts it down, clears the active lease, and schedules idle
stopping. The durable Volume and its Workspace subpath are the continuity
boundary when a Sandbox is replaced.

## One Run through Daytona

1. `DaytonaSessionManager.acquire()` validates the non-zero Workspace UUID,
   takes process admission, and claims the Session's one active lease.
2. The manager resolves or creates the named Volume, computes
   `workspaces/<workspace_id>`, and reuses only a binding whose Snapshot,
   labels, mount, and provider state can be verified.
3. A missing, stopped, or unrecoverable Sandbox is started or replaced. New
   Sandboxes are checked for exact Snapshot provenance, mount metadata, and the
   required Volume layout before the lease is persisted.
4. `DaytonaCodeInterpreter` gives the fresh DSPy RLM a persistent namespace for
   that Run. Generated code, host Tools, and `SUBMIT` cross the broker boundary
   without exposing provider credentials to the Sandbox.
5. Preparation registers bounded Attachment, Artifact, Session Workspace,
   Project, URL, Skill, and Workspace Memory capabilities. Native execution
   emits transport-neutral evidence; the Turn pipeline owns commit and replay.
6. Cleanup shuts down the broker and interpreter, releases admission, and
   leaves durable Workspace bytes intact. A late acquisition is adopted by the
   cleanup supervisor and quarantined before ownership is released.

## Contracts at the provider boundary

The Daytona package is the only SDK import boundary. `platform.py` lazily
constructs the client and maps provider errors; all other packages consume
protocols or composed services. Missing is recognized only for explicit
provider not-found. Authentication, network, timeout, quota, 5xx, validation,
mount, and interpreter failures remain typed failures rather than silently
creating replacements. Public messages are sanitized for credentials and
private paths.

The [Sandbox and lease page](systems--daytona-runtime--sandboxes-and-leases) covers admission and
replacement. [Interpreter and broker](systems--daytona-runtime--interpreter-and-broker) covers the
sync/async bridge and host-tool channel. [Volumes and Workspace](systems--daytona-runtime--volumes-and-workspace)
covers mounts, path safety, file operations, and durable Workspace state.
[Provisioning and Snapshots](systems--daytona-runtime--provisioning-and-snapshots) covers image
provenance, diagnostics, recovery, and cleanup.

## Source and test map

| Concern | Full repository-root source path | Focused evidence |
| --- | --- | --- |
| Runtime resource graph and Run preparation | `src/fleet_rlm/daytona/run_environment.py` | `tests/unit/backend/test_daytona_lifecycle_benchmark.py` |
| SDK adapters and provider states | `src/fleet_rlm/daytona/platform.py` | `tests/unit/backend/test_sandbox_lifecycle.py` |
| Admission, bindings, and leases | `src/fleet_rlm/daytona/session_manager.py` | `tests/unit/backend/test_daytona_admission.py` |
| Composition ownership | `src/fleet_rlm/composition/daytona.py` | `tests/contracts/backend/test_daytona_import_boundary.py` |
| Workspace mount and byte gateway | `src/fleet_rlm/daytona/workspace_gateway.py` | `tests/unit/backend/test_workspace_volume_gateway.py` |

## Invariants worth preserving

- A public Daytona mount is always scoped to one non-zero Workspace UUID.
- A Run owns a fresh Interpreter Lease; no interpreter namespace crosses Runs.
- The durable Volume, not the Sandbox filesystem, owns Workspace continuity.
- Provider replacement preserves Volume identity and Workspace subpath.
- Grouped Volume operations use one ephemeral I/O Sandbox and delete it on
  context exit.
- Runtime Events, public SSE chunks, and durable Turn parts remain separate.
- Daytona failure messages never expose credentials, raw provider internals, or
  provider paths.
