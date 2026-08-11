# Live Daytona verification
Active contributors: Zachary BENSALEM

Live verification is an explicitly invoked, credentialed proof lane. It is not
the product runtime's health check and it does not promote a candidate by
itself. The selected TOML policy, a clean non-main candidate, approved model
roles, and canonical provider environment names are checked before a live
pytest scenario starts.

## Proof layers

| Layer | Script | Boundary proved |
| --- | --- | --- |
| Phase 1 stream canary | `scripts/live_phase1_stream_verify.py` | Native Turn, Attachment access, single/batched semantic Tools, live reasoning/code evidence, typed submit, terminal ordering, cleanup |
| Phase 2 recursive canary | `scripts/live_phase2_recursive_verify.py` | Dedicated child Sandbox, sibling Volume scope, no Root marker/capability, typed child/root submit, strict cleanup, no grandchild |
| MVP/release proof | `scripts/live_daytona_verify.py` | Full FastAPI/DSPy/Daytona flow, stateful iterations, replacement context, workspace/history durability, Artifact durability, secret audit, cleanup |

All three lanes use `python-dotenv` with `override=False`, so explicit process
exports win. They reject `main`/`master`, require a clean tracked candidate,
load only the profile-declared provider environment names, and omit model
selector variables from child environments. Failure receipts use the closed
categories `precondition_failed`, `proof_failed`, `cleanup_failed`,
`receipt_invalid`, or `interrupted`.

## Receipt boundaries

Receipts are schema-versioned and allowlisted. They may contain candidate SHA
and branch, dependency/lockfile fingerprints, policy identifiers, timestamps,
bounded counts and durations, checksums, boolean assertions, and limited
resource facts. They do not contain prompts, answers, generated code, model
messages, credentials, broker addresses, raw provider errors, filesystem
paths, or unbounded stdout.

The broad MVP verifier runs the attachment/artifact durability lane first. Only
if it passes does it run the FastAPI/DSPy/Daytona lane. It validates the
resulting receipt against the exact candidate SHA, approved Root/Sub model
pair, dependency versions, lockfile checksum, assertion set, and cleanup
facts. Cleanup failure invalidates an otherwise successful run. Release
promotion still needs matching CI, local release, and human evidence.

## Development canaries versus strict optimization proof

The development Daytona egress canary and synthetic GEPA smoke are separate
tools. They produce sanitized development evidence and cannot be converted
into `ValidatedStrictDaytonaProof`. Production GEPA remains blocked until a
stable trusted gateway domain policy, trusted judges, sealed evidence, and an
exact live proof authorize it.

Live verification should therefore be read as evidence of one exact candidate
and policy, not as a general statement that every later source revision or
profile is safe.

## Source map

| Concern | Full path |
| --- | --- |
| Broad MVP verifier | `scripts/live_daytona_verify.py` |
| Phase 1 verifier | `scripts/live_phase1_stream_verify.py` |
| Phase 2 verifier | `scripts/live_phase2_recursive_verify.py` |
| Broad live scenario | `tests/live/backend/test_fleet_rlm_daytona_mvp.py` |
| Durability lane | `tests/live/backend/test_attachment_artifact_durability.py` |
| Phase 1 scenario | `tests/live/backend/test_phase1_daytona_stream.py` |
| Phase 2 scenario | `tests/live/backend/test_phase2_daytona_recursive.py` |
| Receipt/evidence tests | `tests/unit/scripts/` |

See [routing evaluation](features--routing-evaluation), [optimization](systems--optimization),
and [testing strategy](how-to-contribute--testing).
