# Network & Pattern Detection Overhaul — Ground-Truth Validation

A major rework of Stages 8/9 (network analysis, pattern detection), triggered by manually testing
the app against two purpose-built synthetic datasets (`paysim_synthetic_10000.csv`, then
`paysim_synthetic_10000_v2.csv` + a matching ground-truth scenario file) that revealed the real
6.36M-row dataset's honest "0 cycles / 0 smurfing" result was in part a genuine negative finding
and in part a real pipeline blind spot. This doc documents what was actually broken, what was
fixed, and the real (not assumed) recovery numbers against ground truth.

## Root causes found (verified against the real files, not assumed)

1. **Cycles were structurally invisible to the default scope.** The network graph was built only
   from Stage 6's TEST-split predictions. None of the v2 ground-truth's 20 real cycles fall
   entirely inside the test split's step range — e.g. `CYCLE_001`'s three legs are at steps
   576/628/641 (two in val, one in test). A test-split-only graph cannot see a pattern whose legs
   land in different chronological splits, no matter how correct the cycle-finding algorithm is.
2. **Smurfing required an exact same-hour match.** A real synthetic smurfing scenario
   (`SMURF_001`) spread its 9 sender transactions across steps 70-701 — not one hour. The old
   `groupby(["nameDest", "step"])` detector could never see this, regardless of scope.
3. **Shell chains were hardcoded to exactly 3 nodes.** Ground truth's real shell chains are 5-6
   hops (6-7 accounts) long; the old detector could only ever recover a 2-hop fragment of a longer
   real chain.
4. **Ground truth's own `transaction_row_indices` column doesn't match the CSV.** Verified
   directly: `CYCLE_001` claims rows `[3084, 3767, 5940]`; the real matching rows (found by account
   identity) are `[7717, 8432, 8621]` — not a constant offset, checked across 5 scenarios. Matching
   for evaluation purposes is done by **account-set overlap** instead (`ground_truth_evaluation.py`),
   which was independently verified to correctly locate the real transactions.

## What changed

- `full_scope_scoring.py` (new): an opt-in `scope=full_dataset` for network/pattern analysis scores
  every row (all chronological splits) using Stage 6's already-fitted models — no retraining, no
  change to Stage 6's own test-only evaluation numbers. The **default scope stays test-split-only,
  unchanged**, so the real 6.36M-row dataset's already-documented numbers and performance
  characteristics are preserved unless `full_dataset` is explicitly requested.
- `detect_cycles`: unchanged algorithm (it was already correct), now enriched
  (`enrich_cycles`) with real transaction row references, total/fraud amount, and time span, mapped
  back from the real per-transaction data — not the collapsed graph.
- `detect_shell_chains`: rewritten to walk each chain to its real maximal extent through
  pass-through nodes (in-degree == out-degree == 1), instead of a fixed 3-node window. Same
  real-row enrichment as cycles (`enrich_shell_chains`), plus per-hop amounts and retention %.
- `detect_smurfing`: rewritten as a configurable sliding step-window detector (`time_window_steps`,
  default 0 = the original same-hour behavior), with supporting signals (dispersion, % small
  transactions, receiver prior activity, subsequent-outflow detection) and a `detect_distributed_smurfing`
  pass for multi-hub coordination.
- `ground_truth_evaluation.py` (new): loads a ground-truth scenario file, matches detections to
  scenarios by account-set Jaccard overlap, computes TP/FP/FN/precision/recall/F1 per pattern type.
  Attached to a dataset via `POST /datasets/{id}/ground-truth` — used only for evaluation, never fed
  into `MODEL_FEATURE_COLUMNS` (enforced by a regression test, not just documented).
- `risk_ranking.py` (new): a composite account risk score (`ML_WEIGHT=0.6`/`NETWORK_WEIGHT=0.4`,
  both documented, overridable constants) combining Stage 6's ML risk with network-pattern
  membership, surfaced via `GET /analyses/patterns/{id}/account-risk` and in the forensic report.
- Ablation experiment (`POST /analyses/train/{id}/ablation`): trains a separate Model B excluding
  the near-deterministic PaySim artifacts already documented in `docs/model_training.md`, compares
  it to Model A without touching the primary training run any other stage depends on.
- Fraud-ring terminology: "candidate fraud ring" (predicted-suspicion based) vs. "ground-truth
  validated fraud ring" (only when a ground-truth file is attached and the account sets genuinely
  overlap) are now distinct, never conflated, in both the API (`ring_type` field) and the report.

## Two real bugs caught during this validation (not assumed away)

1. **Truncation crowding out real hits, on both new and pre-existing code.** `detect_fraud_rings`'s
   `top_n=10` and the shell-chain route's hardcoded `[:20]` both silently dropped real matches once
   many equally-suspicious components existed (e.g. 20 smurfing-hub components at
   `suspicious_fraction=1.0` outranked the smaller 6-account real fraud rings by the
   `(fraction, account_count)` sort key). Fixed by making both caps configurable query parameters
   (`fraud_ring_top_n`, `max_shell_chains`, `max_cycles`) instead of silent fixed limits — and this
   uncovered a **pre-existing** undercount on the real dataset too (see below).
