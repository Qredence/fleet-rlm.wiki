# Sandboxes

**Active contributors:** Zachary BENSALEM

Daytona provides the Session's Sandbox and persistent Workspace storage. The Root Run and delegated RLMs share that Workspace, but each gets a fresh Python Execution Context. A later Turn can read an earlier Artifact, not an earlier Run's Python variables.

## Provisioning and reuse

- The Sandbox is provisioned lazily on first use, from the configured Snapshot (`fleet-rlm-py313-dspy35-v1` by default). The configured Daytona Volume's `sessions/{session_id}` subpath mounts at `/workspace`; provisioning recreates `files/` and `artifacts/` because the mount can hide the image's directories.
- The API conditionally writes the Sandbox ID to the Session in Postgres. If concurrent provisioning loses that write, it attempts to delete its new Sandbox and opens the winner. If a bound Sandbox is stopped, Fleet starts it before use. The default auto-stop interval is 15 minutes.
- Session deletion commits the database change before attempting Sandbox deletion. The handler does not explicitly remove the Volume subpath. Offline optimization uses a separate, volume-free Sandbox and requests its deletion in a `finally` block. See [Optimization](systems--optimization).

The snapshot recipe uses Python 3.13, DSPy 3.5.0, and preinstalled analysis libraries. Build it with `backend/` as the context so the recipe can copy Skills into read-only `/opt/skills`. The serving worker keeps the Daytona client on the host and does not pass host LM or database credentials into the Sandbox. See [Workspace files](features--workspace-files) for the file API and manifest.

## Python cells and host tools

`DaytonaCodeInterpreter` adapts DSPy's synchronous interface to async Daytona SDK calls. Its first operation creates a context with `/workspace` as the working directory; successive cells in that context reuse a Python namespace. The guest prelude injects inputs, exposes registered tool stubs, bounds output, and turns `SUBMIT(...)` into DSPy's `FinalOutput`.

Daytona's execution socket only streams output. The guest sends token-tagged JSON records over stdout for tool requests and submissions; the host filters the records out of ordinary cell output, validates requests against registered tools, and executes those tools on the host. The reply goes to a private `/tmp` mailbox outside the Volume mount: the host uploads a temporary file and renames it into place, and the guest reads and unlinks it. This is an internal interpreter bridge, not the browser's SSE protocol.

## Timeouts and cleanup

The cell watchdog defaults to 120 seconds of Sandbox-active time and pauses while host tool calls are pending. The SDK execution and guest reply wait have a separate, longer timeout. A recoverable cell timeout deletes the context and reports a Python execution error; a later cell can start a fresh context, with Workspace files preserved and in-memory variables cleared. A connection/transport timeout is fatal to that interpreter instead of triggering a retry in place.

Normal DSPy shutdown and Run cancellation both go through `abort()`. It closes the interpreter to new work and late replies, waits for active execution and its tool tasks to unwind, then deletes the context and removes its mailbox. Cleanup targets the Execution Context, not the shared Workspace or the Session Sandbox. If MLflow tracing is active, Python cells emit nested `daytona.python.execute` tool spans. See [Agent runtime](systems--agent-runtime) for how the runner coordinates cancellation.

## Source map

| Path | What to look for |
| --- | --- |
| `backend/src/fleet_rlm/interpreter.py` | Daytona `.v0` calls, Volume mount, guest prelude, mailbox, watchdog, and cleanup |
| `backend/src/fleet_rlm/api.py` | `_ensure_bound_sandbox` resolves provisioning races; `delete_session` removes compute after the database commit |
| `backend/snapshot/Dockerfile` | Snapshot packages, Skills, and default working directory |
| `backend/tests/test_phase2_engine.py` | Provisioning and reuse, cell tracing, timeout recovery, slow host calls, and cancelled replies |
| `backend/tests/test_phase3_api.py` | First-use binding races and disconnect cleanup |
