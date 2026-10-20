# Fun facts

Five things about the repository that are odd, load-bearing, or both. Each was
checked against the current tree at commit `26e199728`.

## 1. There are zero TODO, FIXME, HACK, or XXX comments

Running `rg -n 'TODO|FIXME|HACK|XXX' src tests scripts` exits with status 1 and
prints nothing across 195 files. That includes the sandbox runtime, the test
suite, and the shell-and-Python tooling in `scripts/`.

This is unusual for a project this size and this young. It is also not
necessarily good news: some of the work that would ordinarily sit in a TODO has
instead been recorded as deferred scope in `docs/` or dropped outright during
the Lite refactor.

## 2. Output is batched because Daytona drops websockets around 2,000 writes per second

Daytona sends each stdout `write()` from the sandbox as its own websocket
message, and drops the connection when writes burst at roughly 2,000 per second.
A chatty `print()` loop would therefore kill the execution transport before it
produced an answer.

The fix is a marker-line protocol. The sandbox-side runtime in
`src/fleet_rlm/sandbox/runtime/repl.py` captures all user output and returns it
on a single line prefixed with the `FLEET_RESULT` marker (`RESULT_MARK` at line
29). Host tool calls get a similar treatment through `FLEET_CALL`, one locked
line per call. The host side of the same protocol is in
`src/fleet_rlm/sandbox/repl.py`.

The consequence is that an execution has one result line, not a stream. It also
means a failed transport has an unknown outcome rather than a partial one, which
the Turn engine treats as an abort, not a retry.

## 3. Two files predate every structure in the current architecture

`src/fleet_rlm/cli.py` and `src/fleet_rlm/sandbox/manager.py` both trace their
first commit to 2026-02-07, in the very first week of the project. At that point
there was no FastAPI server, no SSE event protocol, no `Store`, no DSPy RLM
integration, and no terminal client.

They survived the Lite refactor, but not untouched. Both paths were deleted and
re-added inside `dca4032e6` on 2026-10-14, so the names are older than the
contents. Only `src/fleet_rlm/__init__.py` has an unbroken history from
2026-02-07.

## 4. The project has shipped under three names, and the database still says so

The package first appeared as `rlm-dspy-modal` (see the first commit,
`a2fc51a4d`). It later became `fleet-rlm`, which is still the distribution name
in `pyproject.toml`. The current application is described as Fleet RLM Lite.

The Postgres tables did not get renamed with the product. Every table in
`src/fleet_rlm/store/db.py` carries the `fleet_lite_` prefix: `fleet_lite_sessions`,
`fleet_lite_vfs_files`, `fleet_lite_memories`, `fleet_lite_turns`,
`fleet_lite_replay_snapshots`, `fleet_lite_runtime_settings`,
`fleet_lite_schema_migrations`, and `fleet_lite_review_labels`. The prefix is
also visible in the advisory lock key, `fleet_lite_schema_migrations` named
inside `pg_advisory_xact_lock`. Renaming would mean a migration, and a migration
of a live ledger is exactly the kind of thing this project avoids doing without
a reason.

## 5. The ungrounded-SUBMIT guard is a regex heuristic, not a proof

`_FIGURE` in `src/fleet_rlm/sandbox/interpreter.py` is a regular expression, not
an expression parser:

```python
_FIGURE = re.compile(r"(?<![\w.])\$?-?\d[\d,]*(?:\.\d+)?")
```

Its `_figures()` helper discards integers below 10 and any literal that is not
written with a decimal point, on the theory that small integers carry no
evidence. `_grounded()` then compares at the typed precision: a figure typed as
`3.14` is grounded if any observed value rounds to `3.14` at two decimal places.

So the guard catches a model that types a precise number it never saw, and it
lets through a model that types `7`. It is a heuristic aimed at the failure mode
that actually occurred, not a soundness proof, and the code says as much in the
docstrings.

## Related

- [by-the-numbers.md](by-the-numbers)
- [lore.md](lore)
- [overview/index.md](overview)
- [overview/architecture.md](overview--architecture)
- [how-to-contribute/testing.md](how-to-contribute--testing)
