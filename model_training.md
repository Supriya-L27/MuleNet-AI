# Stage 5 — Model Training

Trained via `POST /analyses/train/{dataset_id}` against the full 6,362,620-row PaySim dataset,
using the Stage 4 feature set. Runtime: ~13 minutes (Random Forest, 200 trees, on 4.46M training
rows, single machine, no GPU). Models persisted to `models/*.joblib`.

## Split methodology

Chronological, not random — see [dataset.md](dataset.md) for why: the file is confirmed sorted
by `step`, and fraud rate drifts over time (0.11% early → 0.28% late by row-position quartile).
A random split would let the model see late-period examples during training, understating how
hard real deployment is. Split boundaries are snapped to whole `step` values so no hour's
transactions are divided across two partitions (see [features.md](features.md) methodology note).

| Split | Rows | % | Step range | Fraud count | Fraud rate |
|---|---|---|---|---|---|
| Train | 4,463,587 | 70.2% | 1–323 | 3,643 | 0.0816% |
| Validation | 980,416 | 15.4% | 324–378 | 564 | 0.0575% |
| Test | 918,617 | 14.4% | 379–743 | 4,006 | 0.4361% |

Verified zero row-level overlap between splits (checked on the composite key
step+nameOrig+nameDest+amount). Test naturally has a ~5.3x higher fraud rate than train — an
intentionally harder, more realistic generalization test, not an accident.

## Feature selection

20 of the available columns, per `MODEL_FEATURE_COLUMNS` in `backend/app/analysis/model.py`:
all Stage 3/4 numeric, one-hot, and engineered columns. Excluded: `nameOrig`/`nameDest`
(high-cardinality identifiers) and `isFlaggedFraud` (not literal leakage — it's a rule computed
from amount/type, not from isFraud — but it flags only 16 of 8,213 real frauds, so it's
near-constant noise excluded to avoid any appearance of using a leaked label).

## Models

**Random Forest** (`sklearn.ensemble.RandomForestClassifier`): 200 trees,
`class_weight="balanced_subsample"` to counteract the ~774:1 class imbalance without altering
the real data distribution, `random_state=42`.

**Isolation Forest** (`sklearn.ensemble.IsolationForest`): 200 trees, `contamination` set to the
actual measured training-set fraud rate (0.0816%), floored at a 0.1% minimum to avoid a
degenerate near-zero threshold.

## Results

| Model / split | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|
| Random Forest — val | 100.00% | 100.00% | 100.00% | 100.00% | 1.0000 | 1.0000 |
| Random Forest — test | 99.9998% | 100.00% | 99.95% | 99.98% | 1.0000 | 1.0000 |
| Isolation Forest — val | 99.73% | 0.048% | 0.177% | 0.076% | 0.8426 | 0.0020 |
| Isolation Forest — test | 99.48% | 0.134% | 0.025% | 0.042% | 0.8548 | 0.0183 |

Random Forest test confusion matrix: TP 4,004 / FP 0 / FN 2 / TN 914,611 (out of 4,006 real
fraud cases in test, missed only 2).

## Why is Random Forest's score this high? (investigated, not just reported)

A near-perfect score on a real fraud-detection problem is a red flag for leakage, so before
writing this up it was investigated directly rather than taken at face value.

**Leakage checks performed (all clean):**
- Zero row-level overlap between train/val/test (checked on a composite key of
  step+nameOrig+nameDest+amount).
- No engineered feature (`feature_engineering.py`) references `isFraud` in its computation —
  confirmed by code review.
- A trivial single-feature rule (`orig_balance_drained_to_zero` AND type is TRANSFER/CASH_OUT)
  only achieves ~0.68% precision (8,012 true positives against 1,180,062 false positives) despite
  97.6% recall — so the near-perfect result isn't just one obviously-leaky column; the model is
  combining several correlated features.

**The real explanation — a documented property of this specific dataset, not a bug:**
PaySim's fraud rows are *synthetically scripted*, not organic behavior. Directly measured on the
full dataset:

- `amount_to_orig_balance_ratio == 1.0` **exactly** in 97.6% of fraud rows, vs. **0%** of
  legitimate rows.
- `newbalanceOrig == 0` **exactly** in 98.1% of fraud rows, vs. 56.7% of legitimate rows.

