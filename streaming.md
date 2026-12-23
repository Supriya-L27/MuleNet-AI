# Stage 10 — Simulated Streaming

**This is explicitly simulated replay, never a live banking feed** — stated in the UI, this doc,
and every place these numbers get cited. It replays the real held-out test split, one transaction
at a time, at a configurable pace.

## What makes this a real "detection pipeline," not a progress bar

Each streamed transaction gets **genuine model inference at the moment it "arrives"** — a fresh
call to `score_split()` (the exact function Stage 6 uses for batch scoring), not a lookup of
Stage 6's precomputed values. This was verified directly: the first transaction streamed from the
real dataset (`step=379, C1253256779→M296539644, amount=4349.85`) was cross-checked against
Stage 6's precomputed `predictions.parquet` for that exact row — identical `risk_score=0.0`,
confirming the live inference reproduces the batch computation exactly, as it should for a
deterministic model, while still being computed live rather than replayed from cache.

## Architecture

- **In-memory only**, per `dataset_id`, on the same asyncio event loop FastAPI already runs on —
  no new process, thread, or database table. A backend restart clears any in-progress stream;
  documented, not hidden.
- Models and the ordered test-split rows are loaded once per dataset (cached), not reloaded per
  transaction.
- Replay order is the test split's natural row order, which Stages 2/5 already established is
  chronological (sorted by `step`) — replaying in file order is replaying in time order.
- **Important implementation note:** the FastAPI route handlers for `/stream/*` must be
  `async def`, not plain `def`. FastAPI runs plain-`def` routes in a worker thread pool, which has
  no running event loop — `asyncio.create_task()` fails there. This was caught by the test suite
  (`RuntimeError: no running event loop`) before it reached real usage.

## Controls

| Endpoint | Effect |
|---|---|
| `POST /stream/{id}/start?speed=N` | Begins replay from position 0 at N transactions/sec (1–500, default 20) |
| `POST /stream/{id}/pause` | Halts progress; position freezes exactly (verified: two status polls 1s apart while paused return the identical position) |
| `POST /stream/{id}/resume` | Continues from the frozen position |
| `POST /stream/{id}/stop` | Ends the stream; final counts remain visible until the next `start` |
| `GET /stream/{id}/status` | Current position, cumulative stats, and the most recent 200 processed transactions |

## Verified against the real dataset

- Started at 50 tx/sec against the full 918,617-row test split.
- Paused at position 354 — two status polls 1 second apart both showed position 354, confirming
  pause genuinely halts processing rather than just hiding it.
- Resumed — position advanced again.
- Stopped at position 569 with correct cumulative counts (569 processed, 0 flagged suspicious in
  this short run — consistent with the test split's 0.44% fraud rate; not encountering fraud in
  569 samples is expected, not a bug).
- Restarting after a stop resets position and counters to zero (verified by test).

## Reproducing this

```
POST /stream/{dataset_id}/start?speed=20
GET  /stream/{dataset_id}/status
POST /stream/{dataset_id}/pause
POST /stream/{dataset_id}/resume
POST /stream/{dataset_id}/stop
```
Requires Stage 5 (training) and Stage 6 (prediction) to have already run for that dataset.
