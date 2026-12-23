# MuleNet AI — Explainable Money Mule Detection and Investigation System

A college major project: a fraud/money-mule detection and investigation platform.

**Status: all 13 planned stages complete.** Every analytical stage of this project is implemented
and verified against the real project dataset (PaySim1, 6.36M rows — see
[docs/dataset.md](docs/dataset.md), [docs/features.md](docs/features.md),
[docs/model_training.md](docs/model_training.md), [docs/prediction.md](docs/prediction.md),
[docs/shap_explainability.md](docs/shap_explainability.md),
[docs/network_analysis.md](docs/network_analysis.md),
[docs/pattern_detection.md](docs/pattern_detection.md), [docs/streaming.md](docs/streaming.md),
[docs/investigator.md](docs/investigator.md), [docs/report_generation.md](docs/report_generation.md),
[docs/integration_verification.md](docs/integration_verification.md),
[docs/network_pattern_validation.md](docs/network_pattern_validation.md)). Stage 13 re-ran the entire
pipeline end to end through the live server against the real dataset, in exactly the order
Prompt.txt specifies, and found (and fixed) one real bug in the investigator's evidence wording —
see that doc for the honest account, including an LLM call that genuinely timed out and correctly
fell back rather than failing. Nothing in this codebase fabricates results; every number the UI
shows — including every number in the downloadable PDF report — is computed from whatever CSV you
actually upload. **The streaming feature is explicitly simulated replay of the held-out test
split — it is never described as, and must never be presented as, a live banking feed** (see
[docs/streaming.md](docs/streaming.md)). **Read [docs/model_training.md](docs/model_training.md) and
[docs/prediction.md](docs/prediction.md) before citing the near-perfect scores anywhere** —
they're real, but they reflect a documented artifact of PaySim's synthetic fraud generation, not
a production-ready fraud-catch rate. **Read [docs/network_analysis.md](docs/network_analysis.md),
[docs/pattern_detection.md](docs/pattern_detection.md), and
[docs/network_pattern_validation.md](docs/network_pattern_validation.md) before making claims
about cycle/smurfing/shell-chain detection.** The detectors were validated against a real
ground-truth file (80 known scenarios) on a purpose-built synthetic dataset and reached **100%
recall on all four pattern types** (cycles, smurfing, shell chains, fraud rings) — so the
algorithms themselves are confirmed correct, not just "real and tested" in the abstract. On the
actual real PaySim dataset used elsewhere in this README, they still find zero fraud-linked
cycles/smurfing/chains — an honestly-reported negative result tied to *this specific dataset's*
structure (too few dual-role accounts), not a detector limitation. Candidate fraud-ring detection
(via predicted, not ground-truth, suspicion) is the pattern type that actually surfaces real
findings on the real dataset.

## Architecture

```
React/Vite (TypeScript) frontend  --HTTP/REST-->  FastAPI backend  -->  pandas / SQLite
```

- `frontend/` — React + Vite + TypeScript investigator UI
- `backend/` — FastAPI app: REST API, dataset upload/inspection, SQLite metadata store
- `data/uploads/` — raw uploaded CSVs
- `data/processed/` — cleaned/encoded datasets (Parquet), one per uploaded dataset ID
- `docs/dataset.md` — Stage 2 dataset inspection findings for the project's chosen dataset
- `docs/features.md` — Stage 4 engineered features and why each one is justified
- `docs/model_training.md` — Stage 5 split methodology, results, the investigation into why
  Random Forest scores so high (read before citing those numbers anywhere), and a real ablation
  experiment (Model A vs. a version excluding the near-deterministic artifacts) testing that
  investigation directly rather than leaving it as an untested claim
- `docs/prediction.md` — Stage 6 suspicion-score methodology (weight/threshold chosen by
  measurement, not hardcoded), results, and account-level aggregation
- `docs/shap_explainability.md` — Stage 7 SHAP methodology, results, and a real index-alignment
  bug caught and fixed before it could silently explain the wrong transactions
- `docs/network_analysis.md` — Stage 8 graph scope/methodology and results, including honest
  negative findings (cycles, fraud-linked shell chains) predicted back in Stage 2, and the
  opt-in `scope=full_dataset` mode added in the network/pattern-detection overhaul
