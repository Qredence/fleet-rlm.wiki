# Session lifecycle

Active contributors: Zachary Bensalem

A Session runtime is created lazily, owned by exactly one process at a time, fenced when ownership is
lost, and destroyed on eviction or shutdown. The mechanism is a PostgreSQL session-level advisory lock
held on a dedicated connection, plus an in-process registry that treats a lost lease as a hard
failure. This page describes the states, transitions, and cleanup order.

## Purpose

Fleet allows one process to serve a Session at a time while remaining safe if a worker dies or a
database connection drops. The advisory lock gives cross-process exclusion. The in-process
`turn_lock` gives single-Turn serialization. The `lease_lost` event bridges the two: once ownership is
questionable, the runtime refuses new work rather than continuing on stale assumptions.

## Directory layout

| Path | Responsibility |
| --- | --- |
| `src/fleet_rlm/session.py` | Registry, runtime, lease monitor, eviction, close |
| `src/fleet_rlm/store/db.py` | `acquire_session_lease`, runtime settings persistence |
| `src/fleet_rlm/api/deps.py` | `session_lock`, 2-second wait, 409 translation |
| `src/fleet_rlm/api/routes/sessions.py` | Evict, mode, model, context routes |
| `src/fleet_rlm/api/app.py` | Lifespan startup and shutdown order |
| `tests/lite/test_session.py` | Capacity, eviction, lease loss, rebuild tests |

## Registry states

At the registry level a Session is in one of four situations: absent, building, live, or stale.

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> Building: get() on first use
    Building --> Live: lease acquired
    Building --> Absent: build failure, lease closed
    Live --> Stale: lease probe fails and reacquire fails
    Live --> Absent: evict() or registry close()
    Stale --> Building: get() rebuilds after draining Turn
    Stale --> Absent: eviction completes
