# Session Handoff
Updated: 2026-03-14T22:41:09Z
Previous handoff: 2026-03-11T19:02:44Z

> **New session:** read this file whole and keep it in context — do not recite
> it back. Check `git log --since=<Updated>` for commits newer than this file,
> then WAIT for the operator before acting. Work resumes at the first line of
> Next; if In Progress is filled, the session stopped mid-process and that line
> resumes it from "Stopped at". Jobs under Running Now may have finished or died
> since: when the operator says to continue, check them first and restart any
> watcher listed. Only `[open]` items are pending; `[if …]` items are dormant
> and `[unsure]` items stay unsure. Items keep their ID (`T12`) across handoffs;
> one under Closed Since Last Handoff is finished. Backlog items are parked —
> give them as a count unless asked. History lives in SESSION_ARCHIVE.md (FLASH
> sections, newest first) — search it, never read it; nothing there is current.

## Larger Plan
Replace the nightly CSV export with a streaming ingest so the dashboard stops
being a day behind. Plan: `docs/streaming-ingest.md`.
1. Ingest path writing to a staging table — done.
2. Prove staging matches the CSV export — done for one day (2026-03-12).
3. Backfill 2026-03-01 to 2026-03-13 into staging — in progress (this session).
4. Cutover: dashboard reads staging, CSV export retired — not started; waits on T3, T6.
Changed this session: step 3 now runs one day at a time, after the first
attempt at a single 13-day run stalled (see Learned).

## This Session
Set out to prove the ingest matches the CSV export and start the backfill.
- `ingest/consumer.py` commits Kafka offsets after the DB write, not before (9f2c1ab)
- Dead-letter path for validation failures, `ingest/dlq.py` (4e77d30)
- 2026-03-12 matches the CSV export exactly: 1,284,301 rows both sides
- Backfill script `ingest/backfill.py --day <date>`; days 03-01 to 03-04 loaded

## In Progress
T8 (since 2026-03-14) Backfill 2026-03-01 to 2026-03-13 into staging, one day at a time
- Done: 03-01 to 03-04 loaded and each compared with `compare.sql`: all equal.
- Stopped at: 03-05 is loading now (see Running Now); 03-06 to 03-13 not started.
- Left, in order: compare 03-05 when it finishes; load and compare 03-06 to
  03-13 the same way; then report totals per day to the operator.

## Running Now
- Backfill of 2026-03-05 on `etl-01`: started 22:35Z, as tmux session
  `backfill`, detached yes (tmux survives the session); log
  `~/backfill/2026-03-05.log`; expected to finish ~23:10Z; check with
  `ssh etl-01 'tail -2 ~/backfill/2026-03-05.log'` (last checked 22:40Z: "rows
  412,880 / ~1.3M"); when it finishes: run `compare.sql` for 03-05, then start
  03-06; watcher: none.

## Next
1. Resume T8 (In Progress) from Stopped at.
2. [open] T11 (since 2026-03-14) Point a copy of the dashboard at staging and
   check the freshness panel stays under 60 s for a day. Agreed, not built;
   done when a day of readings is under the target.
3. [open] T12 (since 2026-03-14, due 2026-03-20) Write the cutover runbook in
   `docs/streaming-ingest.md`. The steps after it wait on T3 and T6.

## Open Questions
- [open] T3 (since 2026-03-09) Cut over during business hours or wait for the
  weekend window? Waits on the operator.
- [open] T6 (since 2026-03-11) Keep the CSV export running in parallel for a
  week as a fallback, or cut clean? Waits on the operator.
- [if we scale past 6 consumers] T7 (since 2026-03-14) Repartition the topic
  first (see Learned).
- [unsure] T9 (since 2026-03-14) Whether the DLQ consumer is deployed to
  staging — its deploy was started but never confirmed; `kubectl get deploy
  dlq-consumer -n staging` settles it.

## Decisions
- Commit offsets after the write: at-least-once beats silently dropping rows (agreed)
- Staging table stays separate until the backfill is verified: one-command
  rollback (operator's ruling)
- No paging changes before the cutover; email alerts are enough for now
  (operator's ruling)

## Tried and Found
- Kafka transactions for exactly-once → the sink isn't transactional; bought
  nothing, cost ~40% throughput → dropped, do not retry.
- Batch size 10k vs 1k rows → 10k broke the dashboard's 60 s freshness target at
  p99; 1k holds → kept 1k: it is the ceiling, not a default.
- Backfill as one 13-day run → stalled after ~6 h with the staging disk at 91%
  → dropped for one day at a time.

## Learned
- The consumer stalls silently if the topic has fewer partitions than
  consumers — no error. We have 6 partitions; don't scale past 6 without
  repartitioning first.
- The CSV export rounds timestamps to the second; the stream doesn't. The
  comparison only matches once both sides are truncated.

## Files
- `docs/streaming-ingest.md` — the plan, updated with the per-day backfill.
- Rescued from /tmp: `~/.claude/session-artifacts/ingest-2026-03-14T22-30Z/`
  - `compare.sql` — the row-for-row comparison between staging and the CSV
    export, timezone handling included; reuse it for each backfill day.
  - `throughput.csv` — the batch-size benchmark behind the 1k decision.
  - Not rescued: the local `.env` with the staging DB password — regenerate
    from the vault entry `staging/ingest`.

## Closed Since Last Handoff
- T2 (since 2026-03-09) Rows that fail validation crash the consumer — done:
  dead-letter topic, 4e77d30
- T4 (since 2026-03-11) Prove one full day matches the CSV export — done this
  session: 2026-03-12, 1,284,301 rows both sides
- T5 (since 2026-03-11) Try Kafka transactions for exactly-once — dropped: the
  sink isn't transactional (see Tried and Found)

## Backlog
- [open] T10 (since 2026-03-14) Move the DLQ alert from email to the on-call
  pager — parked until after the cutover.

## Git State
- Branch: streaming-ingest (3 unpushed)
- Dirty files:
  M ingest/consumer.py
  ?? ingest/backfill.py — new, not yet committed
  ?? scratch/compare.sql — scratch, do not commit
- Stashes: none
- Recent commits:
  9f2c1ab Consumer commits offsets only after a successful write
  4e77d30 Dead-letter topic for rows that fail validation
  1b09e55 Staging table + indexes