- `docs/pattern_detection.md` — Stage 9: a configurable sliding-time-window smurfing detector, a
  candidate-fraud-ring detector (predicted-suspicion based, explicitly not confirmed), and why
  fraud rings (not smurfing/cycles/chains) is the pattern type that actually finds something on
  the real dataset
- `docs/network_pattern_validation.md` — the network/pattern-detection overhaul: real root causes
  found for the "0 cycles / 0 smurfing" real-dataset result (a test-split-only graph structurally
  cannot see cross-split patterns; an exact-same-hour smurfing gate; a hardcoded 3-node shell-chain
  window), the fixes, two real bugs caught during live validation (truncation crowding out real
  hits, smurfing reporting an incomplete sender group), and the real ground-truth validation
  numbers (100% recall on all four pattern types)
- `docs/streaming.md` — Stage 10 simulated-streaming architecture and a verified cross-check
  proving live per-transaction inference reproduces Stage 6's batch results exactly
- `docs/investigator.md` — Stage 11 evidence-grounded AI Investigator: rule-based core + optional
  local LLM, three real timeout/retry bugs found and fixed while getting it working end-to-end
- `docs/report_generation.md` — Stage 12 forensic PDF report: assembles Stages 2-9's real cached
  results (no new analysis), plus a real font-encoding bug caught by extracting actual PDF text
- `docs/integration_verification.md` — Stage 13: an automated test chaining every API stage
  end-to-end, plus a fresh live re-run of the entire pipeline against the real 6.36M-row dataset
  through the running server, and a real evidence-wording bug this process found and fixed
- `models/` — trained model artifacts (`*.joblib`), one Random Forest + one Isolation Forest per
  dataset ID
- `outputs/reports/` — generated forensic PDF reports, one per dataset ID
- `outputs/charts/` — PNG charts embedded in those reports (risk distribution, feature
  importance, confusion matrix)
- `database/` — SQLite database file (`mulenet.db`)

## Running locally

### Backend

```
cd backend
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

The API will be at `http://localhost:8000`. Interactive docs at `http://localhost:8000/docs`.

Copy `backend/.env.example` to `backend/.env` if you want to override defaults (CORS origin,
upload directory).

### Backend tests

```
cd backend
pip install -r requirements-dev.txt
pytest -v
```

### Frontend

```
cd frontend
npm install
npm run dev
```

### Optional: AI Investigator's local LLM (Stage 11)

The investigator works fully without this (rule-based, evidence-only answers). To also get
LLM-phrased answers:

```
winget install Ollama.Ollama      # or download from ollama.com
ollama pull qwen3:4b
ollama serve                       # if it isn't already running as a background service
```

No API key or `.env` changes needed — the defaults in `backend/.env.example` already point at
`http://localhost:11434`. Expect real answers to take up to ~1–3 minutes on CPU-only hardware
(measured; see [docs/investigator.md](docs/investigator.md)) — a GPU or a smaller/quantized model
would be faster, but weren't required to get this working correctly.

The app will be at `http://localhost:5173`. It expects the backend at the URL configured in
`frontend/.env` (`VITE_API_URL`, defaults to `http://localhost:8000`).

## What works right now

- `GET /health` — backend liveness check
- `POST /datasets/upload` — accepts a `.csv` file, stores it under `data/uploads/`, and returns a
  real structural summary: row/column counts, per-column dtypes, missing-value counts, duplicate
  row count, and a heuristic best-guess at which columns look like amount/timestamp/sender/
  receiver/fraud-label columns (a guess to review, not a guarantee)
- `GET /datasets` — lists previously uploaded datasets (metadata persisted in SQLite)
- `GET /datasets/{id}` — re-inspects a previously uploaded dataset
- `POST /analyses/preprocess/{id}` — cleans (drops exact duplicates + missing-value rows),
  one-hot encodes the `type` column, and writes a Parquet file to `data/processed/`; returns a
  real report of what changed. Verified end-to-end against the full 6.36M-row PaySim dataset
  (~35s, 470MB CSV → 258MB Parquet, all 8,213 real fraud rows preserved)
