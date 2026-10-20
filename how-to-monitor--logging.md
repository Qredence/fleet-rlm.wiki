# Logging

Active contributors: Zachary Bensalem

Fleet uses the Python standard library `logging` module with one module-level
logger per source file. There is no JSON formatter, no log shipper, and no
logging configuration call inside `src/fleet_rlm/`. What an operator sees depends
on how the process was started.

## Destinations

| Start mode | Destination | Notes |
| --- | --- | --- |
| `fleet cli` | `.fleet/logs/server.log` | `src/fleet_rlm/launcher.py` opens the file in append mode and points the API child process stdout and stderr at it. |
| `fleet cli` with local MLflow | `.fleet/logs/mlflow.log` | The managed MLflow child process writes here. |
| `fleet serve` | Terminal stdout and stderr | Uvicorn owns the console. Redirect with the shell if a file is wanted. |
| Standalone commands (`fleet eval`, `fleet trace verify`, `fleet optimize`) | Terminal | These commands print through a Rich `Console`, not through logging. |

`ManagedProcess.start` in `src/fleet_rlm/launcher.py` merges stderr into stdout,
sets `start_new_session=True`, and removes inherited `MLFLOW_TRACKING_URI`,
`MLFLOW_EXPERIMENT_NAME`, and `MLFLOW_EXPERIMENT_ID` from the child environment.
The file is never truncated by Fleet. Rotate or remove `.fleet/logs/` outside the
process if it grows.

Because no handler or level is configured, module loggers propagate to the root
logger. Python's last-resort handler writes `WARNING` and above to stderr. That
means `WARNING` and `ERROR` records normally reach the file or terminal, while
`INFO` and `DEBUG` records may be dropped unless the surrounding environment
configures logging. The two `INFO` calls in `src/fleet_rlm/skills.py` are
therefore informational only when a host sets a handler.

## Logger convention

Define one logger at module scope:

```python
import logging

_LOGGER = logging.getLogger(__name__)
```

Most modules follow that form, including `src/fleet_rlm/engine/turn.py`,
`src/fleet_rlm/engine/programs.py`, `src/fleet_rlm/sandbox/manager.py`, and
`src/fleet_rlm/sandbox/interpreter.py`. Two modules use a stable explicit name
instead of `__name__`: `src/fleet_rlm/api/deps.py` uses `fleet_rlm.api` and
`src/fleet_rlm/session.py` uses `fleet_rlm.session`. Both forms keep the logger
under the `fleet_rlm` namespace.

Use lazy `%s` formatting rather than f-strings. Ruff selects the `LOG` rule group
in `pyproject.toml`, so logging misuse is a lint failure.

## The no-print rule

Ruff selects `T20` (`flake8-print`) for the whole repository. `print` and `pprint`
are therefore errors in library and server code. The allow-listed exceptions in
`[tool.ruff.lint.per-file-ignores]` are:

- `scripts/**/*.py` for `T201` and `D`
- `src/fleet_rlm/optimize/gepa.py` for `T201`
- `src/fleet_rlm/optimize/dataset.py` for `T201`

The comment beside those entries explains the reason: scripts and the
`fleet optimize` command print operator-facing CLI output. Tests are exempt from
pydocstyle only. They are not exempt from `T20`.

Operator-facing output in the CLI and terminal client goes through
`rich.console.Console`, as in `src/fleet_rlm/cli.py` and `src/fleet_rlm/tui/`.
Do not add `print` to `src/fleet_rlm/` outside the two allow-listed optimizer
files.

## Redaction rules

Redaction applies to activity events, trace payloads, and judge inputs, not to
the logging module automatically. The helpers live in
`src/fleet_rlm/observability.py`:

- `activity_text` replaces labelled credentials and removes non-printable
  characters.
- `activity_preview` bounds JSON-like tool data by depth, collection size, and
  total length, and redacts keys such as `password`, `token`, `authorization`,
  `reasoning`, and `thought`.
- `trace_value` and `sanitize_trace_span` apply the same bounds to captured
  MLflow span inputs and outputs.

These are best-effort filters. The docstring of `activity_preview` states plainly
that it is not a DLP boundary and cannot detect unlabelled secrets in free text.

For logs, the safer rule is structural: log identifiers, counts, outcomes, and
exception class names, never free text from a user, model, or workspace file.
That is what the current call sites do. For example, `src/fleet_rlm/engine/turn.py`
logs the Turn ID, Session ID, and exception type, not the task or the answer.

## How to add a log line

1. Confirm the module already has `_LOGGER = logging.getLogger(__name__)`. Add it
   if not.
2. Choose `WARNING` for a degraded path that still completes, and `ERROR` for a
   failure the operator must act on. `INFO` will not appear under default
   configuration.
3. Log identifiers and exception types only:

   ```python
   _LOGGER.warning("Learned note was not written to the shared mount (%s)", type(exc).__name__)
   ```

4. Run `uv run ruff check src/fleet_rlm/<module>.py` to catch `LOG` and `T20`
   violations.
5. If the log line marks a new failure mode, add or extend a focused test that
   exercises that path. Do not assert on exact log text unless the test already
   uses `caplog`.

## What logs deliberately exclude

- Task text, answers, learned notes, and conversation history.
- Model prompts, completions, reasoning, and tool payloads.
- Workspace file contents and artifact bytes.
- Credentials, API keys, bearer tokens, and connection strings.
- Full trace payloads. Log records carry trace IDs instead.

The trace and activity channels are where bounded, redacted payload previews
belong. Logging stays small so that a log file is not a second copy of sensitive
session data.

## Key source files

| File | Role |
| --- | --- |
| `src/fleet_rlm/launcher.py` | Redirects managed process output to `.fleet/logs/` |
| `src/fleet_rlm/engine/turn.py` | Turn failure log and logger convention |
| `src/fleet_rlm/engine/programs.py` | Degraded routing and evidence warnings |
| `src/fleet_rlm/sandbox/manager.py` | Sandbox stop, notes, and cleanup warnings |
| `src/fleet_rlm/sandbox/repl.py` | Transport retry warnings |
| `src/fleet_rlm/skills.py` | Skill sync `INFO` messages |
| `src/fleet_rlm/observability.py` | Redaction helpers used by events and traces |
| `pyproject.toml` | `T20` and `LOG` selection plus per-file ignores |

## Related

- [Monitoring](how-to-monitor)
- [Tracing](how-to-monitor--tracing)
- [Metrics](how-to-monitor--metrics)
- [Security](security)
- [Debugging](how-to-contribute--debugging)
- [Tooling](how-to-contribute--tooling)
