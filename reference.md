# Reference

Active contributors: Zachary Bensalem

Reference material for operating and extending Fleet RLM Lite. These pages describe the current source, not historical or planned behavior.

| Page | Description |
| --- | --- |
| [Configuration](reference--configuration) | `FleetSettings`, the schema 4 TOML file, precedence, credentials, and every supported `FLEET_*` environment variable. |
| [Data models](reference--data-models) | Pydantic API schemas, store records, and the value types exchanged between the API, engine, and terminal client. |
| [Dependencies](reference--dependencies) | Runtime and development dependencies pinned by `pyproject.toml` and `uv.lock`, with the role each plays. |
| [CLI reference](reference--cli) | `fleet` modes and flags, `--mlflow` selection rules, and the slash-command table for the terminal client. |

For a first run see [Getting started](overview--getting-started). Deployment and security boundaries are covered by [Deployment](deployment) and [Security](security). Runtime internals live under [Systems](systems) and [Features](features).
