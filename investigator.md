# Stage 11 — AI Investigator

The core is a real evidence-retrieval system that works with **zero LLM dependency**, per the
brief's requirement that the analytical system stay functional without one. An optional local
LLM (Qwen3-4B via Ollama) sits on top, purely to phrase the same evidence as natural language.

## Architecture

- `POST /investigator/{dataset_id}/ask` — body: `{question, account_id?}`.
- `analysis/investigator.py` (pure functions, no I/O): assembles real evidence for an account
  from Stage 6's predictions (transactions, risk scores, true labels), Stage 9's pattern summary
  (cycles/smurfing/shell-chains/fraud-rings), and Stage 8's persisted graph (in/out degree,
  direct connections). Any stage not yet run for the dataset is reported as
  `"has not been run"` — never silently skipped or faked.
- **Rule-based answer**: `format_evidence_summary()` turns that evidence into plain sentences —
  no LLM involved, always available, always accurate to the retrieved facts.
- **Optional LLM layer** (`services/llm_service.py`): sends the question plus a trimmed version
  of the *same* evidence to a local Qwen3-4B model via Ollama's OpenAI-compatible API
  (`http://localhost:11434/v1`), with an explicit system prompt forbidding it from stating
  anything not in the evidence. If the LLM is unavailable for any reason, `ask_llm()` returns
  `(None, reason)` — the route falls back to the rule-based answer and reports the reason
  honestly, rather than raising an error.
- No account-specific question: falls back to dataset-wide evidence (Stage 6's top suspicious
  accounts, already computed — not recomputed here).

## Choosing local Ollama over a cloud API

Deliberate choice: no external API key, no cost, no network dependency, fully consistent with
"runnable independently on a normal computer." The tradeoff, measured honestly below, is speed —
a cloud model would answer in seconds; a 4B model on CPU-only local hardware does not.

## Real problems found and fixed while getting this working end-to-end

1. **Automatic retries tripled the wait on timeout.** The `openai` client defaults to
   `max_retries=2`. A single 90s timeout silently became a **4m41s** wait (3 sequential
   attempts) before the caller ever found out it failed. Fixed with `max_retries=0` — retrying
   doesn't help a model that's just slow, only one that's transiently unreachable, and this is
   the wrong tool for that job here.
2. **Prompt size mattered more than expected.** Qwen3's "thinking" mode plus a large evidence
   payload (10 transactions + full pattern/network data) exceeded even a 150s budget. Measured
   fixes, not guesses:
   - Disabling thinking (`extra_body={"think": False}`) cut a comparable prompt from >150s to
     ~101s.
   - Trimming the evidence sent to the LLM (top 3 transactions instead of 10, top 3
     network neighbors instead of 10, compact JSON instead of Python dict repr) plus a 240s
     budget got the **full real request down to ~160s total, succeeding**.
3. The rule-based fallback path was exercised for real throughout this process (every attempt
   before the final fix genuinely fell back, with the actual timeout reason surfaced) — proving
   the "stay functional without the LLM" requirement isn't just a design intention, it's been
   observed working under real failure conditions multiple times.

## Verified against the real dataset

Question: *"Why was this account flagged as suspicious?"*, account `C1315392572` (real top
suspicious account from Stage 6, risk score 100.0, confirmed fraud).

**LLM answer (Qwen3-4B, ~160s, grounded in the real evidence):**
> The account was flagged as suspicious because it was the sender of a transaction that was
> classified as suspicious and fraudulent (as indicated by the evidence: `is_suspicious`: true
> and `isFraud`: 1 for the only transaction).

**Rule-based answer (same request, no LLM needed):**
> C1315392572 appears in 1 scored transaction(s), with a maximum risk score of 100.0 out of 100.
> 1 of those were flagged suspicious by the model, and 1 are confirmed fraud in the ground-truth
> label. Pattern detection (Stage 9) has not been run for this dataset. In the network graph,
> this account has 0 incoming and 1 outgoing relationships.

Both are accurate to the real evidence; neither invents a fact. The LLM answer directly cites
the underlying field names (`is_suspicious`, `isFraud`) it was given — visible proof it's reading
the provided evidence rather than generating a generic-sounding but unfounded explanation.

## Configuration

Environment variables (see `backend/.env.example`), all optional with working defaults:
`LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`, `LLM_DISABLED`. Automated tests always set
`LLM_DISABLED=1` — the test suite verifies the rule-based path deterministically and does not
depend on Ollama being installed, so `pytest` passes on a clean checkout with no local LLM setup
at all.

## Reproducing this

```
POST /investigator/{dataset_id}/ask
GET  /investigator/{dataset_id}/suggested-accounts
```
Requires Stage 6 prediction to have already run (returns 400 otherwise). Stage 8/9 evidence is
included automatically if those stages have been run too, but isn't required.
