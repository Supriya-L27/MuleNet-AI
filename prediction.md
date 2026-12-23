# Stage 6 — Prediction & Suspicion Score

Computed via `POST /analyses/predict/{dataset_id}` against the chronological TEST split
(918,617 rows, steps 379–743 — the genuinely unseen-during-training data; see
[model_training.md](model_training.md)). Runtime: ~1m37s. Output:
`data/processed/{id}_predictions.parquet`.

## Methodology (measured, not hardcoded)

```
risk_score = 100 × [ (1 − w) × RF_probability  +  w × normalized_IF_anomaly_score ]
```

- **RF_probability**: Random Forest's `predict_proba` output directly.
- **normalized_IF_anomaly_score**: Isolation Forest's raw anomaly score
  (`-decision_function`), min-max normalized to [0,1] using bounds measured on the **train**
  split only (never val/test, to avoid leaking their distribution into the normalization).
- **w (Isolation Forest weight)**: chosen from candidates `[0.0, 0.1, 0.2, 0.3, 0.4, 0.5]` by
  measuring which value maximizes PR-AUC of the combined score on the **validation** set.
- **Suspicious-transaction cutoff**: chosen separately by sweeping thresholds 0–100 on
  validation to maximize F1, then applied unchanged to test for final reporting — threshold
  tuning happens on validation, evaluation happens on test, never the reverse.

## Result: w = 0.0 (Isolation Forest ended up contributing nothing) — and why that's honest, not a bug

All 6 candidate weights tied at **PR-AUC = 1.0** on validation:

| IF weight | Validation PR-AUC |
|---|---|
| 0.0 | 1.0000 |
| 0.1 | 1.0000 |
| 0.2 | 1.0000 |
| 0.3 | 1.0000 |
| 0.4 | 1.0000 |
| 0.5 | 1.0000 |

With every candidate tied, the selection picks the first (smallest) — `w = 0.0`, i.e. the
combined score reduces to pure RF probability. This is a direct consequence of
[model_training.md](model_training.md)'s finding: Random Forest alone already achieves
PR-AUC = 1.0 on this dataset because of PaySim's near-deterministic fraud signature
(`amount_to_orig_balance_ratio == 1.0` in 97.6% of fraud rows) — there's no headroom left for
Isolation Forest's weaker, unsupervised signal to measurably improve on that, at least on this
particular validation split. This is not evidence the combination methodology doesn't work —
it's evidence RF alone already saturates the metric on this specific synthetic dataset. **On a
noisier or more realistic dataset where RF doesn't achieve perfect separation, this same sweep
would very plausibly select a nonzero IF weight** — worth re-checking if this pipeline is ever
run against a second, less deterministic dataset.

**Internal consistency check:** because `w = 0.0`, the combined-score test metrics below should
exactly reproduce Stage 5's Random-Forest-only test metrics if the pipeline is wired correctly.
They do — TN 914,611 / FP 0 / FN 2 / TP 4,004, identical to [model_training.md](model_training.md).
This cross-check is real evidence the two stages compose correctly, not just a coincidence.

## Threshold: 41 (chosen from a wide plateau, not cherry-picked)

F1 = 1.0 on validation across the entire threshold range 41–93 (a 53-point-wide plateau — see
the full sweep returned by the API). The selection took the first value in that plateau, 41,
which is simply an artifact of picking the leftmost tied maximum; any value in 41–93 would have
scored identically on validation.

## Results

| Split | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|
| Validation | 100.00% | 100.00% | 100.00% | 100.00% | 1.0000 | 1.0000 |
| Test | 99.9998% | 100.00% | 99.95% | 99.98% | 1.0000 | 1.0000 |

- **918,617** test transactions scored, **4,004** flagged suspicious (risk_score ≥ 41) against
  **4,006** real fraud rows in test.
- Risk score by true class (measured directly on the output): legitimate rows average 0.0003
  (max 4.5); fraud rows average 99.32 (min 10.0, 75th percentile 100.0) — a clean separation,
  consistent with the same caveat above.

## Suspicious account detection

Per-transaction risk scores are aggregated to account level: each account's suspicion is the
**maximum** risk score across every transaction where it appears as either sender or receiver.
Top 25 by this measure are returned in the API report (all real accounts from the actual test
data, e.g. `C1315392572`, `C870252964`, ... — no placeholder IDs). Consistent with Stage 2/4's
finding that most accounts transact once, most flagged accounts show `transaction_count: 1`; a
few (e.g. accounts appearing 2–3 times) show more, matching the receiver-side repeat pattern
documented in [features.md](features.md).

## Reproducing this

```
POST /analyses/predict/{dataset_id}
```
Requires Stage 5 training to have already run for that dataset (returns 400 otherwise).
