# Patterns and conventions

Keep service boundaries explicit: API code handles HTTP, the agent emits domain events, the interpreter calls Daytona, and the frontend consumes the standard stream. `AGENTS.md` and `backend/pyproject.toml` describe and enforce the backend dependency rules.

| Area | Rule |
| --- | --- |
| HTTP | Use FastAPI `EventSourceResponse` and `ServerSentEvent` for chat. Use short-lived database sessions rather than keeping a `Depends(get_db)` session open through SSE. |
| Persistence | Coordinate Turn ownership in Postgres. Keep runtime connections pooled with `prepare_threshold=None` and Alembic on a direct URL with `NullPool`. |
| DSPy | Keep decision signatures using `Noul`, `Choice`, or `Score` in standalone predictors. Do not use `history`, `repl_entry`, `variables_info`, or `iteration` as custom Signature fields. |
| Daytona | Put every SDK call and Sandbox file helper in `backend/src/fleet_rlm/interpreter.py`. Do not forward host database or model credentials into Sandbox variables. |
| Browser | Use `useChat` and `DefaultChatTransport`; do not add another SSE protocol or a backend-for-frontend. Share UI primitives under `frontend/src/components/ui/`. |
| Settings | Accept only allowlisted Deployment Settings in the PATCH payload. Keep credentials, endpoints, snapshot selection, and worker limits in the environment. |

For model or gate experiments, follow the [Optimization](systems--optimization) isolation rules. For changes across boundaries, see [Testing](how-to-contribute--testing) and check both the backend contract and the browser caller.
