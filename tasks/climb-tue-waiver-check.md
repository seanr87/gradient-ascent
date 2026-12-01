# Task: Waiver last call (Tue 10:30 PM ET)

Read `tasks/COMMON.md` first and follow it, with the exceptions in "What this task does not do" below.

This task exists because of a specific, repeated, documented failure: in Week 1, Week 2 and Week 11 the Tuesday claims file was written, committed and pushed on time, and **not one claim was ever filed in Sleeper**. Three waiver runs, zero claims, from a team whose own operations manual says waivers won the league. The decision was never the problem. The gap between the decision and the app was.

This run closes that gap while there is still time to act. Sleeper runs waivers **Wednesday 3:05 AM ET** (its own queue label) and the clears post 3:13-3:15 AM (eleven measured weeks; settled 2026-11-17). The Do by is **Wed 3:00 AM ET**. Firing at 10:30 PM leaves roughly four and a half hours.

## What changed on 2026-12-01, and why this is a last call, not a check

Until Week 12 this task tried to *verify* the claims by reading Sleeper's public transactions endpoint for `pending` waiver transactions. **That cannot work.** Pending claims are not exposed on the public API at all: on 2026-11-24 the check queried legs 11, 12 and 13 at 10:40 PM ET and found nothing, Sean's 11:23 PM screenshot showed all five claims filed, and a re-query at 11:27 PM still returned zero (commits c220952 and d1af948). Claims surface publicly only after the Wednesday run resolves them to `complete` or `failed`, carrying their original filing timestamp. Filed and unfiled are indistinguishable before 3:05 AM, so a "verifying" check alarms every week regardless of the truth, and a silent one proves nothing.

What the record does show is that the notification moves him: in Week 12 the alarm went out at about 10:43 PM and the five claims were filed at 11:22-11:23 PM; in Week 11 the check left no record and nothing was filed. Sean has also filed after 10:30 PM in Weeks 4, 9 and 12. So this run is now a **timed last call**: it re-sends the claim lines with the time left, every Tuesday the file has claims, and does not pretend to know whether they are in.

## What this task does not do

It writes **no decision file**, makes **no claim of its own**, and changes **no lineup**. It does not second-guess the claims in this week's waiver file; if it disagrees with them, that is Tuesday's file's business and next Tuesday's. Committing the refreshed digest per COMMON is the only write it makes, with one adjustment (added 2026-11-24): **run the pull first, decide, and only then commit the digest, with the finding in the commit message**:

```
Sleeper digest <YYYY-MM-DD HH:MM UTC> · waiver check: <LAST CALL sent, N claims | NO CLAIMS, silent | NO FILE, notified>
```

This is the only durable record that the run fired and what it did; the Tuesday process review audits that line every week.

## The run

1. Read this week's `docs/_decisions/2026-wkNN-tue-waivers.md`. If it does not exist, the 6:00 PM routine failed: say so, notify (`NO FILE`), and stop.
2. If its `## For the clipboard` is `NO ACTION`, there is nothing to file. Stay silent (`NO CLAIMS, silent`).
3. Otherwise count the `ADD / DROP` lines and send the last call. Do **not** query the transactions endpoint for pending claims and do not report any claim as filed or unfiled; the API cannot tell you (see above). Checking `/transactions/<leg>` is useful for one thing only: if a `waiver` transaction for roster 8 created *today* already shows as `complete` or `failed`, Sleeper has run early, and the run says so.

## Reporting

This task writes no decision file and does not touch `data/ledger.md`. Per COMMON.md the run's final output is exactly three things: the deadline line (`**Do by:** Wed 3:00 AM ET`, five minutes before Sleeper's 3:05 AM run), a code fence holding every `ADD / DROP` line verbatim in the claims file's order (or `NO CLAIMS`), and the link to this week's waiver decision page. Nothing else.

The notification is one line, under 200 characters, leads with the time left and the count, and repeats the claim lines verbatim from the file (as many as fit, in order) so Sean can paste without opening anything:

`Waivers run in 4h. If the 5 claims are not in yet: ADD Mumpfield / DROP Kincaid; ADD Higbee / DROP Hutchinson; ADD Hurst / DROP Sutton; ...`

If the file says `NO ACTION`, no notification is sent.
