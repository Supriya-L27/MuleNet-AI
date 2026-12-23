# Stage 9 — Pattern Detection

Computed via `POST /analyses/patterns/{dataset_id}`. Runtime: ~7s (fast because it reuses Stage
8's persisted graph and already-computed cycles/shell-chains rather than rebuilding them).

**Overhaul update:** smurfing detection, fraud-ring terminology, and truncation caps were reworked
and validated against a real ground-truth file — see
[docs/network_pattern_validation.md](network_pattern_validation.md) for the full story, including
two real bugs this process caught (smurfing was reporting an incomplete sender group; fraud-ring
truncation was crowding out real rings) and 100% recall results on a purpose-built synthetic
dataset. Smurfing's time window is now configurable (`time_window_steps`, default 0 = the original
same-hour behavior documented below, unchanged); fraud rings are now explicitly labeled
"candidate" (predicted-suspicion based) vs. "ground-truth validated" (only when a ground-truth file
is attached).

## What's actually new here, vs. Stage 8

Cycles and shell chains are **reused unchanged** from Stage 8 — they're already correct, already
tested algorithms, and re-implementing them here would just be relabeling. Stage 9 adds two
genuinely different detectors instead of restating Stage 8's output under new names:

1. **`detect_smurfing`** — Stage 8's fan-in detector measured total sender count accumulated
   over the entire month, and found (checked directly) that none of the top 20 highest-fan-in
   accounts involved any fraud — high fan-in there just meant "busy account," not smurfing.
   Smurfing is specifically a *coordinated* pattern, so this detector instead requires 3+
   distinct senders paying the **same receiver within the same simulated hour** (`step`) — a real
   timing signal, not eventual volume. No arbitrary window-size parameter to justify: same exact
   `step` is the strictest, least arbitrary definition of "coordinated" available in this data.

2. **`detect_fraud_rings`** — Stage 8's suspicious-cluster detector used the ground-truth
   `isFraud` label, which is right for validating the pipeline but is not information an
   investigator has when looking at genuinely new, unlabeled transactions. This detector uses
   only Stage 6's **predicted** `is_suspicious` flag to find connected components where at least
   half the member accounts were independently flagged suspicious — the actual signal available
   at investigation time. Verified by test (`test_detect_fraud_rings_uses_predicted_label_not_ground_truth`)
   that it keys on the prediction, not the label.

Also new: a **per-account pattern summary** consolidating all four pattern types into one "what
was this account involved in" view — this is what Stage 11's AI Investigator will query directly
for questions like *"was smurfing detected for this account?"*.

## Results

| Pattern | Found | Fraud-linked |
|---|---|---|
| Cycles | 0 | — |
| Smurfing (same-hour coordinated fan-in) | 20 | **0** |
| Shell chains (corrected; was 20, see below) | 32 | **0** |
| Candidate fraud rings (predicted-suspicion clusters) | **10** | up to 100% of members flagged |

Shell chain count corrected from a previously-documented 20 to the real 32 — that was a
pre-existing truncation bug (a hardcoded `[:20]` cap in the route, present since Stage 8's original
implementation), not a change in what the algorithm finds; see
[network_pattern_validation.md](network_pattern_validation.md).

**Smurfing and shell chains still show zero fraud correlation, even under this stricter,
timing-aware definition** — reinforcing Stage 8's finding with a better methodology rather than
just repeating it. Example smurfing hit: account `C1063183005` received from 3 distinct senders
within the same hour (step 399), totaling $557,410 — a real coordinated pattern, but with 0
fraudulent transactions and a max risk score of 0.0 among them.

**Fraud rings are where this dataset's investigable signal actually is.** 10 real rings found,
e.g. a 3-account component where **all 3 accounts** (100%) were independently flagged suspicious
by Stage 6, and several 4-account components at 75%. This is a genuinely different, actionable
result from the structural detectors — small, tightly connected groups where the *model's own
predictions* concentrate, which is exactly what "closely connected group of suspicious accounts"
means operationally.

## What this means for the project, stated plainly

Not every pattern type is equally useful for every dataset — that's a finding, not a limitation
to paper over. In this specific dataset: cycle/shell-chain/smurfing detection are real, correct,
tested algorithms that honestly report "not present here" (consistent with Stage 2's structural
prediction about dual-role account scarcity). Fraud-ring detection via predicted-suspicion
clustering is the pattern type that actually surfaces something for an investigator to look at.

## Reproducing this

```
POST /analyses/patterns/{dataset_id}
```
Requires Stage 8 network analysis to have already run (returns 400 otherwise).
