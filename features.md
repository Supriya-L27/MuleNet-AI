# Stage 4 — Feature Engineering

Every feature below is grounded in a specific finding from [Stage 2's dataset inspection](dataset.md)
— none were added just to increase the feature count (per the project's own rule against
meaningless features). All are computed in `backend/app/analysis/feature_engineering.py` and
verified end-to-end against the real 6,362,620-row PaySim dataset, not estimated.

## Chronology and leakage

Every "prior transaction" feature only looks at rows *before* the current one, using the
dataset's confirmed natural order (`step`, verified sorted in Stage 2). Implemented with
`pandas.groupby().cumcount()` / `.cumsum()` and first-occurrence position lookups — no feature
here can see into its own row's future.

## Engineered features

| Feature | Formula | Why (tied to a Stage 2 finding) |
|---|---|---|
| `hour_of_day` | `step % 24` | `step` is confirmed to represent simulated hours, so this exposes intra-day timing without inventing a real calendar. |
| `balance_error_orig` | `oldbalanceOrg - amount - newbalanceOrig` | Stage 2 found 79.8% of rows don't arithmetically reconcile. Rather than discard this as noise, the residual itself is used as a signal — it reflects *how* a transaction was generated (fraud-injection vs. organic), which is exactly the kind of quirk fraud-detection features are supposed to exploit. |
| `balance_error_dest` | `oldbalanceDest + amount - newbalanceDest` | Same reasoning, receiver side. |
| `orig_balance_drained_to_zero` | `1 if oldbalanceOrg > 0 and newbalanceOrig == 0` | Stage 2 counted exactly 1,520,581 such rows — a hallmark of PaySim's documented account-takeover fraud pattern (drain then cash out). |
| `amount_to_orig_balance_ratio` | `amount / oldbalanceOrg` (0 if balance is 0) | Normalizes for account size — a ratio near 1 means "moved essentially the whole balance," which raw `amount` alone can't express. |
| `orig_prior_txn_count` | count of this sender's earlier transactions | Stage 2 found senders essentially never repeat (6,344,009 of 6,353,307 send exactly once) — this feature is *expected* to be weak, and is kept specifically so that limitation is visible to the model and to evaluation, rather than silently engineered away. |
| `dest_prior_txn_count` | count of this receiver's earlier transactions | Stage 2's strongest-supported behavioral signal: receivers repeat far more than senders (up to 113 times) — the fan-in shape smurfing detection is built around. |
| `dest_prior_received_amount` | cumulative amount received by this account before this row | Complements the count feature with volume — many-small-amounts and few-large-amounts fan-in look identical under a pure count. |
| `account_seen_as_both_orig_and_dest_before` | 1 if sender or receiver previously appeared as the other role | Direct, honest signal for the shell-chain concept. Stage 2 found only 1,769 of ~9,073,900 accounts ever play both roles — this feature exposes that scarcity to the model rather than hiding it. |

## What's deliberately excluded (and why)

- **`nameOrig` / `nameDest` are not model inputs.** They're kept in the output for traceability
  and for Stage 8 (network analysis), but as high-cardinality identifiers they're meaningless to
  a Random Forest split and would just encourage memorization.
- **No cyclical encoding of `hour_of_day`** (e.g. sin/cos transforms). That matters for
  distance-based or linear models; tree-based models split on raw values fine, and the project's
  target models (Random Forest, Isolation Forest) are tree-based.
- **No scaling** — carried forward from Stage 3's decision (tree models are scale-invariant).

## Verified against the real dataset

Ran via `POST /analyses/features/{dataset_id}` against the full uploaded PaySim file
(6,362,620 rows, ~60s runtime). Cross-checked against independently-computed Stage 2 numbers:

| Check | Stage 2 finding | Feature engineering output | Match |
|---|---|---|---|
| Rows preserved | 6,362,620 | 6,362,620 | ✅ |
| `isFraud` sum preserved | 8,213 | 8,213 | ✅ |
| `orig_balance_drained_to_zero` sum | 1,520,581 (computed independently in Stage 2) | 1,520,581 | ✅ exact match |
| `orig_prior_txn_count == 0` count | 6,353,307 unique senders | 6,353,307 | ✅ exact match |
| `orig_prior_txn_count == 1` count | 9,298 senders appearing twice | 9,298 | ✅ exact match |
| `dest_prior_txn_count` max | 113 total appearances for busiest receiver | 112 (i.e. 113 - 1 prior) | ✅ consistent |
| `hour_of_day` range | step 1–743 → hours 0–23 | 0–23 | ✅ |

Output: `data/processed/{dataset_id}_features.parquet` (columns: 15 → 24).