- `GET /analyses/preprocess/{id}` — retrieves the cached report without rerunning
- `POST /analyses/features/{id}` — requires preprocessing to have run first (returns 400
  otherwise); computes 9 justified features (temporal, balance-reconciliation, drain-detection,
  and leakage-free prior-transaction/fan-in behavioral features), writes Parquet to
  `data/processed/`. Verified end-to-end against the full 6.36M-row dataset (~60s) with every
  output cross-checked against independently-computed Stage 2 numbers — see
  [docs/features.md](docs/features.md) for the full verification table
- `GET /analyses/features/{id}` — retrieves the cached report without rerunning
- `POST /analyses/train/{id}` — requires feature engineering to have run first (returns 400
  otherwise); chronologically splits by `step` (70/15/15, boundaries snapped to whole step
  values, zero overlap verified), trains Random Forest (`class_weight="balanced_subsample"`) and
  Isolation Forest (contamination = measured train fraud rate), evaluates both on held-out
  val/test, persists models to `models/*.joblib`. Verified end-to-end on the full dataset (~13
  min) — see [docs/model_training.md](docs/model_training.md) for full results and the leakage
  investigation behind the near-perfect Random Forest scores
- `GET /analyses/train/{id}` — retrieves the cached report without rerunning
- `POST /analyses/predict/{id}` — requires training to have run first (returns 400 otherwise);
  scores the held-out test split with a 0–100 risk score combining both models
  (`(1-w)×RF_probability + w×normalized_IF_score`), where the IF weight `w` and the
  suspicious-transaction threshold are each chosen by sweeping candidates on validation (not
  hardcoded), aggregates to top suspicious accounts, writes per-transaction scores to
  `data/processed/*_predictions.parquet`. Verified end-to-end (~1m37s) with an internal
  consistency cross-check against Stage 5 — see [docs/prediction.md](docs/prediction.md)
- `GET /analyses/predict/{id}` — retrieves the cached report without rerunning
- `POST /analyses/explain/{id}` — requires prediction to have run first (returns 400 otherwise);
  uses `shap.TreeExplainer` for exact Shapley values on the Random Forest — global feature
  importance on a documented 2,000-row sample, plus real per-transaction explanations for the
  top 15 highest-risk transactions (which features pushed each one toward/away from fraud, with
  signed values). Verified end-to-end (~20s); SHAP's additivity property
  (base_value + Σshap_values == predicted probability) checked directly against this model to
  1e-12 precision — see [docs/shap_explainability.md](docs/shap_explainability.md) for full
  results and a real index-alignment bug this stage caught and fixed
- `GET /analyses/explain/{id}` — retrieves the cached report without rerunning
- `POST /analyses/network/{id}?scope=default|full_dataset&transaction_types=...&max_cycles=N&max_shell_chains=N` —
  requires prediction to have run first (returns 400 otherwise); builds a NetworkX directed graph
  from the requested scope's transactions (default: test split, TRANSFER/CASH_OUT — 669,091 nodes,
  390,523 edges), runs real cycle detection (enriched with real transaction rows, fraud amount,
  time span), multi-hop shell-chain detection (walks each chain to its real maximal extent, not a
  fixed 3-node window), fan-in detection, suspicious-cluster detection, and BFS money-flow tracing;
  persists the graph per-scope for reuse. Verified end-to-end (~26s default scope) — found 0 cycles
  and 32 fraud-unlinked shell chains (corrected from a previously-documented 20 — see
  [docs/network_pattern_validation.md](docs/network_pattern_validation.md) for the truncation bug
  this corrected), and 10 real suspicious clusters with actual fraud concentration. The opt-in
  `scope=full_dataset` scores every chronological split on-the-fly (via Stage 6's already-fitted
  models, no retraining) specifically to catch patterns whose legs span train/val/test — validated
  with 100% cycle/shell-chain/fraud-ring recall against a real ground-truth file on a synthetic
  dataset — see [docs/network_analysis.md](docs/network_analysis.md) and
  [docs/network_pattern_validation.md](docs/network_pattern_validation.md)
- `GET /analyses/network/{id}?scope=...` — retrieves the cached report for that scope without rerunning
- `GET /analyses/network/{id}/trace/{account_id}?scope=...` — on-demand money-flow trace (upstream +
  downstream, 3 hops) for any account, reusing the persisted graph — no rebuild per call
