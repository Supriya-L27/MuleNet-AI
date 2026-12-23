# Stage 13 — Final Integration Verification

The last stage of the original 13-stage plan. No new analysis code — this stage verifies that
every prior stage genuinely composes into one working pipeline, on real data, through the actual
running system, exactly as Prompt.txt Section 21 specifies: *dataset upload → preprocessing →
training → evaluation → streaming → prediction → SHAP → NetworkX → pattern detection →
investigator → report.*

Two complementary checks were done, plus one real bug found and fixed along the way.

## 1. Automated integration test (`backend/tests/test_integration_e2e.py`)

A new pytest test, `test_full_pipeline_chain_upload_through_report`, chains all 11 API calls
through a single `dataset_id` on a small structured fixture (same synthetic-fixture convention as
every other API test in this project — real full-dataset verification is check #2 below). It
doesn't just check each call returns 200; it cross-checks that data actually threads correctly
between stages:

- SHAP's explained features are exactly `MODEL_FEATURE_COLUMNS` (Stage 5's real model input list),
  and a superset of Stage 4's 9 engineered features.
- The investigator's `suggested-accounts` endpoint returns *exactly* the same account set as
  Stage 6's `top_suspicious_accounts` — proving it's reading Stage 6's real output, not
  recomputing something separately.
- The final report's `sections_included` includes all 7 sections only because every optional
  stage (SHAP, network, patterns) was actually run first.
- A closing loop re-`GET`s every stage's endpoint on the same `dataset_id` and asserts 200 — no
  stage silently created a second dataset record.

The LLM investigator call is exercised too (both the no-account and specific-account code paths),
with `LLM_DISABLED=1` set via an autouse fixture — the same convention `test_investigator_api.py`
already uses, so the automated suite verifies the graceful-fallback path deterministically and
stays fast on a clean checkout with no Ollama installed. The full backend suite now passes at
**103/103** (was 102 before a bug fix made below added one more test).

## 2. Live full-chain run against the real 6,362,620-row dataset

Not a replay of cached results — every stage was re-invoked through the actual running FastAPI
server (`http://127.0.0.1:8000`) in Prompt.txt's exact order, against dataset
`1ed34dd91eac424cb31107dc0bff4038`, with real wall-clock timings:

| Step | Endpoint | Duration | Result |
|---|---|---|---|
| 1. Preprocessing | `POST /analyses/preprocess` | 34s | 6,362,620 rows in/out, 0 duplicates, 0 missing |
| 2. Feature engineering | `POST /analyses/features` | 55s | 9 engineered features, 24 columns |
| 3. Training | `POST /analyses/train` | 661s (~11 min) | RF test F1 99.98%, RF test recall 99.95% (4,004/4,006 caught) |
| 4. Prediction | `POST /analyses/predict` | 95s | threshold=41, 4,004 suspicious transactions |
| 5. Streaming | `start` / `status` / `stop` | <5s | simulated replay of the 918,617-row test split; live status showed real per-row inference |
| 6. SHAP | `POST /analyses/explain` | 25s | global importances match Stage 3's training feature-importance ranking (`balance_error_orig` top in both) |
| 7. Network | `POST /analyses/network` | 30s | 669,091 nodes, 390,523 edges, 278,568 weakly connected components |
| 8. Patterns | `POST /analyses/patterns` | 6s | 20 smurfing hits, 20 shell chains, 10 fraud rings detected |
| 9. Investigator (suggested) | `GET /investigator/.../suggested-accounts` | <1s | exactly Stage 4's top-25 `top_suspicious_accounts`, confirming the same threading the automated test checks |
| 10. Investigator (ask, live LLM) | `POST /investigator/.../ask` | see below | one timeout, one success — reported honestly, not smoothed over |
| 11. Report generation | `POST /reports/.../generate` | 39s | 99,007-byte, 4-page PDF, all 7 sections |
| 12. Report download | `GET /reports/.../download` | <1s | HTTP 200 |

The Random Forest's near-perfect test metrics are the same PaySim-fraud-injection-determinism
result already investigated and documented in [model_training.md](model_training.md) — reproduced
here as an independent confirmation on a freshly-retrained model, not a new finding. The result
was numerically consistent with the original Stage 5 run (same split boundaries, same feature
importances ranking) which itself confirms training is deterministic given `random_state=42` and
this input, not something that drifts run to run.

### Investigator + live LLM: one timeout, one success — both reported honestly

Two real LLM calls were made against the locally running Ollama/Qwen3-4B model:

1. **Broad "no account" question** ("Which accounts are most suspicious?"), whose evidence payload
   is the top-25 suspicious accounts list. This call **genuinely timed out** after 249 seconds
   against the service's 240s budget (`APITimeoutError: Request timed out`). The system did
   exactly what it's designed to do when the LLM is unavailable: it returned `llm_used: false`,
   `llm_unavailable_reason: "LLM unavailable (APITimeoutError): Request timed out."`, and still
   returned a complete, correct `rule_based_answer` built from the same real evidence. Nothing
   crashed or silently failed.
2. **Specific-account question** ("Why is this account flagged?", account `C1315392572`), whose
   evidence payload is the per-account trimmed evidence (top-3 transactions/neighbors) that Stage
   11 was originally tuned around. This call **succeeded in ~113 seconds**, returning: *"The
   account has one confirmed fraudulent transaction (isFraud: 1) with a risk score of 100.0."* —
   grounded correctly in the real evidence (one transaction, real fraud, risk score 100).

**Real finding, not fabricated either direction:** the 240s timeout budget is workable for the
per-account evidence payload the UI actually sends by default, but not for the much larger
unfiltered top-25-account payload used by the no-account path. This is a genuine payload-size
limit of running a 4B model on local CPU-only inference, not a bug — documented here rather than
silently retried or hidden, consistent with [investigator.md](investigator.md)'s original framing
of the rule-based path as the system's non-optional foundation and the LLM as a genuinely optional
layer on top.

## 3. A real bug found by running the stages in true integration order

Running pattern detection (Stage 9) *before* asking the investigator about a real high-risk
account (`C1315392572`) — something no single-stage test had exercised, because unit/API tests
each set up only what they individually need — surfaced a wording bug in
`backend/app/analysis/investigator.py`:

`get_account_pattern_membership()` returned `None` in two different situations that
`format_evidence_summary()` then reported identically as *"Pattern detection (Stage 9) has not
been run for this dataset"*:

- **Case A (correct to say this):** Stage 9 was never run for this dataset at all — `pattern_summary is None`.
- **Case B (incorrect to say this):** Stage 9 *was* run, but this particular account has zero
  membership in any detected cycle, smurfing hit, shell chain, or fraud ring —
  `summarize_account_patterns()` (Stage 9) only lists accounts with at least one hit, so a
  legitimate "no involvement" account is indistinguishable from "never ran" under the old logic.

Live evidence of Case B, from the run above (pattern detection *had* just been run for this
dataset): the investigator's answer for `C1315392572` said *"Pattern detection (Stage 9) has not
been run for this dataset"* — false, and actively misleading for exactly the kind of "is this
account part of anything?" question the investigator exists to answer honestly.

**Fix:** `get_account_pattern_membership()` now returns an explicit zero-membership dict
(`cycle_count: 0, smurfing_destination: false, shell_chain_membership_count: 0,
fraud_ring_member: false`) when the summary was computed but the account isn't in it, reserving
`None` strictly for "the stage never ran." Verified twice: once via a new regression test
(`test_format_evidence_summary_distinguishes_no_membership_from_stage_not_run` in
`test_investigator.py`), and once live — re-running the exact same request against the restarted
server now correctly returns *"This account was not part of any detected cycle, smurfing hit,
shell chain, or fraud ring."*

## Final state

- Backend test suite: **103/103 passing** (`.venv/Scripts/python.exe -m pytest`), including the
  new Stage 13 integration test and the pattern-membership regression test.
- Live full pipeline, freshly re-run end to end against the real 6,362,620-row dataset, through
  the actual running server, in the exact order Prompt.txt specifies: every stage succeeded, one
  real (non-fatal, correctly-handled) LLM timeout was found and documented, and one real
  correctness bug was found and fixed as a direct result of testing the stages in true
  integration order rather than in isolation.
- Forensic PDF re-verified mojibake-free after the fresh regeneration (`pypdf` text extraction,
  4 pages, 99,007 bytes).

This closes out all 13 stages of the original plan. The one item still explicitly deferred (not a
gap found by this stage, called out separately in earlier sessions) is the stale "Transaction
Network"/"Accounts" sidebar placeholders in `frontend/src/App.tsx` — see README's "Known UI
consistency gap" section.

## Reproducing this

```
# Automated suite
cd backend && .venv/Scripts/python.exe -m pytest

# Live chain (requires the backend server running and a dataset already uploaded)
POST /analyses/preprocess/{dataset_id}
POST /analyses/features/{dataset_id}
POST /analyses/train/{dataset_id}
POST /analyses/predict/{dataset_id}
POST /stream/{dataset_id}/start   (then /status, /stop)
POST /analyses/explain/{dataset_id}
POST /analyses/network/{dataset_id}
POST /analyses/patterns/{dataset_id}
GET  /investigator/{dataset_id}/suggested-accounts
POST /investigator/{dataset_id}/ask
POST /reports/{dataset_id}/generate
GET  /reports/{dataset_id}/download
```
