# Stage 2 — Dataset Inspection: PaySim1

## Source

- **Dataset:** PaySim1 — Synthetic Financial Datasets For Fraud Detection
- **URL:** https://www.kaggle.com/datasets/ealaxi/paysim1
- **File used:** `PS_20174392719_1491204439457_log.csv`
- **Downloaded:** 2026-08-14
- **File size:** 470.7 MB

**Important honesty note:** PaySim is a *simulator*, not raw real bank transactions. Per its
own published documentation (Lopez-Rojas et al.), it generates synthetic mobile-money
transaction logs calibrated against a sample of real transaction logs from an African mobile
money service, with fraudulent behavior synthetically injected by "fraud agents" that take
over an account and drain it via `TRANSFER` then `CASH_OUT`. It is a legitimate, widely cited
public benchmark for this exact problem (fraud/money-mule detection), but it is not a live or
raw banking feed — this project already treats "real-time" as simulated streaming per the
project brief, so this fits that framing directly. `isFlaggedFraud` is the simulator's own
naive rule-based flag (transfers over a fixed threshold), not a ground-truth label — see below.

All statistics below were computed directly against the actual file with pandas
(`backend/scripts/inspect_dataset.py`) — nothing here is estimated or assumed.

## Shape

- **Rows:** 6,362,620
- **Columns:** 11
- **Missing values:** 0 in every column
- **Exact duplicate rows:** 0

## Schema

| Column | dtype | Unique values | Role |
|---|---|---|---|
| `step` | int | 743 | Simulated time unit — **1 step = 1 hour**, spanning 743 hours (~31 days). Not a real calendar timestamp. |
| `type` | string | 5 | Transaction type: `CASH_OUT`, `PAYMENT`, `CASH_IN`, `TRANSFER`, `DEBIT` |
| `amount` | float | 5,316,900 | Transaction amount (local currency unit) |
| `nameOrig` | string | 6,353,307 | Sender account ID. Always prefixed `C` (customer). |
| `oldbalanceOrg` | float | 1,845,844 | Sender balance before transaction |
| `newbalanceOrig` | float | 2,682,586 | Sender balance after transaction |
| `nameDest` | string | 2,722,362 | Receiver account ID. Prefixed `C` (customer, 4,211,125 rows) or `M` (merchant, 2,151,495 rows) |
| `oldbalanceDest` | float | 3,614,697 | Receiver balance before transaction |
| `newbalanceDest` | float | 3,555,499 | Receiver balance after transaction |
| `isFraud` | int (0/1) | 2 | **Ground-truth fraud label** |
| `isFlaggedFraud` | int (0/1) | 2 | Simulator's naive rule-flag — see limitations below |

## Class distribution (target: `isFraud`)

| Label | Count | % |
|---|---|---|
| 0 (legitimate) | 6,354,407 | 99.8709% |
| 1 (fraud) | 8,213 | 0.1291% |

Severely imbalanced (~1 fraud per 774 transactions). Accuracy alone would be meaningless;
evaluation must rely on precision/recall/F1/PR-AUC as the project brief already requires.

`isFlaggedFraud` is essentially non-functional as a detector: of the 8,213 true frauds, it
flagged only 16. It should not be treated as ground truth or as a usable baseline feature that
leaks the label — at most it's documented as a naive legacy rule to beat.

## Where fraud actually occurs

Cross-tab of `isFraud` by `type` shows fraud **only** occurs in `TRANSFER` and `CASH_OUT`
transactions — zero fraud cases in `CASH_IN`, `PAYMENT`, or `DEBIT`. This matches PaySim's
documented fraud-injection method (account takeover → transfer funds out → cash out) and will
directly inform feature engineering and possibly modeling scope in a later stage.

## Timestamp / chronological ordering

- The file is **already sorted by `step`** (verified: monotonically non-decreasing).
- `step` ranges 1–743 (~31 simulated days), so a chronological train/validation/test split by
  `step` thresholds is feasible and avoids leaking future information into training, unlike a
  random split.
- Fraud rate is **not stable over time** — by time quartile: Q1 0.110%, Q2 0.059%, Q3 0.065%,
  Q4 0.282%. This temporal drift is itself a good argument *for* a chronological split (a random
  split would let the model "see" the high-fraud late period during training and make the
  problem look easier than it really is).

This is a preliminary observation for planning purposes — the actual split strategy will be
finalized and justified in the training stage.

## Known data-quality limitation (documented, not hidden)

Checking `newbalanceOrig == oldbalanceOrg - amount`: **79.81% of rows do not reconcile.**
This is a documented quirk of the PaySim simulator (its balance fields are not always
internally consistent, especially for certain transaction types). Any engineered feature based
on balance deltas must be built with this in mind — it's a real signal in places (e.g. the
account being fully drained to zero, seen in 1,520,581 rows) but cannot be assumed to always
reconcile arithmetically.

## Account / network structure (relevant to later graph-analysis stage)

- **Senders (`nameOrig`) essentially never repeat:** 6,344,009 of 6,353,307 unique senders
  appear exactly once; only 9,298 accounts send more than once (max 3 times). This severely
  limits sender-side behavioral/velocity features — most accounts have no repeat history to
  learn from.
- **Receivers (`nameDest`) repeat far more:** up to 113 incoming transactions for a single
  receiver. Fan-in-style features (many senders → one receiver) are meaningful here.
- **Accounts that appear as both a sender and a receiver:** only 1,769 out of 9,073,900 total
  unique accounts. This is a real limitation for multi-hop pattern detection — shell-chain and
  cycle detection will have very few candidate accounts to work with in this dataset, and
  findings there should be reported cautiously with this limitation stated explicitly (per the
  project rule: state the limitation rather than pretend the feature works at scale).

## Summary: what this means for the plan going forward

- **Labels exist and are usable:** `isFraud` is a real, reasonably-documented binary label —
  supervised training (e.g. Random Forest) is viable.
- **Isolation Forest (unsupervised) also remains viable** as a comparison, and is useful
  precisely because of the extreme class imbalance.
- **A chronological split by `step`** looks like the right call over a random split, given the
  confirmed temporal ordering and fraud-rate drift — to be finalized in the training stage.
- **Feature engineering should focus on `TRANSFER`/`CASH_OUT` behavior**, balance-drain
  patterns, and receiver-side fan-in — not sender-side velocity, which this dataset can't
  really support.
- **Network/pattern-detection stage must be scoped honestly:** cycle and shell-chain detection
  will find very little in this dataset (only 1,769 accounts are ever both sender and receiver);
  smurfing/fan-in detection is much better supported.

## Reproducing this inspection

```
cd backend
.venv\Scripts\python.exe scripts\inspect_dataset.py "<path-to-downloaded-csv>"
```

## Registered in the running application

The full file was uploaded through the actual running app (`POST /datasets/upload`, not just
this standalone script) to confirm the Stage 1 upload feature works at real production scale —
it does. Dataset ID: `1ed34dd91eac424cb31107dc0bff4038`, stored under `data/uploads/`,
row/column counts match this document exactly (6,362,620 rows × 11 columns).