```

A runtime is only placed in `_sessions` after `_build` returns successfully. Any exception during
`_build` after lease acquisition calls `runtime.close_lease()` and propagates, so a half-built runtime
is never registered.

## Getting and creating a runtime

`SessionRuntimeRegistry.get(session_id)` validates the ID first, then takes the fast path:

1. Acquire `_lock`.
2. Look up the runtime.
3. If it exists and `lease_lost` is not set, return it.
4. If it does not exist, check capacity.
5. Release `_lock`.

Only a miss or a stale runtime continues. That slow path takes `_rebuild_lock`, re-checks under
`_lock` (another thread may have built it), and then either evicts the stale runtime or builds a new
one. `_build` runs outside `_lock` so unrelated Sessions keep using cached runtimes while a sandbox
starts or a stale one shuts down.

`_build` performs, in order:

1. Construct `DaytonaSandboxManager` with the Session ID, Volume ID, snapshot, budget limits, and
   child limits from settings.
2. Construct `VolumePostgresHarness(store, sandbox_mgr)`.
3. Construct `SessionRuntime`, including a `SkillManager` and an `AdaptiveFleetEngine` whose compiled
   path is `<compiled_program_dir>/<session_id>.json`.
4. `harness.ensure_session(session_id)`.
5. `runtime.lease = store.acquire_session_lease(session_id)`.
6. Read stored runtime settings and apply mode, models, and context.
7. Start the lease monitor.

If step 5 or later fails, the lease is closed and the exception propagates.

Capacity is `settings.max_active_sessions`, default 64, bounded from 1 to 1024. `_check_capacity_locked`
raises `RuntimeError("The maximum number of active Sessions has been reached")` when the dictionary is
full. The API translates this to a 503-class failure through `translate`, not a 409, because it is not
a lock contention case.

## Advisory lock ownership

`Store.acquire_session_lease` opens a dedicated, unpooled connection using the Store's connection class
and connection kwargs, then runs:

```sql
SELECT pg_try_advisory_lock(hashtextextended(<session_id>, 17))
```

If the lock is not acquired, it closes the connection and raises
`RuntimeError("Session is owned by another worker")`. A session-level advisory lock is used rather
than a transaction-level one because the lock must outlive any single transaction. That requirement is
why Lakebase's transaction pooler is not suitable for the lease connection, as noted in
`docs/reference/database.md`.

One connection is held per live runtime for as long as the runtime exists. The connection is not
returned to the pool.

## Lease renewal

`start_lease_monitor(interval_seconds=10.0)` starts one daemon thread named `fleet-session-lease`. On
each interval it runs `SELECT 1` on the lease connection.

- Success: continue.
- Failure: assume the connection dropped. Lakebase may have closed an idle connection.
  - Try `store.acquire_session_lease(session_id)` on a fresh connection, which also mints a fresh
    credential in OAuth mode.
  - If that succeeds, swap the connection under `_lease_lock`, close the old connection, and continue.
  - If it fails and the monitor has not been asked to stop, set `lease_lost` and call
    `sandbox_mgr.cancel_turn()` to stop remote work.

Renewal cannot publish a connection after closure begins. Both `close_lease` and the renewal path take
`_lease_lock`, and each checks `_lease_monitor_stop` before assigning `self.lease`. If stop was set
while reacquiring, the new connection is closed instead of installed.

## Fencing before release

The invariant is that a stale runtime must be fenced before its Turn lock is released, so a thread
that acquired the lock just before eviction cannot use the runtime afterwards.

`_evict_locked`:

1. Read the runtime under `_lock`.
2. Try `runtime.turn_lock.acquire(timeout=2.0)`; on failure raise `TimeoutError`.
3. Under `_lock`, confirm the dictionary still holds that exact runtime, set `lease_lost`, and pop the
   runtime.
4. Call `sandbox_mgr.shutdown()`, then `close_lease()` in a `finally`.
5. Release `turn_lock` in a `finally`.

Because `lease_lost` is set before the dictionary entry is removed and before the lock is released,
`assert_lease_held()` fails for any thread that later obtains the lock. Routes call
`assert_lease_held()` inside `session_lock`, and `engine/turn.py` calls it before preparing and before
committing, so both boundaries check.

`evict` takes `_rebuild_lock` and delegates to `_evict_locked`. If another thread is rebuilding the
same Session, eviction waits rather than racing.

## Turns and lock contention

`turn_lock` is the in-process serialization point for a Session: Turns, workspace writes, context
changes, mode changes, model changes, memory writes, and Skill operations all take it.

The API's `session_lock` context manager in `src/fleet_rlm/api/deps.py` waits `_LOCK_WAIT_SECONDS`,
currently 2.0 seconds. If the lock is still held, it raises `HTTPException(409, "A Turn is running on
this Session; retry when it completes")`. The reason for a short wait is that routes run in FastAPI's
bounded threadpool and a Turn can hold the lock for up to the Turn timeout of 900 seconds by default;
waiting would pin a worker.

The streaming Turn route takes the lock differently. `_acquire` in `src/fleet_rlm/api/routes/turns.py`
offloads `turn_lock.acquire` to a thread and shields it, so the event loop is not blocked. If the client
disconnects while waiting, the lock is released as soon as the worker acquires it. The route releases
the lock in a `finally` after the stream completes.

Eviction also surfaces as 409. `DELETE /sessions/{session_id}` calls `registry.evict`; a
`TimeoutError` becomes 409 with the same "retry when it completes" text, and a `False` return becomes
404.

```mermaid
sequenceDiagram
    participant Client
    participant Route as api/routes
    participant Dep as deps.session_lock
    participant RT as SessionRuntime
    participant Turn as Turn worker

    Client->>Route: request
    Route->>Dep: session_lock(runtime)
    Dep->>RT: turn_lock.acquire(timeout=2s)
    alt lock free
        Dep->>RT: assert_lease_held()
        Dep-->>Route: proceed
        Route-->>Client: response
        Dep->>RT: turn_lock.release()
    else Turn holds lock
        Dep-->>Route: 409
        Route-->>Client: retry when complete
    end
    Turn->>RT: turn_lock held for the Turn
```

## Persisted per-Session settings

`fleet_lite_runtime_settings` stores a JSONB object. The routes write it and then apply the change to
the live runtime only after the save succeeds:

- `PUT /sessions/{id}/mode` saves `{"mode": ..., "context": ...}` and calls `runtime.set_mode`.
- `PUT /sessions/{id}/context` stats the workspace file, builds a `WorkspaceDataset` from the
  descriptor, saves `{"mode": ..., "context": ...}`, and assigns `runtime.context`.
- `DELETE /sessions/{id}/context` saves `{"mode": ..., "context": null}` and clears the runtime field.
- `PUT /sessions/{id}/model` checks that the requested model is an accessible chat service, builds an
  engine with the new root/sub pair, saves `{"models": {"root": ..., "sub": ...}}`, and installs the
  engine.

On rebuild, `_build` applies the saved values. `settings_for_session` maps persisted `mode` to
`execution_mode` and persisted root/sub model names to `fleet_root_model` and `fleet_sub_model`. It
ignores anything else, so persisted data cannot set credentials or provider endpoints. A saved
`context` object is passed back through `WorkspaceDataset(**saved["context"])`, which re-validates the
path and metadata.

`runtime_configuration` reports the effective configuration by layering the runtime's overrides over
the process settings. `/sessions/{id}/config` returns mode, root and sub models, the context
descriptor, the configuration block, and limits.

## Lost lease and rebuild

When the lease monitor cannot reacquire the lock, it sets `lease_lost` and cancels the sandbox Turn.
The runtime stays in `_sessions` until the next `get`. At that point:

- If the runtime is present and `lease_lost` is set, `get` logs a warning and calls `_evict_locked`.
- If a Turn is still draining and eviction times out, `get` raises
  `RuntimeError("Session ownership lease was lost while a Turn is still draining; retry when it
  completes")`.
- Otherwise eviction completes and a fresh runtime is built, which reacquires the advisory lock and
  reloads persisted settings and context.

`assert_lease_held` is the fence used at request and Turn boundaries: it raises
`RuntimeError("Session ownership lease was lost; runtime must be rebuilt")` once `lease_lost` is set.

## Closing

There are three closure paths with different scopes.

| Path | Scope | Order |
| --- | --- | --- |
| Turn completion | One Turn | Release `turn_lock` after the commit |
| Eviction | One Session | Fence, remove from registry, `sandbox_mgr.shutdown()`, `close_lease()`, release `turn_lock` |
| Registry close | All Sessions | Set `lease_lost` for all, clear dictionary, shut down sandboxes in a pool of up to 8, then close every lease |

`close_lease` stops the monitor, sets `lease_lost`, joins the monitor thread for up to 5 seconds, and
closes the dedicated connection. `close` shuts sandboxes down concurrently because each shutdown can
be a network round trip, while lease closure is sequential and cheap.

## API shutdown order

FastAPI lifespan cleanup in `src/fleet_rlm/api/app.py` runs three steps in nested `finally` blocks:

```mermaid
sequenceDiagram
    participant App as lifespan finally
    participant Reg as SessionRuntimeRegistry
    participant Store
    participant MLF as MLflow

    App->>Reg: to_thread(registry.close)
    Reg->>Reg: fence, clear, shutdown sandboxes, close leases
    App->>Store: to_thread(store.close) when not injected
    Store->>Store: close migration pool, close runtime pool
    App->>MLF: flush_trace_async_logging()
```

The order matters. Sandboxes need their Session harness and lease to shut down cleanly, so the
registry closes first. The Store pool closes after no Session can use it. MLflow flush runs last
because uvicorn re-raises SIGTERM after graceful stop, which would otherwise skip MLflow's exit-time
flush.

A Store passed into `create_app(store=...)` is owned by the caller and is not closed by the lifespan.
The migration pool, however, is always closed after migrations, before the app serves.

## Configuration

| Setting | Default | Effect |
| --- | --- | --- |
| `max_active_sessions` | 64 | Maximum live runtimes per process |
| `turn_timeout_seconds` | 900 | Upper bound on how long a Turn can hold `turn_lock` |
| `daytona_auto_stop_minutes` | 30 | Provider auto-stop for an idle sandbox |

`max_active_sessions` is aliased by `FLEET_MAX_ACTIVE_SESSIONS` and `MAX_ACTIVE_SESSIONS` and bounded
to 1 through 1024.

## Entry points for modification

- Lease probe interval: `start_lease_monitor` call in `_build` and its `interval_seconds` parameter.
- Eviction wait: `_EVICT_WAIT_SECONDS`.
- Lease join timeout: `_LEASE_MONITOR_JOIN_SECONDS`.
- Route lock wait: `_LOCK_WAIT_SECONDS` in `src/fleet_rlm/api/deps.py`.
- Shutdown concurrency: `ThreadPoolExecutor(max_workers=min(8, len(runtimes)))` in `close`.
- Capacity: `max_active_sessions` in `src/fleet_rlm/config.py`.

## Key source files

| Path | Contents |
| --- | --- |
| `src/fleet_rlm/session.py` | Registry, runtime, lease monitor, eviction, close |
| `src/fleet_rlm/store/db.py` | Advisory lock acquisition and runtime settings |
| `src/fleet_rlm/api/deps.py` | Session lock, wait duration, 409 |
| `src/fleet_rlm/api/routes/sessions.py` | Evict, mode, model, context persistence |
| `src/fleet_rlm/api/routes/turns.py` | Turn lock acquisition from the event loop |
| `src/fleet_rlm/api/app.py` | Lifespan cleanup order |
| `src/fleet_rlm/engine/turn.py` | Lease checks at Turn boundaries |
| `tests/lite/test_session.py` | Lease loss, renewal, capacity, eviction |

## Related

- [Session and workspace](systems--session-and-workspace)
- [Workspace datasets](systems--session-and-workspace--workspace-datasets)
- [Store](systems--store)
- [Sandbox lifecycle and leases](systems--sandbox--lifecycle-and-leases)
- [Turn pipeline](systems--engine--turn-pipeline)
- [Session and Turn primitives](primitives--session-and-turn)
- [Configuration](reference--configuration)
- [Architecture](overview--architecture)
