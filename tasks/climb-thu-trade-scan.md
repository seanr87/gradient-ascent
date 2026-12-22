# Task: Thursday early-lock check (Thu 8:00 AM ET)

Read `tasks/COMMON.md` first and follow it. This task produces the weekly **early-lock check**: every rostered player whose game kicks off before the Sunday 9:00 AM lineup file can act, and before the Thursday 5:00 PM call can reach him, gets his slot line here.

**Trades are closed for the season (repurposed 2026-12-01).** Sleeper's `trade_deadline` is Week 11 and the league is past it, so the trade scan this slot used to run has nothing to say until next season. The scan's rules (opt-in channel, one proposal max, only to a manager who has replied) are in git history at commit 62df36d's version of this file and in `## Process changes` in `data/ledger.md`; restore them when trades reopen. Until then this run writes no `GIVE`/`GET` lines.

## Run once a week — check this first
**If `docs/_decisions/2026-wkNN-thu-locks.md` already exists for this week, stop.** Do not write a second one and never edit the first. Give the standard three-line report from the existing file (its `**Do by:**` line, its `## For the clipboard` section in a code fence, its page link), send no push notification, and stop. Refreshing and committing the digest per COMMON is fine; writing a second file is not. Two routines may fire this task until the old UI-created one is disabled (see `SCHEDULED-TASKS.md`); both firing must be harmless.

## Data
COMMON.md already refreshed the digest at the start of this run. Use web search for this NFL week's schedule from Thursday through Saturday with kickoff times in ET, and cite it. Week 12 had 1:00 and 4:30 PM Thursday kickoffs; Week 16 has Houston at Philadelphia Thu Dec 24 8:15 PM, Green Bay at Chicago Fri Dec 25 1:00 PM, Buffalo at Denver Fri 4:30 PM, the Rams at Seattle Fri 8:15 PM, and Saturday Dec 26 games; Week 15 may carry Saturday games. Check, do not assume.

## The check
1. List every game this week that kicks off before Sunday 1:00 PM ET, and every rostered player, starter or bench, in one of them.
2. A player whose game kicks off **before Thu 5:00 PM ET, or on Friday or Saturday**, is this run's to settle. Nobody else writes his line in time: the 5:00 PM call fires after a Thursday afternoon kickoff and only looks at Thursday, and the Sunday file is too late for Friday and Saturday. For each such player decide his slot now, against the Sunday alternatives and under the manual's edges, and write the slot line in the form Lesson 9 fixes: `WR2: Caleb Douglas (bench Makai Lemon)`, `FLEX: ...`, `K: ...`. One move, one line. **A starter who keeps his slot is still a slot line** (`K: Tyler Bass`): the clipboard names every rostered player who locks before the Sunday file, whether or not anything changes, so the settled slot is a paste line and not a paragraph (added 2026-12-22; Week 15 wrote `NO ACTION` with Bass locking Saturday 8:20 PM and the slot settled in `## Why`). If he is to sit, no line is needed unless he is currently a starter, in which case write the swap into his slot.
3. A player whose game is the standard Thursday 8:15 PM kickoff belongs to the 5:00 PM call, not this file; name him in `## Why` as handed off and write nothing for him, **unless he is Out, Doubtful or on IR/PUP and currently a starter**, in which case the swap line goes here today (COMMON: an Out starter is a line the day it is known).
4. `NO ACTION` is the clipboard only when no rostered player locks before the 5:00 PM call or before Sunday; then `## Why` says in one line which off-Sunday games exist this week and that none holds a player of mine. If any rostered player locks early, the clipboard holds his slot line and the `Do by` is his kickoff, never `n/a`.

Weigh a Thursday or Friday starter against the Sunday field the same way the Thursday call does: locking a slot early is worth it only if the player beats the measured Sunday alternatives (Thesis 1, Lesson 3). Say which Sunday player loses the slot.

## File
`docs/_decisions/2026-wkNN-thu-locks.md`, kind `lineup`, title `Week NN early locks`, in the structure COMMON.md fixes:
- `**Do by:**` the earliest kickoff that one of the clipboard lines must beat (ET, naming the game); `n/a` when the clipboard is `NO ACTION` · `**Digest:**` pulled timestamp
- `## For the clipboard`: slot lines only, in kickoff order, or `NO ACTION`
- `## Why`: one line per slot line (the alternative it beats and why); one line naming any 8:15 PM Thursday player handed to the 5:00 PM call; then at most 3 passed-on options, one line each
- `## Detail` (optional, 250 words max): the week's off-Sunday schedule in one line, any new injury designation since the last decision file, sources as one line of links

Update `## State` and `## Open threads` in `data/ledger.md` in the same commit: every slot locked early and the kickoff it locks at.

Commit message: `Week NN early locks: <summary>`.
