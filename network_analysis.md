# Stage 8 — Network Analysis

Computed via `POST /analyses/network/{dataset_id}` using NetworkX. Runtime: ~26s.

**Overhaul update:** cycle/shell-chain detection, scope, and truncation caps were reworked and
validated against a real ground-truth file — see
[docs/network_pattern_validation.md](network_pattern_validation.md) for the full story, including
two real bugs this process caught (a silent truncation cap that undercounted this dataset's own
shell chains, fixed below) and 100% recall results on a synthetic dataset built specifically to
contain known cycles/smurfing/shell-chains/fraud-rings. An opt-in `scope=full_dataset` (all
chronological splits, scored on-the-fly) now exists for datasets small enough to make it
tractable — the numbers below are still the **default** scope, unchanged from before.

## Scope, and why (decided before running, not adjusted after seeing results)

The graph is built by default from the **test split's TRANSFER/CASH_OUT transactions only** — not
the full 6.36M-row dataset. Two reasons, both established by earlier stages, not new judgment calls:

1. **Stage 2 confirmed fraud only occurs in TRANSFER/CASH_OUT transactions.** Including
   PAYMENT/CASH_IN/DEBIT (merchant traffic) would add ~2.15M edges of pure noise for a
   fraud-investigation graph.
2. **Keeping to the test split** matches Stages 6/7's "unseen data" scope, and keeps the graph a
   size NetworkX (a pure-Python library) can handle comfortably on a normal computer rather than
   an untested guess at what a 9M-node, 6.36M-edge graph would cost in memory/time.

Parallel transactions between the same pair of accounts are collapsed into one edge (with
transaction count, total amount, and fraud count accumulated) — this is a relationship graph, not
a raw transaction log.

## Results

| Metric | Value |
|---|---|
| Accounts (nodes) | 669,091 |
| Relationships (edges) | 390,523 |
| Weakly connected components | 278,568 |
| Largest component size | 9 accounts |
| Average out-degree | 0.584 |
| Accounts seen as both sender & receiver | 48 |

The "48 dual-role accounts out of 669,091" figure is the same order of magnitude as Stage 2's
full-dataset finding (1,769 of ~9.07M ≈ 0.02%; here, 48 of 669,091 ≈ 0.007%) — consistent, not a
coincidence, since this is a subset of the same underlying data.

## Cycles: 0 found — exactly the predicted outcome, not a failure

Real cycle detection ran (`nx.simple_cycles`, capped at 50 for safety) and found **zero** cycles.
This was explicitly predicted in [dataset.md](dataset.md) back in Stage 2: a cycle requires an
account to be reachable back to itself through the graph, which needs multiple dual-role
accounts arranged in a loop — and only 48 dual-role accounts exist at all in this graph, spread
across 278,568 mostly tiny, disconnected components (largest is only 9 accounts). This is the
project's own stated policy in practice: *"if the real dataset does not contain enough
information to detect a pattern reliably, state that limitation instead of pretending the
feature works"* — the algorithm works; the data doesn't support the pattern.

## Shell chains: 32 found, but none involve fraud

`detect_shell_chains` now walks each chain to its real maximal extent through genuine pass-through
intermediary accounts (in-degree == out-degree == 1), rather than a fixed 3-node window — see
[network_pattern_validation.md](network_pattern_validation.md). All 32 chains found here still turn
out to be exactly 3 nodes long — genuinely, because no longer pass-through sequence exists in this
scope, not because of a remaining cap (verified with an uncapped run). **Correction:** this figure
was previously reported as 20; that undercount was a pre-existing hardcoded `[:20]` truncation in
the route (present since Stage 8's original implementation, not introduced by the later rework) —
fixed by making the cap a configurable `max_shell_chains` parameter. Checked directly: **0 of the
32 involve any fraudulent transaction.** These are real three-hop money paths, just not
fraud-related ones in this particular graph — an honest negative result, not evidence the detector
is broken (it's the same conclusion the cycle search reached, for the same underlying reason: too
few dual-role accounts for meaningful multi-hop fraud structure to emerge).

## Fan-in clusters: real pattern found, but volume alone isn't a fraud signal

20 accounts found receiving from 3+ distinct senders (the smurfing shape), with the top one
receiving from 8 distinct senders totaling over $8.3M. Checked directly: **0 of the top 20 by
sender-count involve any fraudulent transaction.** High fan-in in this dataset looks like normal
high-traffic account activity (plausibly large merchants or hubs), not smurfing — reinforcing
that fan-in count alone is not a usable fraud signal here; it would need to be combined with
`max_risk_score` (which the API does return per cluster) rather than used in isolation.

## Suspicious clusters: where real fraud concentration actually shows up

Unlike the above, `detect_suspicious_clusters` (small connected components containing at least
one real fraud transaction) found **10 real clusters** with actual fraud, e.g. a 4-account
component with 3 transactions, 2 of them fraudulent, max risk score 100.0. This is the pattern
that's actually productive in this dataset: small, tight components rather than large structural
patterns like cycles or chains.

## Money-flow tracing

Real BFS traversal (`trace_money_flow`), both upstream and downstream, up to 3 hops. Run
automatically for Stage 6's top 5 highest-risk accounts, and available on demand via
`GET /analyses/network/{id}/trace/{account_id}` (reusing the persisted graph, no rebuild needed —
this is the same function Stage 11's AI Investigator will call for "explain the money flow"
questions). Example: most top-risk accounts show 0–1 hops in each direction, consistent with
Stage 2/4's finding that most accounts in this dataset transact once.

## Reproducing this

```
POST /analyses/network/{dataset_id}
GET  /analyses/network/{dataset_id}/trace/{account_id}
```
Requires Stage 6 prediction to have already run (returns 400 otherwise). The built graph is
persisted (`data/processed/{id}_graph.pickle`) so the trace endpoint doesn't rebuild it per call.
