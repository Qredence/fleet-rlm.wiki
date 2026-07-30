# Live verification

Live verification is the opt-in, credentialed lane that proves the Daytona runtime against real infrastructure. Credentialed promotion requires a passing verification receipt tied to the exact candidate commit SHA.

## Doctor probe

`uv run fleet doctor daytona` (`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/src/fleet_rlm/daytona/diagnostics.py`) runs a disposable probe of the provider, database, Volume mount, and interpreter. It is the first diagnostic step before investigating a failing Turn. It creates and tears down its own Sandbox and does not touch Session data.

## MVP proof receipt

`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/scripts/live_daytona_verify.py` is the end-to-end MVP proof. It runs only with explicit `FLEET_LIVE=1`, loads the repo `.env` through python-dotenv with `override=False` (so existing shell exports win), and produces a bounded JSON receipt describing what was verified. Credentials stay on the host and are never sent into Sandboxes. The receipt is the artifact a promotion decision cites, and it must be produced from the exact candidate SHA being promoted.

## Live test lane

`tests/live/backend/` holds the credentialed backend tests. They are excluded from the default `make check` lane, which masks local live credentials and installs a private deterministic composition instead. The live lane runs only when `FLEET_LIVE=1` is set explicitly, keeping accidental credential use out of ordinary development and CI.

## Benchmarks

`/Volumes/SSD-T7/qredence-environnement/fleet-rlm/scripts/benchmarks/run_official_oolong.py` (driven by `make benchmark-oolong`) runs the official Oolong benchmark against a Daytona benchmark profile (`daytona-bench` or `daytona-bench-40`). The workflow `.github/workflows/live-benchmark.yml` runs it in CI on demand.

## Promotion gate

A change is promotable to a credentialed environment only when the live proof receipt passes for the exact candidate SHA. A receipt from an older or neighboring commit does not count; re-run `scripts/live_daytona_verify.py` after any change that touches runtime, persistence, or provider code.

## Related pages

- [How to contribute: testing](how-to-contribute--testing)
- [Glossary](overview--glossary)
- [Profiles and policy](features--profiles-and-policy)