2. **Smurfing reported the first minimal qualifying window, not the largest one.** A receiver with
   9 real coordinated senders was detected with only the first 3 that happened to clear the
   `min_senders` gate, understating its real sender set and failing ground-truth matching purely
   from an incomplete account list — not a missed detection. Fixed to track the largest qualifying
   window per receiver. Both are covered by new regression tests
   (`test_pattern_api.py`, `test_pattern_detection.py`).

## Real validation results — v2 dataset against its real ground truth

Dataset `paysim_synthetic_10000_v2.csv` (10,000 rows), ground truth (80 real scenarios: 20 cycles,
20 smurfing, 20 shell chains, 15 fraud rings, 5 mixed), run with `scope=full_dataset` (deliberately
opted into, since this is exactly the cross-split case default scope can't see) through the live
API server:

| Pattern | Ground truth | Detected | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Cycles | 25 | 64 | 25 | 39 | 0 | 39.1% | **100%** | 56.2% |
| Smurfing | 25 | 28 | 25 | 3 | 0 | 89.3% | **100%** | 94.3% |
| Shell chains | 20 | 114 | 20 | 94 | 0 | 17.5% | **100%** | 29.8% |
| Fraud rings | 15 | 142 | 15 | 127 | 0 | 10.6% | **100%** | 19.1% |

All four pattern types reach **100% recall** — every real scenario in the ground-truth file was
found. Precision is genuinely low for cycles/shell chains/fraud rings, and that is a real,
honestly-reported result, not a shortfall to explain away: this dataset's filler transactions
contain a large amount of *organic* structure (e.g. `F00020xxx`-prefixed accounts, unrelated to any
labeled scenario) that legitimately satisfies the same structural definitions (a real 3-cycle is a
real 3-cycle whether or not it was deliberately planted). The detectors are not told which
account-prefix scheme is "real" — they find real structure, some of which the ground-truth file
simply doesn't label. `(1497 transaction_row_indices, `note` field, `matched_scenario_ids` etc. in
the API response make it possible to inspect exactly which detections are which.)

Ground truth loaded via `POST /datasets/{id}/ground-truth`; evaluated via
`POST /analyses/patterns/{id}?scope=full_dataset&fraud_ring_top_n=200&smurfing_top_n=100` (network
analysis first run with `POST /analyses/network/{id}?scope=full_dataset&max_cycles=200&max_shell_chains=200`).
Report regenerated for this dataset with the new sections (scope explanation, per-cycle detail, the
table above, terminology-correct ring language) — verified mojibake-free via `pypdf` text extraction
(same convention as Stage 12).

## Real re-verification — the actual 6.36M-row PaySim dataset, default scope (unchanged)

Re-ran with the exact same default scope (test split, TRANSFER/CASH_OUT) that every prior doc
already documents, to confirm the algorithm upgrades alone don't silently change previously-reported
numbers in an unexpected way:

- **Cycles: still 0.** Genuinely unchanged — confirmed correct, not re-investigated away, since the
  default scope is deliberately unchanged and this dataset's own structure (only ~1,769 of ~9.07M
  accounts ever appear as both sender and receiver) was already the documented reason.
- **Shell chains: 32, not the previously-documented 20.** This is a real correction, not a new
  finding from the algorithm rewrite — the OLD hardcoded `[:20]` truncation in the network route
  was already silently dropping 12 real chains before today's changes; making the cap configurable
  and re-running with a high cap surfaced this. All 32 are still exactly 3-node chains (the
  multi-hop walk found nothing longer in this scope — genuinely because none exist there, not
  because of a remaining cap), and **0 of the 32 involve a confirmed fraud transaction** — the same
  honest negative finding as before, now on the corrected count.
- **Smurfing: 20 hits, same as previously documented** (default `time_window_steps=0` reproduces
  the original same-hour behavior exactly, by design).
- **Fraud rings: 10, same as previously documented.**

`docs/network_analysis.md`, `docs/pattern_detection.md`, and `README.md` are updated to the
corrected 32-shell-chain figure. The real forensic PDF report for this dataset was regenerated and
re-verified mojibake-free.

## A real, honest performance note

The new sliding-window `detect_smurfing` (Python-level, per-receiver) is measurably slower than the
old single-`groupby` implementation at the real dataset's ~390K-row test-split scale — the pattern
detection call took over a minute where the old implementation took seconds. It still completes
correctly and this endpoint isn't a hot path, so it wasn't blocking, but it's a real trade-off of
the more capable detector worth knowing about, not hidden.

## Reproducing this

```
POST /datasets/{id}/ground-truth                 (attach a ground-truth CSV)
POST /analyses/network/{id}?scope=full_dataset&max_cycles=N&max_shell_chains=N
POST /analyses/patterns/{id}?scope=full_dataset&time_window_steps=N&smurfing_top_n=N&fraud_ring_top_n=N
GET  /analyses/patterns/{id}/account-risk         (composite ML + network risk ranking)
POST /analyses/train/{id}/ablation                (Model A vs Model B leakage check)
POST /reports/{id}/generate                       (includes the ground-truth evaluation table when attached)
```
