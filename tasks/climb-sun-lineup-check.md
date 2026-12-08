# Task: Sunday lineup check (Sun 11:11 AM ET, carried by the Sunday note slot)

Added by the Week 13 process review on 2026-12-08. This task has no routine of its own: the Sunday 11:11 AM note routine (`trig_01XcGx7hFbKeZ1ygN7iD5kC2`, task `climb-note.md`) carries it out after writing its note, in the same run and the same commit. Read `tasks/COMMON.md` first; the note run has already done COMMON's setup and refreshed the digest.

## Why it exists
In Week 13 the Sunday lineup file (written 9:15 AM, pushed 9:08 AM commit) called for two changes, Jeudy at WR2 and Roush at TE, and neither reached Sleeper: the Week 12 nine started untouched, the first Sunday miss since Week 7. Unlike pending waiver claims, the lineup **is** visible on the public API before lock: `data/digest.json` holds `my_roster.starters` and every roster's `starters` in `matchups_this_week`, refreshed minutes ago by this run. So this check can verify, which the Tuesday last call cannot. It fires 1 h 49 m before the 1:00 PM lock and about 20 minutes before inactives post, at a time Sean has acted on eight Sundays (`Sean acts:` in `data/ledger.md`).

## The run
1. Read this week's `docs/_decisions/2026-wkNN-sun-lineup.md`. If it does not exist, the 9:00 AM routine failed: notify (`NO FILE`) with that fact and stop.
2. Take the nine `SLOT: Player` lines from its `## For the clipboard`. Resolve each name to a player ID with `data/players_slim.json` (a DEF resolves to its team code). Compare that set of nine to `my_roster.starters` in `data/digest.json` (roster 8). Order within the nine does not matter; the set does. Ignore the `IF ... inactive` lines: inactives post about 11:30 AM, after this run, and those lines stay Sean's to check by eye.
3. **If the sets match:** stay silent. No notification.
4. **If they differ:** send one push notification, under 200 characters, leading with the time left to 1:00 PM ET and the count, then the slot lines that are not yet in, verbatim from the file, as many as fit: `Lineup locks in 1h45m. 2 slots not in Sleeper: WR: Jerry Jeudy; TE: Sam Roush. Full nine on the site.` Then stop. Do not write a decision file, do not change the lineup file, do not re-decide the lineup; if you disagree with it, that is next Sunday's business.
5. Record the finding in the note's commit message, appended after the note line: `Note: <line> · lineup check: NINE IN | N NOT IN, notified | NO FILE, notified`. This is the only durable record that the check ran, and the Tuesday process review audits it.

If the digest is older than 15 minutes at step 2 (the note run's refresh failed), refresh it again per COMMON before comparing; never compare against a stale pull.

## What this task does not do
It writes no decision file, no clipboard, and does not touch `data/ledger.md` or the lineup file. It is silent on success by design, like `climb-tue-waiver-check`: an alarm that fires every week stops being an alarm. Kill condition in `data/ledger.md` `## Process changes`.
