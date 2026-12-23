# Stage 12 — Forensic Report Generation

Computed via `POST /reports/{dataset_id}/generate`. Runtime: ~35s against the full dataset
(mostly spent re-inspecting the 470MB source CSV for the dataset-information section).

## What this stage actually does (and doesn't)

**No new analysis.** Every number in the PDF is read directly from the real, already-verified
cached results of Stages 2–9 (SQLite run records, Parquet/pickle artifacts) — this stage's only
job is to assemble and render what already exists, including the honest negative findings and
caveats those stages already established, rather than smoothing them over for a
"cleaner-looking" report.

## Required vs. optional sections

Requires Stages 3–6 (preprocessing, features, training, prediction) to have run — returns 400
listing exactly which are missing otherwise. Stages 7–9 (SHAP, network, patterns) are optional:
if not run for a dataset, the report says so explicitly in that section rather than omitting it
silently or fabricating placeholder content.

## Sections

1. Dataset Information — re-inspects the source CSV (same `data_loader.load_and_inspect` used in
   Stage 2/upload) for filename, row/column counts, duplicates, detected column roles.
2. Preprocessing & Feature Engineering — cleaning stats + all 9 engineered features with their
   justifications, verbatim from Stage 4's report.
3. Model Information & Evaluation — Random Forest / Isolation Forest test metrics, **with the
   Stage 5 caveat about PaySim's near-deterministic fraud signature reproduced directly in the
   report** (not just linked to external docs) — a reader of the PDF alone gets the honest
   context, not just the impressive-looking numbers.
4. Suspicion Scoring & Suspicious Accounts — the real risk-score formula with its actual measured
   `w` and threshold, a risk-score-distribution chart, and the real top-10 suspicious accounts
   table.
5. SHAP Explainability — global feature importances from the real 2,000-row sample.
6. Network Analysis & Suspicious Patterns — graph stats, and an explicit honesty check: counts
   how many of the reported smurfing hits/shell chains actually involve a confirmed fraud
   transaction, and flags the section as a caveat (red text) rather than a plain finding when
   that count is zero — the same "found the pattern structurally, but it's not fraud-linked"
   distinction Stages 8/9 established.
7. Investigator Conclusions — a synthesized closing paragraph built from the same real numbers
   already presented, not a separate LLM-generated narrative.

Charts (matplotlib, embedded as PNGs): risk-score distribution by true class, Random Forest
top-10 feature importances, Random Forest confusion matrix.

## A real bug found by extracting the actual PDF text, not by assumption

The first generated report *looked* fine as a file (valid PDF, correct size, right sections) but
when the PDF's real text was extracted with `pypdf`, every em dash and multiplication sign had
been mangled into `�` — reportlab's default Helvetica font doesn't cleanly round-trip those
Unicode characters through pypdf's extraction. This affected both this module's own hardcoded
text and dynamically-sourced text it doesn't control the content of (Stage 4's feature
descriptions, Stage 8's graph-scope string).

Fixed with a `_sanitize()` step applied to every string handed to reportlab (em dash → ` - `,
multiplication sign → `x`, etc.), wired through a `P()` wrapper used everywhere instead of
reportlab's raw `Paragraph`. A regression test (`test_build_report_text_has_no_mangled_unicode`)
extracts real PDF text and asserts no mojibake — including a feature description containing a
real em dash, so this can't silently regress if a future stage's report text changes.

## Verified against the real dataset

Generated against the full 6,362,620-row dataset: 99KB PDF, 4 pages, all 7 sections present.
Extracted the real PDF text with `pypdf` and independently confirmed every figure matches the
corresponding stage's own verified output exactly — row counts, engineered feature descriptions,
model metrics (including the caveat text), risk-scoring formula and top accounts, SHAP
importances, network/pattern counts. No placeholder or invented value anywhere in the document.

## Reproducing this

```
POST /reports/{dataset_id}/generate
GET  /reports/{dataset_id}
GET  /reports/{dataset_id}/download
```
