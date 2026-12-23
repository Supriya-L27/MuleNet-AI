# Stage 7 — SHAP Explainability

Computed via `POST /analyses/explain/{dataset_id}` against the real trained Random Forest.
Runtime: ~20s. Uses `shap.TreeExplainer`, which computes **exact** Shapley values for tree
ensembles (no sampling/approximation error, unlike KernelExplainer).

## Correctness, verified directly (not assumed)

SHAP's core guarantee is additivity: `base_value + sum(shap_values) == model's predicted
probability`. This was checked directly against this project's actual trained model before
building anything on top of it — for a test sample, the reconstructed probability matched
`predict_proba` to within `1e-12` (floating-point noise). This same property is asserted in
`backend/tests/test_shap_analysis.py`.

## Scope: sampling is documented, not hidden

`TreeExplainer` was timed directly on this model: **~10ms per row** (200 trees × 20 features).
Across the full 918,617-row test set that would take roughly 2.5 hours, so:

- **Global feature importance** is computed on a random sample of **2,000** test rows
  (`random_state=42`, reproducible) — standard SHAP practice for large datasets, same thing
  SHAP's own summary plots do internally. Not the full set, and that's stated plainly in the API
  response (`global_importance_sample_size`) and the UI, not silently implied to be exhaustive.
- **Per-transaction explanations** are computed for the top 15 transactions by risk score
  (Stage 6 output) — fast and exact, no sampling involved for those specific rows.

## Isolation Forest is intentionally not explained

Stage 6 found Isolation Forest contributes **zero weight** to the final combined risk score on
this dataset (see [prediction.md](prediction.md)). Generating SHAP explanations for a model
whose output isn't actually used in the final decision would misrepresent what's driving the
system's real behavior — so it's left out here rather than produced for completeness.

## A real bug caught before this ran on real data

Building this stage required cross-referencing Stage 6's predictions back to Stage 4's full
feature set (SHAP needs all 20 model features, not just the handful Stage 6 persists). That
surfaced a real bug: Stage 6 had been saving `predictions.parquet` with `index=False`, discarding
the row positions needed to look transactions back up correctly. Left unfixed, this stage would
have silently explained the *wrong* rows (early train-split transactions instead of the actual
top-suspicious test ones) while still returning HTTP 200 — a bug that produces no error, only
quietly wrong output. Fixed by preserving the index on save, re-ran Stage 6 to regenerate the
file, and added a test (`test_shap_api.py`) that cross-checks explained transactions' risk scores
against the real predictions file to catch this exact bug class if it recurs.

## Results

### Global feature importance (mean |SHAP value|, 2,000-row sample)

| Rank | Feature | Mean \|SHAP\| |
|---|---|---|
| 1 | `balance_error_orig` | 0.1975 |
| 2 | `amount_to_orig_balance_ratio` | 0.1068 |
| 3 | `orig_balance_drained_to_zero` | 0.1021 |
| 4 | `newbalanceOrig` | 0.0566 |
| 5 | `oldbalanceOrg` | 0.0369 |
| 6 | `type_PAYMENT` | 0.0266 |
| 7 | `amount` | 0.0140 |
| 8 | `type_TRANSFER` | 0.0096 |
| ... | (12 more, see API response) | |
| 19 | `account_seen_as_both_orig_and_dest_before` | 0.0000 |
| 20 | `orig_prior_txn_count` | 0.0000 |

**This independently confirms Stage 5's finding through a completely different method.**
Stage 5's Gini-based feature importances and the direct correlation check
(`amount_to_orig_balance_ratio == 1.0` in 97.6% of fraud rows) both pointed at the same three
balance-related features. SHAP — a fundamentally different technique, grounded in cooperative
game theory rather than tree-split statistics — ranks the *same* three features at the top. Three
independent methods agreeing is real, converging evidence for the [model_training.md](model_training.md)
conclusion: PaySim's fraud-injection script leaves a near-deterministic signature in these
specific fields, and it's genuinely what the model is keying on — not an artifact of one
particular importance metric.

The two weakest features (`account_seen_as_both_orig_and_dest_before`, `orig_prior_txn_count`,
both ≈0.0000) match Stage 2/4's documented limitation that this dataset barely supports
sender-side behavioral or multi-role-account features.

### Example explained transaction (real, from the actual test data)

```
step=391  C2086071347 -> C402578336  amount=172,362.84  true label: fraud  risk_score=100.0
predicted probability: 100.00%  (base rate: 50.00%)

  balance_error_orig            = 0.00        +0.1698  (toward fraud)
  amount_to_orig_balance_ratio  = 1.00        +0.1267  (toward fraud)
  orig_balance_drained_to_zero  = 1.00        +0.0926  (toward fraud)
  newbalanceOrig                = 0.00        +0.0434  (toward fraud)
  oldbalanceOrg                 = 172,362.84  +0.0300  (toward fraud)
  hour_of_day                   = 7.00        +0.0244  (toward fraud)
```

All 15 explained transactions in this run are real fraud rows (`isFraud=1`) with risk_score 100
and every top contribution pushing toward fraud — consistent with [prediction.md](prediction.md)'s
finding that fraud in this dataset is scored with very high confidence.

## Reproducing this

```
POST /analyses/explain/{dataset_id}
```
Requires Stage 6 prediction to have already run (returns 400 otherwise).
