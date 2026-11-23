# How to contribute

Fleet-RLM changes usually touch the FastAPI backend, the React workspace, or the contract between them. Start with [Getting started](overview--getting-started) to set up development, then use the guides below to choose the right checks.

| Guide | Use it to |
| --- | --- |
| [Development workflow](how-to-contribute--development-workflow) | Run the two services, scope a change, and prepare a pull request. |
| [Patterns and conventions](how-to-contribute--patterns-and-conventions) | Keep module boundaries, database ownership, and the UI stream contract intact. |
| [Testing](how-to-contribute--testing) | Separate offline checks, real Postgres integration, and live-provider evidence. |
| [Debugging](how-to-contribute--debugging) | Isolate startup, Turn admission, Daytona, streaming, and tracing failures. |
| [Tooling](how-to-contribute--tooling) | Find the commands, config files, and lockfiles used locally and in CI. |
| [Deployment](deployment) | Understand CircleCI, PyPI release validation, and what a web host must supply. |

Use `GLOSSARY.md` for domain terms and `AGENTS.md` for engineering guardrails. The review checklist lives in `.github/PULL_REQUEST_TEMPLATE.md`.