PaySim's fraud-injection script sets `amount = oldbalanceOrg` (the entire balance) for its
synthetic fraud cases — a near-deterministic signature that real fraudsters, who vary their
behavior, would not leave nearly this cleanly. A 200-tree Random Forest with no depth limit has
more than enough capacity to carve out a near-exact decision boundary around a signal this clean.

**What this means for the project:** these numbers are real — genuinely computed, not
fabricated — but they characterize how separable *this synthetic dataset's* fraud pattern is,
not how well this approach would catch real-world fraud. This is a known, documented limitation
of using PaySim (see [dataset.md](dataset.md)'s framing of it as a simulator, not raw transaction
logs) and should be presented with this context every time these metrics are cited — including
in the final forensic report (Stage 12).

## Isolation Forest: a more honest read of a weaker result

Unlike Random Forest, Isolation Forest is unsupervised — it never sees `isFraud` during
training, so its ROC-AUC (0.84–0.85, meaningfully better than the 0.5 chance baseline) is a fair
measure of how well its *continuous* anomaly score ranks fraud above normal activity.

Its precision/recall/F1 above look almost useless (recall of 0.025% on test — 1 fraud caught out
of 4,006) because those numbers come from a hard binary cutoff at the 0.1%-contamination
threshold: on a test set where real fraud is 0.44% of rows, flagging only the top 0.1% as
anomalous mathematically caps recall well below what the ranking quality (ROC-AUC 0.85) would
suggest is achievable. **Conclusion carried into Stage 6:** use Isolation Forest's continuous
anomaly score (`decision_function`/`score_samples`), not its binary `predict()` output, as an
input to the suspicion score — the binary flag alone is not a usable detector at this
contamination setting.

## Ablation experiment: is the model *only* learning the deterministic artifact?

The near-deterministic-artifact explanation above is a hypothesis about *why* Random Forest scores
so high — this experiment tests it directly, rather than leaving it as an untested claim. A second
Random Forest (**Model B**) was trained identically, on the same chronological split, excluding
the four features most tied to PaySim's fraud-injection signature
(`amount_to_orig_balance_ratio`, `orig_balance_drained_to_zero`, `balance_error_orig`,
`newbalanceOrig`). **Model A (the primary model every other stage uses) is completely untouched** —
this is a separate, additive experiment (`POST /analyses/train/{id}/ablation`), not a retraining of
the real pipeline.

| | Model A (all 20 features) | Model B (16 features, artifacts excluded) |
|---|---|---|
| Precision | 100.00% | 94.67% |
| Recall | 99.95% | 76.64% |
| F1 | 99.98% | 84.70% |
| ROC-AUC | 1.0000 | 0.9608 |
| PR-AUC | 1.0000 | 0.8636 |

**Real, run against the full 6.36M-row dataset, and genuinely nuanced — not a clean story either
way:**

- The drop **is** meaningful (F1 99.98% → 84.70%, missing 936 of 4,006 real fraud cases that Model
  A caught) — confirming the hypothesis that a real, measurable share of Model A's near-perfect
  score comes from those four near-deterministic columns specifically, not just "the model is
  good."
- But Model B is **not useless** — 76.6% recall and a 0.96 ROC-AUC, using ordinary balance/type/
  timing features (`oldbalanceOrg`, `amount`, `type_TRANSFER`, `hour_of_day`, `balance_error_dest`,
  ...) with none of the four excluded columns anywhere in its top feature importances. That means
  the model also learns *some* genuinely broader fraud behavior independent of the injection
  artifact — the honest conclusion is "leans heavily on the deterministic signature, but is not
  entirely dependent on it," not "is purely memorizing one column."

This nuance is why both models — not just the honest caveat text — are worth keeping visible: a
reader who only saw Model A's 99.98% F1 would overestimate real-world transferability; a reader who
only saw Model B's 84.70% F1 would underestimate how separable this specific dataset's fraud
signature actually is by design.

## Reproducing this

```
POST /analyses/train/{dataset_id}
POST /analyses/train/{dataset_id}/ablation   (Model A vs Model B comparison above)
GET  /analyses/train/{dataset_id}/ablation
```
(requires Stage 3 preprocessing and Stage 4 feature engineering to have already run for that
dataset). Trained models: `models/{dataset_id}_random_forest.joblib`,
`models/{dataset_id}_isolation_forest.joblib`. Model B is not persisted to disk — it exists only
for this comparison, recomputed each time the ablation endpoint is called.
