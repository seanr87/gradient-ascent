# Task: Thursday lineup check (Thu 7:52 PM ET, carried by the Thursday evening note slot)

Added by the Week 16 process review on 2026-12-29. This task has no routine of its own: the Thursday 7:52 PM note routine (`trig_01U5gznM1Xa4SC2XXskZ7VaL`, task `climb-note.md`) carries it out after writing its note, in the same run and the same commit. Read `tasks/COMMON.md` first; the note run has already done COMMON's setup and refreshed the digest.

## Why it exists
The 5:00 PM Thursday call has written a START line that changed a slot twice, Week 11 (Hutchinson) and Week 16 (Bigsby), and neither reached Sleeper; the two START lines that "landed" (Weeks 12 and 13) named a player who was already a starter. In Week 16 the miss decided the match: Bigsby scored 13.7 locked on the bench, the slot he was written into produced 4.7, and the week was lost by 0.56. The Sunday file has had a check since Week 14 and has landed 27 of 27 slot lines since; the Thursday file had none. The lineup is visible on the public API before lock (`my_roster.starters` in `data/digest.json`, refreshed minutes ago by this run), so this check can verify. It fires about 20 minutes before the usual 8:15 PM kickoff, at a time Sean has acted on four Thursdays (`Sean acts:` in `data/ledger.md`).

## The run
1. Read this week's `docs/_decisions/2026-wkNN-thu-tnf.md`. If it does not exist, the 5:00 PM routine failed: notify (`NO FILE`) with that fact and stop. If its clipboard is `NO ACTION`, stay silent and record `NO ACTION, silent`.
2. Take every `START [player]` line and every `SLOT: <replacement> (bench <player>)` swap line from its `## For the clipboard`. Resolve each named starter to a player ID with `data/players_slim.json`. Check that each is in `my_roster.starters` in `data/digest.json` (roster 8). Ignore `BENCH` lines for players who were never starters and ignore any `IF` line.
3. **If every named starter is in:** stay silent. No notification.
4. **If any is not:** send one push notification, under 200 characters, leading with the time left to kickoff and the count, then the lines not yet in, verbatim from the file, as many as fit: `Thursday locks in 20m. 1 line not in Sleeper: START Tank Bigsby, RB-PHI (RB2, bench Audric Estime). Details on the site.` Then stop. Do not write a decision file, do not change the Thursday file, do not re-decide the call.
5. Record the finding in the note's commit message, appended after the note line: `Note: <line> · tnf check: IN | N NOT IN, notified | NO ACTION, silent | NO FILE, notified`. This is the only durable record that the check ran, and the Tuesday process review audits it.

If the digest is older than 15 minutes at step 2 (the note run's refresh failed), refresh it again per COMMON before comparing; never compare against a stale pull. If the Thursday game kicks off before 7:52 PM (a 1:00 or 4:30 PM holiday slot), the file's starter is already locked when this runs; record `LOCKED, silent` and do not notify, since nothing can move.

## What this task does not do
It writes no decision file, no clipboard, and does not touch `data/ledger.md` or the Thursday file. It is silent on success by design, like `climb-sun-lineup-check`: an alarm that fires every week stops being an alarm. Kill condition in `data/ledger.md` `## Process changes`.
