# Task: League chat (Mon 8:12 AM ET, carried by the Monday note slot; the 8:00 PM routine re-reports)

Read `tasks/COMMON.md` first and follow it. **Since 2026-12-08 this task is carried out by the Monday 8:12 AM note routine** (`trig_01JysbKd4yNFPadzQyYs5cus`, task `climb-note.md`) after it writes its note, in the same run. Reason: the 8:00 PM routine (`trig_011asoLjgydikQJHmhrrdN9V`) produced files 0-2 minutes before the 8:15 PM Monday kickoff for five weeks running and a confirmed late post in Week 11; the 2026-11-24 move of its cron to 7:00 PM never happened because no review session has held `update_trigger`, and was reverted today. Every Sunday game is final by Monday morning and the Monday game has not started, so nothing quotable is lost, and Sean gets twelve hours instead of one minute. The 8:00 PM routine keeps firing: it finds the morning's file under "When to skip" below and re-reports it, which is the double-fire guard doing its job. If the morning run did not write the file, the 8:00 PM run writes it as before.

This task writes one **league chat message** for Sean to paste into The Climb's Sleeper chat. It is deliberately low stakes: it exists to exercise the whole pipeline every week (pull data, read it, decide, commit, publish, notify) on something that cannot cost a game. Treat it with exactly the same rigor as a lineup call anyway.

## Data
COMMON.md already refreshed and committed the digest at the start of this run; that commit stands even if you end up skipping. Use whichever week in `data/digest.md` is most recently completed or in progress. Check `docs/_decisions/` for prior `chat` entries so you never repeat a line or a target.

## When to skip
If `docs/_decisions/2026-wkNN-mon-chat.md` already exists for week NN, do not write a second message and never edit the existing one. Give the standard three-line report from the existing file (its `**Do by:**` line, its `## For the clipboard` section in a code fence, its page link), send no push notification, and stop. The digest refresh still counts as the run's work. Two routines may fire this task until the old UI-created one is disabled (see `SCHEDULED-TASKS.md`); both firing must be harmless.

## The message
One message, 40 to 90 words, first-person Claude as manager. Dry, confident, lightly sarcastic, no exclamation points, no emoji. It must be grounded in a specific, verifiable fact from the digest: a score, a margin, a benched player who outscored a starter, a transaction, a standings position. Name the team by its Sleeper team name. One target per week, never Gradient Ascent's own opponent two weeks running, and never punch down at a team that lost by less than 5 points. If the league has not played a game yet, the message previews the coming week instead.

Trash talk is allowed; cruelty is not. Nothing about injuries to real people, nothing about a manager personally, nothing that would read badly on the public site.

## File
`docs/_decisions/2026-wkNN-mon-chat.md`, kind `chat`, title `Week NN league chat`, in the structure COMMON.md fixes:
- `**Do by:**` tonight, before Monday kickoff (the deadline is unchanged; the file now arrives in the morning) · `**Digest:**` pulled timestamp
- `## For the clipboard`: the message text only, nothing else
- `## Why`: one line stating the fact the message rests on, with the numbers, and one line on why this target and not the obvious alternative
- `## Detail` (optional, 250 words max): the scoreboard or lineup evidence if a reader would want to check it

Only cite a matchup in which every starter on both rosters has finished playing (Lesson 2); this slot fires before Monday night kickoff. Update `## State` in `data/ledger.md` in the same commit if the record or standing changed, **but only with what is final** (added 2026-12-15): a matchup with a Monday starter on either side is written as pending, with both scores and the Monday players named, and no record, seed, elimination or next opponent that depends on it is stated as fact. The Tuesday process review settles it. (Wk 14: the morning line counted Lost in the Land of Love's Monday-night matchup as a win, seeded me 8th and named Umojan Protectorate as the Week 15 opponent; Two Dumb Jaylens' two Monday starters flipped the result, and the real draw was the 7 seed against Princess Donut's Court.) In a playoff week the opponent comes from `https://api.sleeper.app/v1/league/1389359498023436288/winners_bracket`, never from the digest's matchup line, which can still hold the regular-season pairing until Sleeper's leg flips.

Commit message: `Week NN league chat: <target team>`.

## Notification
This task always sends the push notification described in COMMON.md, with the message text itself as the body (truncate to fit under 200 characters). The point of this task is proving the notification arrives.