- `POST /analyses/patterns/{id}?scope=...&min_senders=N&time_window_steps=N&fraud_ring_top_n=N` —
  requires network analysis to have run first (returns 400 otherwise); reuses Stage 8's
  cycles/shell-chains as-is, adds a configurable sliding-time-window smurfing detector (default
  `time_window_steps=0` reproduces the original same-hour behavior unchanged; widen it to catch
  coordination spread across more time — a real limitation the original fixed same-hour-only
  detector had, see [docs/network_pattern_validation.md](docs/network_pattern_validation.md)),
  distributed-smurfing grouping, and a candidate-fraud-ring detector based on Stage 6's
  *predicted* suspicion (not ground truth — explicitly labeled "candidate", upgraded to
  "ground-truth validated" only when a ground-truth file is attached and genuinely matches), plus
  a per-account pattern-membership summary. When attached via
  `POST /datasets/{id}/ground-truth`, also returns a real TP/FP/FN/precision/recall/F1 table per
  pattern type. Verified end-to-end (~7s default scope on the real dataset) — found 20 smurfing
  hits and 32 shell chains with zero fraud involvement in either, but 10 real candidate fraud rings
  with up to 100% of member accounts independently flagged suspicious. Separately validated against
  a real ground-truth file (80 known scenarios) on a synthetic dataset:
  **100% recall on all four pattern types** — see
  [docs/pattern_detection.md](docs/pattern_detection.md) and
  [docs/network_pattern_validation.md](docs/network_pattern_validation.md)
- `GET /analyses/patterns/{id}` — retrieves the cached report without rerunning
- `GET /analyses/patterns/{id}/account-risk` — composite ML + network risk ranking per account
  (documented, overridable weights: 0.6 ML / 0.4 network), with full context (cycle/smurfing/
  shell-chain/fraud-ring participation, network degree, unique senders/receivers) — feeds the
  forensic report's suspicious-accounts table too
- `POST /datasets/{id}/ground-truth`, `GET /datasets/{id}/ground-truth` — attach/retrieve a
  ground-truth scenario CSV for a dataset, used only for evaluating cycle/smurfing/shell-chain/
  fraud-ring detection — never merged into any ML training feature (enforced by a regression test)
- `POST /analyses/train/{id}/ablation`, `GET /analyses/train/{id}/ablation` — trains a separate
  Model B excluding the near-deterministic PaySim artifacts documented in
  [docs/model_training.md](docs/model_training.md), compares it against the primary Model A
  without touching the primary training run any other stage depends on — demonstrates whether the
  model leans on those specific artifacts or learns broader fraud behavior
- `POST /stream/{id}/start?speed=N`, `/pause`, `/resume`, `/stop`, `GET /stream/{id}/status` —
  requires training + prediction to have run first (returns 400 otherwise); replays the test
  split at N transactions/sec (1–500, default 20) with real per-transaction model inference (not
  precomputed lookups), in-memory state per dataset. Verified end-to-end against the real
  918,617-row test split: start/pause/resume/stop all behave correctly (pause genuinely freezes
  position, confirmed via two status polls), and the first streamed transaction's live-computed
  risk score matched Stage 6's precomputed batch value exactly — see
  [docs/streaming.md](docs/streaming.md)
- `POST /investigator/{id}/ask` — requires prediction to have run first (returns 400 otherwise);
  body `{question, account_id?}`. Assembles real evidence for the account from Stages 6/8/9
  (transactions, risk scores, pattern membership, network connections — any stage not yet run is
  reported as such, never faked), always returns a rule-based answer built directly from that
  evidence, and — if a local Ollama server with Qwen3-4B is reachable — an LLM-phrased answer
  grounded in the same evidence, explicitly instructed not to state anything beyond it. If the
  LLM is unavailable, the reason is reported honestly and the rule-based answer is used; the
  system never breaks or fakes an answer. Verified end-to-end against the real dataset, including
  the live LLM path succeeding (~160s on CPU-only local inference) with an answer that directly
  cited the real evidence fields it was given — see [docs/investigator.md](docs/investigator.md)
  for that answer and three real timeout/retry bugs found and fixed while getting it working
