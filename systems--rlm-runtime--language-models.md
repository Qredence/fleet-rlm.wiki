# Language models

`src/fleet_rlm/rlm/lm_factory.py` and `src/fleet_rlm/rlm/model_bundle.py` build the root and sub `dspy.LM` roles from resolved TOML policy, define capability tiers for the Databricks AI Gateway, and `src/fleet_rlm/rlm/provider_probe.py` verifies the configured root LM against the native RLM protocol at startup. `src/fleet_rlm/rlm/sanitize.py` is the public safety boundary for all errors and declared outputs. litellm is never imported directly; everything goes through stock `dspy.LM`.

## Purpose

Provider knowledge stays flat and explicit: profile name, wire-protocol provider type, base endpoint, API key. Model ids are LiteLLM-style `provider/model` strings because that is what `dspy.LM` accepts; `normalize_model_id` adds the `openai/` prefix for bare ids on OpenAI-compatible bases. Secrets resolve only from environment variables explicitly referenced by the selected profile.

## Key abstractions

| Abstraction | File | Contract |
|---|---|---|
| `build_lm` | `src/fleet_rlm/rlm/lm_factory.py` | Constructs `dspy.LM` with `api_key`, `api_base`, `max_tokens`, `temperature`, `reasoning_effort` (with `allowed_openai_params`), `cache`, `num_retries` |
| `normalize_model_id` / `sanitize_base_url` | `src/fleet_rlm/rlm/lm_factory.py` | Enforce `provider/model` form; accept only http(s) bases, strip quotes/comments/trailing slashes |
| `resolve_role_api_key` / `has_llm_credentials` | `src/fleet_rlm/rlm/lm_factory.py` | Resolve secrets strictly from the role's `api_key_env` (process env first, then `.env` values) |
| `build_model_bundle` | `src/fleet_rlm/rlm/lm_factory.py` | Build required root and sub roles; missing key raises `RuntimeError` naming the env var |
| `RLMModelBundle` | `src/fleet_rlm/rlm/model_bundle.py` | Frozen root/sub (+optional utility) LMs; `RLMModelBundleError` when either required role is missing |
| `LMTier` | `src/fleet_rlm/rlm/lm_factory.py` | `FRONTIER` (offline GEPA only, never live Turns), `WORKER` (live root), `FAST` (sub-model analysis) |
| `build_lm_for_tier` | `src/fleet_rlm/rlm/lm_factory.py` | Route a tier preference through the Databricks AI Gateway at `{workspace}/ai-gateway/openai/v1` |
| `probe_root_lm` / `probe_configured_root_lm` | `src/fleet_rlm/rlm/provider_probe.py` | Startup compatibility probe raising `RLMProviderContractError` on failure |
| `sanitize_public_error` / `sanitize_public_text` / `validate_declared_public_value` | `src/fleet_rlm/rlm/sanitize.py` | Redact credentials from public text; fail closed on declared outputs containing private material |

## How it works

The provider probe runs one bounded recursive RLM entirely in process (`DaytonaCodeInterpreter` with `InProcessInterpreterBackend`, a 120-second deadline, 4 iterations, 4 LLM calls). The prompt demands a marker assignment, one `rlm_query` delegation, and a typed `SUBMIT` across at least three REPL iterations. It raises `RLMProviderContractError` when the root LM returns unparseable actions (`AdapterParseError`), completes fewer than three steps, never reaches typed SUBMIT output, or never exercises the recursive child tool. The deliberate use of the in-process backend means the probe tests the provider/DSPy protocol without creating a Daytona Sandbox; `fleet doctor daytona` separately verifies the stateful provider interpreter and mount. Provider payloads are never retained; `RLMProviderProbeResult` carries only `iterations` and `termination_mode`.

Sanitization works in two directions:

- **Public text** (`sanitize_public_error`, `sanitize_public_text`, `sanitize_public_value`): regex redaction of credentials, bearer tokens, provider key shapes, DSNs, host paths, stack dumps, and prompt dumps; stack-like text collapses to "Turn failed"; lengths capped (240 chars for errors). Typed exceptions with `public_message` and `status` pass through unchanged.
- **Declared outputs** (`validate_declared_public_value`): never rewritten. Concrete disclosure shapes (secret assignments, bearer credentials, provider tokens, connection strings, private paths outside `/home/daytona/fleet`, stack dumps, system-prompt dumps) fail the Turn closed. Placeholders like `your-api-key` or `$ENV_VAR` remain valid.

`truncate_public_text` bounds semantic product text without rewriting; `truncate_head_tail` bounds large interpreter output with an omission marker mirroring DSPy `REPLHistory` semantics, deliberately un-redacted so the code-repair loop keeps full semantics.

## Integration points

- `composition/` calls `build_model_bundle` from the resolved `Settings` profile and `probe_configured_root_lm` at startup.
- Provider interfaces are named by wire protocol (`openai_responses`, `openai_chat_completion`, `anthropic_messages`) in profile policy; `resolve_role_api_key` only reads variables the profile references.
- Error sanitization feeds `RunFailed` messages in `src/fleet_rlm/rlm/events.py` and Turn failure settlement in the lifecycle layer.
- MLflow tracing in `_RLMTraceCallback` reuses the `sanitize_public_text` preview path so engineering traces never hold prompt bodies.

## Entry points for modification

- New providers: add a wire-protocol profile in `config/fleet.toml` policy; no code change needed unless `normalize_model_id` inference must change.
- Tier catalog: edit `_TIER_MODELS` in `src/fleet_rlm/rlm/lm_factory.py`; keep `FRONTIER` out of live Turn paths.
- New redaction shapes: extend the public-text regexes for redaction, or the `_DECLARED_*` validators for fail-closed rejection; the two sets are intentionally separate.

Related: [RLM runtime](systems--rlm-runtime), [DSPy contract](systems--rlm-runtime--dspy-contract), [Events and tools](systems--rlm-runtime--events-and-tools).