- `GET /investigator/{id}/suggested-accounts` — real top-suspicious-accounts list (reuses Stage
  6's already-computed ranking)
- `POST /reports/{id}/generate` — requires Stages 3-6 to have run (returns 400 listing exactly
  which are missing); assembles a downloadable PDF forensic report entirely from Stages 2-9's
  real cached results (no new analysis) — dataset info, preprocessing/feature summary, model
  evaluation (with the Stage 5 caveat reproduced in the PDF itself, not just linked), risk
  scoring + top suspicious accounts, SHAP importances, network/pattern findings (including the
  honest "0 fraud-linked" check), and a closing conclusions paragraph. SHAP/network/pattern
  sections are included only if those stages were actually run; otherwise the PDF says so
  explicitly. Verified end-to-end against the full dataset (~35s, 99KB PDF, 4 pages) — the actual
  PDF text was extracted with `pypdf` and checked against every upstream stage's real numbers.
  Caught and fixed a real font-encoding bug this way (em dashes/multiplication signs were
  rendering as mojibake) — see [docs/report_generation.md](docs/report_generation.md)
- `GET /reports/{id}` — cached report metadata; `GET /reports/{id}/download` — serves the PDF
- Stage 13 integration verification: `backend/tests/test_integration_e2e.py` chains all 11 API
  calls above through a single `dataset_id` and cross-checks that data actually threads correctly
  between stages (not just that each call returns 200), and the same chain was separately re-run
  live against the real 6.36M-row dataset through the running server — see
  [docs/integration_verification.md](docs/integration_verification.md)
- Frontend: Dashboard (lists uploaded datasets or shows an empty state), Dataset Upload page
  (upload a CSV, see its real inspected structure, then run preprocessing, feature engineering,
  training, prediction, SHAP explanation, network analysis, and pattern detection in sequence,
  each with a real results panel, plus an on-demand account trace search box), Simulated Streaming
  page (dataset + speed selector, Start/Pause/Resume/Stop, live progress and transaction log), AI
  Investigator page (dataset + account + question, shows both the LLM and rule-based answers plus
  the underlying evidence), Reports page (generate + download the forensic PDF, shows which
  sections were included), sidebar navigation with a live backend-connectivity indicator
- Other sidebar sections (Accounts) are visible but explicitly marked "not implemented yet" — no
  placeholder/fake data is shown anywhere
- Backend: `backend/scripts/inspect_dataset.py` — standalone reproducible dataset-inspection
  script used to produce `docs/dataset.md`

## Not implemented yet (by design)

Nothing — all 13 planned stages are implemented and verified.

## UI consistency gap — fixed

The sidebar's "Transaction Network" and "Account Details" pages were stale placeholder text from
Stage 1 for most of this project (real Stage 8/9 functionality only lived in the Dataset Upload
page's cascading panels). Both are now wired to real pages: `frontend/src/pages/TransactionNetwork.tsx`
(dataset picker + the same real `NetworkPanel`/`PatternsPanel` components used on the Upload page)
and `frontend/src/pages/AccountDetails.tsx` (dataset + account picker, real evidence from the AI
Investigator's evidence layer, plus the composite ML+network risk breakdown from the network/
pattern-detection overhaul). The now-unused `Placeholder.tsx` component was deleted. Verified via
`tsc --noEmit` (clean) and by confirming the underlying API calls return real data
(`GET /analyses/patterns/{id}/account-risk` etc.) — interactive browser click-through was not
performed by the agent (no browser automation tool available in this environment); worth a manual
click-through before considering this fully verified end-to-end.

## Known environment quirks (Windows + OneDrive-synced project folder)

- `uvicorn --reload` has been unreliable in this project folder because it lives under OneDrive,
  whose sync client can interfere with file-watchers. **After changing backend code, stop the
  server (Ctrl+C) and restart it manually** rather than trusting auto-reload.
- If `uvicorn` ever fails to start with "only one usage of each socket address... permitted" on
  Windows, an old process is still holding the port. Find and stop it before restarting:
  `Get-NetTCPConnection -LocalPort 8000 | Select OwningProcess`, then
  `Stop-Process -Id <pid> -Force` (check `Get-CimInstance Win32_Process` too, in case the
  listener is an orphaned child process rather than the process you originally started).
