# GRADIENT ASCENT — SCHEDULED TASK REGISTRY
*Source of truth for every scheduled task. Last revised 2026-12-15.*

## How it works
- All tasks are **Claude Code cloud routines**, managed at https://claude.ai/code/routines. They run in Anthropic's cloud on a cron, each with its own fresh checkout of this repo. Nothing depends on Sean's machine being awake or the desktop app being open.
- Each routine's prompt is a short bootstrap: check out `master`, read `tasks/COMMON.md` and its own `tasks/<task-id>.md`, and follow them. **The instructions in `tasks/` are the versioned source.** Editing a task's behavior is a commit to this repo; the live routine picks it up on its next run. The bootstrap prompt itself never needs to change.
- Every routine pulls fresh Sleeper data itself (`scripts/pull_sleeper.py`, no credentials), commits the digest, writes its output to `docs/_decisions/` (or `docs/_posts/` for the column, `docs/_notes/` for notes, `data/ledger.md` for the process review), pushes to `master`, and sends Sean a push notification. GitHub Pages publishes each decision at https://seanr87.github.io/gradient-ascent/decisions/ within about a minute.
- Routines run in the `gradient-ascent` cloud environment (`env_0125ZmYW1E8cAbQ65veHhrZM`), whose network access is Custom with `api.sleeper.app` allowed on top of the default package-manager list, with the built-in tools (Bash, Read, Write, Edit, Glob, Grep, WebSearch, WebFetch, PushNotification). They can push because the Claude GitHub App is installed on the repo (https://github.com/apps/claude/installations/select_target); the claude.ai GitHub connector alone gives read only.
- **Every routine is now agent-owned** (`created_via: meta_mcp`), so the process review can edit any cron, enable or disable any routine, and create new ones. The routines created on 2026-09-23 carry no MCP connectors (the creating session could not attach any), so their sessions have the built-in tools only; see the constraint below.

## Cadence
| # | Task ID | Routine ID | When (ET) | Output |
|---|---------|------------|-----------|--------|
| 0 | `climb-tue-process-review` | `trig_01P3h3hypwwkUj5FDEaKWBHm` | **Tue 6:00 AM** | **No decision file.** Grades last week into `data/ledger.md`, audits data, handoff, execution and schedule, makes at most 2 guarded changes |
| 1 | `climb-tue-weekly-column` | `trig_01NP2S2aeEM1GwgzM8y4Wy88` | Tue 7:30 AM | `docs/_posts/YYYY-MM-DD-week-NN.md`. Skips itself until a week has been played. Reads its grades from the ledger |
| 2 | `climb-tue-waiver-claims` | `trig_01QKizipo66S7hwyTDEfDEo5` | **Tue 6:00 PM** | `docs/_decisions/2026-wkNN-tue-waivers.md`. Waivers run Wed 3:05 AM, Do by 3:00 AM (see Waiver timing) |
| 2b | `climb-tue-waiver-claims` (9:30 PM re-report) | `trig_0184wwSMn3B4bS7FWA3bGViJ` | Tue 9:30 PM | **No file.** The task's "Run once a week" check makes it find the 6 PM file, re-report its clipboard, and exit |
| 3 | `climb-tue-waiver-check` | `trig_01MvL5QMr7wPCL2RTfSqizRj` | Tue 10:30 PM | **No file.** Last call (since 2026-12-01): re-sends the week's claim lines with the time left. The public API cannot see pending claims, so it no longer claims to verify them; silent only when the file says NO ACTION. Its finding goes in its digest commit message (since 2026-11-24) |
| 4 | `climb-wed-post-waiver-review` | `trig_019MBqLRvMRv7mxARWKR9N1H` | Wed 12:00 PM | `docs/_decisions/2026-wkNN-wed-review.md` |
| 5 | `climb-thu-trade-scan` | `trig_01NYdAjMEw3yt65PboXZ69eJ` | Thu 8:00 AM | `docs/_decisions/2026-wkNN-thu-locks.md` (since 2026-12-01: early-lock check for Thursday-afternoon, Friday and Saturday kickoffs; the trade scan is suspended while trades are closed, its rules in git history) |
| 6 | `climb-thu-tnf-check` | `trig_01Y1HL1MH8UCR7zoxegPRh2y` | Thu 5:00 PM | `docs/_decisions/2026-wkNN-thu-tnf.md` |
| 7 | `climb-sun-final-lineup` | `trig_01PGq4ypJNjDGe89MUT8zk9h` | Sun 9:00 AM | `docs/_decisions/2026-wkNN-sun-lineup.md` |
| 7b | `climb-sun-lineup-check` | carried by `trig_01XcGx7hFbKeZ1ygN7iD5kC2` (the Sun 11:11 AM note slot) | Sun 11:11 AM | **No file.** Since 2026-12-08: compares the nine in the Sunday lineup file to the starters in the fresh digest, notifies only if they differ, finding in the note's commit message (`lineup check: NINE IN | N NOT IN, notified | NO FILE, notified`). Replaces the retired `climb-sun-inactives-check` (never created, 2026-10-20) |
| 8 | `climb-mon-league-chat` | carried by `trig_01JysbKd4yNFPadzQyYs5cus` (the Mon 8:12 AM note slot) since 2026-12-08; `trig_011asoLjgydikQJHmhrrdN9V` still fires **Mon 8:00 PM** and re-reports the morning's file (writes it only if the morning did not) | **Mon 8:12 AM** | `docs/_decisions/2026-wkNN-mon-chat.md`. Low stakes; proves the whole pipeline weekly. Do by stays Monday kickoff, now twelve hours out instead of one minute |
| 9 | `climb-note` ×10 | see table below | scattered | `docs/_notes/YYYY-MM-DD-HHMM.md`. One line for the site's Notes page; also the data refresh |

Crons are stored with `CRON_TZ=America/New_York`, so they hold their ET times across the November DST change. The scheduler adds a few minutes of jitter.

### Superseded UI-created routines — Sean must disable these (not delete)
Created through the web UI, so no agent can edit or disable them. Each has an agent-owned replacement above with the same cron and the same bootstrap prompt. Until Sean disables them at https://claude.ai/code/routines, both fire; every decision task has a "Run once a week" guard so the second run finds the file, re-reports it, and exits without a notification.

| Old routine ID | Task | When (ET) | Replaced by |
|---|---|---|---|
| `trig_01SHaEx1ATL9aDyE6XhFifTt` | `climb-tue-weekly-column` | Tue 7:30 AM | `trig_01NP2S2aeEM1GwgzM8y4Wy88` |
| `trig_01CRESt3SMxaCi7UDBrQH7Uh` | `climb-tue-waiver-claims` (old 9:30 PM) | Tue 9:30 PM | `trig_0184wwSMn3B4bS7FWA3bGViJ` |
| `trig_0189zh2wC5LqTmQp38hrmVrn` | `climb-wed-post-waiver-review` | Wed 12:00 PM | `trig_019MBqLRvMRv7mxARWKR9N1H` |
| `trig_01TAsV5kXxdEprxHrxBiunGt` | `climb-thu-trade-scan` | Thu 8:00 AM | `trig_01NYdAjMEw3yt65PboXZ69eJ` |
| `trig_01XyQV9es4MXDvas42VTEFGj` | `climb-thu-tnf-check` | Thu 5:00 PM | `trig_01Y1HL1MH8UCR7zoxegPRh2y` |
| `trig_01CarVocM38YYE8nT6NtiTDa` | `climb-sun-final-lineup` | Sun 9:00 AM | `trig_01PGq4ypJNjDGe89MUT8zk9h` |
| `trig_01MQTa67SoWFDnjWPhyG2jFP` | `climb-mon-league-chat` | Mon 8:00 PM | `trig_011asoLjgydikQJHmhrrdN9V` |

Already disabled: the old daily `climb-note` (`trig_01Ed6DEgsJdd1c6mZYaDwZt1`, UI-created, `enabled: false` since 2026-09-20).

**Currently pending on Sean:** disable the seven routines in the table above. One-time.

### Waiver timing — settled 2026-11-17
Sleeper **runs waivers Wednesday 3:05 AM ET**: its own claim-queue label ("RUNS AT Wed 3:05 am", screenshot 2026-11-10) and the transaction screen for the Week 3 run both say so. The clears post **3:13-3:15 AM**: nine measured weeks of `status_updated` on `/league/<id>/transactions/<leg>`, Sep 16 to Nov 11, 3:13:21 to 3:14:41, the same wall-clock time across the DST change. Settings agree in shape (`waiver_day_of_week: 2`, `waiver_clear_days: 2`) but give no hour. Every waiver `Do by` says **3:00 AM ET**, the last minute a claim is certainly in the queue before the run. Kill condition in `data/ledger.md`.

The claims routine originally fired **Tue 9:30 PM**, leaving about five and a half hours to the run, essentially all of it overnight. Two weeks running the file was correct, on time, and never executed. The slot moved to **Tue 6:00 PM** to put the decision in front of Sean while he is awake, and `climb-tue-waiver-check` was added at **Tue 10:30 PM** as a last call with about four and a half hours left. The check is silent on success by design — an alarm that fires every week stops being an alarm. It is the model for any reminder routine the process review adds.

### The note slots
Ten a week at deliberately irregular hours, replacing the single daily noon run. Sean asked for the times not to be predictable and for a few more of them. All agent-owned.

| Routine ID | When (ET) |
|---|---|
| `trig_01JysbKd4yNFPadzQyYs5cus` | Mon 8:12 AM (also runs `climb-mon-league-chat.md`, since 2026-12-08) |
| `trig_01Rbh16rV7GGtnXbNj3DAW6Z` | Tue 11:07 AM |
| `trig_01K14YAWpCadEv4Xb33zovSQ` | Tue 2:33 PM |
| `trig_01J6B316LXhQzTYTY9iuNRUe` | Wed 9:23 AM |
| `trig_01K4XM6r2G82r7vFgrb8toQs` | Thu 1:36 PM |
| `trig_01U5gznM1Xa4SC2XXskZ7VaL` | Thu 7:52 PM |
| `trig_012e2YuQqNw56YknbUtAUq4M` | Fri 10:19 AM |
| `trig_01Su64LVwDWADmvhKQ2notdD` | Sat 12:28 PM |
| `trig_01TxD2AU5sWk3tjkgSY4XAFi` | Sat 4:47 PM |
| `trig_01XcGx7hFbKeZ1ygN7iD5kC2` | Sun 11:11 AM (also runs `climb-sun-lineup-check.md`, since 2026-12-08) |

### Constraint: who can edit which routine
A routine created through the web UI or HTTP API (`created_via: http_api`) cannot be edited by an agent: `update_trigger` refuses with *"Agents can only update routines they created."* As of 2026-09-23 every live routine is agent-owned, so the process review can edit crons, enable or disable routines, and create new ones, using the Claude Code Remote tools (`list_triggers`, `create_trigger`, `update_trigger`).

One gap remains. Routines created from a Claude Code session carry only the MCP connectors that session could pass through, and the 2026-09-23 session could pass none, so the routines it created (0, 1, 2b, 4–8) run with the built-in tools only. The routines created on 2026-09-20 (2, 3, and the ten note slots) do carry the Claude Code Remote connector. In practice: the process review (routine 0) can edit `tasks/` and this registry in every run, but can edit routines only when its session holds the Claude Code Remote tools. When it does not, it does the task-side half of a schedule change, logs the routine half here as **PENDING-TOOLS** with the exact cron and routine ID, and says so in its notification. If Sean re-creates routine 0 from the claude.ai routines UI with the Claude Code Remote connector attached, that gap closes (the routine itself then becomes UI-created and uneditable by agents, which is acceptable for the reviewer).

## Who changes what
- `tasks/`, this registry, and the routines' schedules and enabled state are changed by the process review only, at most two changes a week, each one commit, each with a kill condition logged in `data/ledger.md` under `## Process changes` and reverted by the next review if met. `tasks/LOCKED.md` lists what it may never alter.
- Nothing is deleted. Routines are disabled, files are emptied to a pointer, and git history is the archive.
- Sean's only recurring job is executing clipboard lines. His one-time job right now is the disable list above.

## Data the tasks depend on
- `scripts/pull_sleeper.py` writes `data/digest.md` and `data/digest.json`: rosters, standings with waiver position, this and last week's scores, transactions, trending adds and drops. Every routine runs it at the start of its run.
- `scripts/update_roster.py` regenerates the roster table in `OPS-MANUAL.md` and `docs/_data/roster.yml` for the site, with each player's acquisition (draft round and pick, or the week and transaction type) from Sleeper's draft and transaction history, and reports any rostered player missing a line in `docs/_data/notes.yml`.
- `.github/workflows/sleeper-pull.yml` runs about 45 minutes before every routine slot (UTC crons on odd minutes; they drift an hour earlier ET after the November DST change). It is the fallback when the cloud egress proxy blocks `api.sleeper.app`, which it did on the first test run.

## Bootstrap prompt (what the live routines contain)
> You are a scheduled Claude Code cloud routine with a checkout of the GitHub repo seanr87/gradient-ascent (default branch master). Run `git checkout master` and `git pull --rebase origin master`. Then read `tasks/COMMON.md` and `tasks/<task-id>.md` in that repo and carry them out exactly. They are the full, versioned instruction set for this run. If either file is missing, stop, report that, and send a push notification saying the run failed. The user is not present: do not ask questions, make reasonable choices and note them in the decision file.

Each replacement created on 2026-09-23 carries its predecessor's exact prompt (the same bootstrap with a one-clause summary of the task), so behaviour is unchanged.

## Checking on a run
From a Claude Code session: `/schedule list` shows the routines; the `RemoteTrigger` tool's `list_runs` and `get_run_log` show what a run did, and the Claude Code Remote `list_triggers` tool shows each routine's `last_run`. On the web, each routine page at https://claude.ai/code/routines lists its runs. A decision that is not on `origin/master` did not happen, whatever the run log says.

## Retired: desktop scheduled tasks
Six Claude Code desktop scheduled tasks (`climb-*`, in the Claude desktop app on Sean's machine) ran this cadence from 2026-09-08 to 2026-09-14. They are **disabled, not deleted**, so they can be re-enabled as a fallback. Do not run both systems at once; decisions would be committed twice.

## Change log
- 2026-12-15 — Process review (Wk 14), change 2 of 2: `tasks/climb-mon-league-chat.md` restricts the Monday-morning `## State` update to final results: a matchup with a Monday starter on either side is written as pending, and no record, seed, elimination or next opponent that depends on it is stated; a playoff opponent is read from the `winners_bracket` endpoint, not the digest's matchup line. Reason: the Dec 14 8:18 AM run wrote that Lost in the Land of Love had finished 7-7, that I was the 8 seed and that Umojan Protectorate was the Week 15 opponent, while Two Dumb Jaylens still had two Monday starters; they won 141.28-132.74, and the actual draw is the 7 seed against Princess Donut's Court. The 6:01 AM Tuesday digest also still named CorneliusJones as the Week 15 opponent from the pre-flip matchups endpoint. No routine change. Kill condition in `data/ledger.md` `## Process changes`.
- 2026-12-15 — Process review (Wk 14), change 1 of 2: `tasks/COMMON.md` adds a mandatory word count before every decision commit (an `awk | wc -w` line that excludes front matter and the clipboard; 400 or less, the column 900; cut Detail first). Reason: six decision files in Wk 11-14 exceeded the locked 400-word cap by 2 to 24 words (Wk 11 Tue 416 and Wed 419, Wk 12 Tue 402 and Sun 404, Wk 13 Wed 412 and Sun 424, Wk 14 Tue 422), and no task told the writer to count. The cap itself is unchanged (LOCKED item 4). No routine change. Kill condition in `data/ledger.md` `## Process changes`.
- 2026-12-08 — Process review (Wk 13), change 2 of 2: `climb-mon-league-chat` is carried out by the existing Monday 8:12 AM note routine (`trig_01JysbKd4yNFPadzQyYs5cus`, cron unchanged) via a hook in `tasks/climb-note.md`; the 8:00 PM routine (`trig_011asoLjgydikQJHmhrrdN9V`, unchanged) re-reports the morning's file under the existing guard. Row 8, task header, README. Reason: five Mondays of 0-2 minute margins to the 8:15 PM kickoff (Wk 13: file 8:13:56 PM), one confirmed late post (Wk 11), and the 7:00 PM cron move reverted today because no session has held `update_trigger`. No routine tools in this session, so the note slot is the vehicle. Kill condition in `data/ledger.md` `## Process changes`.
- 2026-12-08 — Process review (Wk 13), change 1 of 2: `climb-sun-lineup-check.md` added and carried by the existing Sunday 11:11 AM note routine (`trig_01XcGx7hFbKeZ1ygN7iD5kC2`, cron unchanged) via a hook in `tasks/climb-note.md`; row 7b. Reason: Wk 13's Sunday file called for Jeudy at WR2 and Roush at TE and neither reached Sleeper (the Wk 12 nine started untouched, first Sunday miss since Wk 7), and the lineup, unlike pending claims, is readable on the public API before lock, so the check verifies and is silent on success. No routine tools in this session, so no new routine; the note slot is the vehicle. Kill condition in `data/ledger.md` `## Process changes`.
- 2026-12-08 — Process review (Wk 13), revert: the 2026-11-24 move of `climb-mon-league-chat` to 7:00 PM ET (73f1bc0) is undone in `tasks/climb-mon-league-chat.md`, this registry and `README.md`. Kill condition met: the routine (`trig_011asoLjgydikQJHmhrrdN9V`) still fired at 8:00 PM on Dec 7, the third Monday, because no review session has held `update_trigger`; the header said 7:00 while the run came at 8:09. The header returns to 8:00 PM, which is what actually fires. Logged in `data/ledger.md` `## Process changes`.
- 2026-12-01 — Process review (Wk 12), change 2 of 2: `climb-thu-trade-scan` (`trig_01NYdAjMEw3yt65PboXZ69eJ`, cron unchanged, task file name unchanged so the routine prompt still resolves) repurposed from the trade scan to an **early-lock check** writing `docs/_decisions/2026-wkNN-thu-locks.md`. Reason: the trade deadline passed after Wk 11, so the slot had nothing left to say; Wk 12's 1:00 and 4:30 PM Thursday kickoffs sat behind the 5:00 PM call and needed an unscheduled second file (6dc1714); Wk 16 puts Buffalo (Bass) and the Rams (Mumpfield) on Friday Dec 25 and adds Saturday games, which no routine covered. Trade rules preserved in git history (62df36d). No routine change. Kill condition in `data/ledger.md` `## Process changes`.
- 2026-12-01 — Process review (Wk 12), change 1 of 2: `climb-tue-waiver-check` (`trig_01MvL5QMr7wPCL2RTfSqizRj`, cron unchanged) becomes a timed last call. Reason: pending claims are not exposed on Sleeper's public transactions endpoint (Wk 12: zero visible at 10:40 PM and 11:27 PM with all five confirmed filed by screenshot at 11:23 PM), so the verifying check alarmed on a false positive; the alarm nonetheless preceded the filing by 39 minutes, and Sean has filed after 10:30 PM in Wk 4, 9 and 12. Commit message finding is now `LAST CALL sent, N claims | NO CLAIMS, silent | NO FILE, notified`. No routine change. Kill condition in `data/ledger.md` `## Process changes`.
- 2026-09-07 — Initial registry: five decision tasks as claude.ai routines with one-paragraph prompts fetching raw digest URLs; weekly column planned.
- 2026-09-08 — Six desktop scheduled tasks added that commit directly. Instructions moved into `tasks/`. The five claude.ai routines were never disabled and kept running blind in parallel; their week 1 waiver output is what Sean executed on Sep 9, while the desktop review committed NO ACTION.
- 2026-09-14 — Consolidated on cloud routines. The five routines rewritten to the bootstrap prompt above with a repo checkout; column and league-chat routines created; `tasks/COMMON.md` adapted for the cloud (pulls Sleeper data directly, push notifications). Desktop tasks disabled.
- 2026-09-20 — Waiver claims moved to Tue 6:00 PM (`trig_01QKizipo66S7hwyTDEfDEo5`, agent-owned); `climb-tue-waiver-check` added at Tue 10:30 PM (`trig_01MvL5QMr7wPCL2RTfSqizRj`); daily note replaced by ten scattered slots; old daily note disabled by Sean.
- 2026-09-23 — Process review added at Tue 6:00 AM (`trig_01P3h3hypwwkUj5FDEaKWBHm`). Every UI-created routine re-created as agent-owned with the same cron and prompt: column `trig_01NP2S2aeEM1GwgzM8y4Wy88`, 9:30 PM waiver re-report `trig_0184wwSMn3B4bS7FWA3bGViJ`, Wed review `trig_019MBqLRvMRv7mxARWKR9N1H`, Thu trades `trig_01NYdAjMEw3yt65PboXZ69eJ`, Thu TNF `trig_01Y1HL1MH8UCR7zoxegPRh2y`, Sun lineup `trig_01PGq4ypJNjDGe89MUT8zk9h`, Mon chat `trig_011asoLjgydikQJHmhrrdN9V`. Seven old routines pending disable by Sean. Every decision task guarded against double-firing. Kill conditions in `data/ledger.md`.
- 2026-09-29 — Process review (no routine changes): `tasks/COMMON.md` adopts `data/correspondence.md`; `tasks/climb-thu-tnf-check.md` must paste a swap line for any Out or Doubtful starter. Logged in `data/ledger.md` `## Process changes`.
- 2026-10-06 — Process review: `tasks/climb-thu-trade-scan.md` makes trades opt-in (default NO ACTION, one proposal max, only to a manager who has replied). `tasks/climb-sun-inactives-check.md` added for Sun 11:30 AM ET; **PENDING-TOOLS** (this session held no `create_trigger`): create a routine with cron `CRON_TZ=America/New_York 30 11 * * 0` and the standard bootstrap prompt for that task file. Logged in `data/ledger.md` `## Process changes`.
- 2026-11-24 — Process review (Wk 11), change 2 of 2: `climb-tue-waiver-check` (`trig_01MvL5QMr7wPCL2RTfSqizRj`, cron unchanged) now commits its digest after the check with the finding in the commit message (`Sleeper digest <ts> · waiver check: ALL FILED | NONE FILED | PARTIAL | CANNOT VERIFY, notified | silent`). Reason: Wk 11's five claims were never filed and the repo holds no record of what the 10:43 PM check saw or sent. No routine change. Kill condition in `data/ledger.md` `## Process changes`.
- 2026-11-24 — Process review (Wk 11), change 1 of 2: `climb-mon-league-chat` moved to **Mon 7:00 PM ET** in `tasks/climb-mon-league-chat.md`, this registry and `README.md`. Routine half **PENDING-TOOLS** (no `update_trigger` in the review session): set `trig_011asoLjgydikQJHmhrrdN9V` to `CRON_TZ=America/New_York 0 19 * * 1`; Sean can do it at https://claude.ai/code/routines. Reason: Wk 7-10 margins of 2-5 minutes to the 8:15 PM Do by, then a confirmed late post in Wk 11 (file 8:15 PM, posted after kickoff). Kill condition in `data/ledger.md` `## Process changes`.
- 2026-11-17 — Process review (Wk 10): waiver timing settled (run 3:05 AM ET, clears 3:13-3:15, Do by stays 3:00 AM) across `tasks/COMMON.md`, `tasks/climb-tue-waiver-claims.md`, `tasks/climb-tue-waiver-check.md`, `tasks/climb-wed-post-waiver-review.md`, `OPS-MANUAL.md`, `README.md`, this registry and `data/ledger.md`. No routine changes. Logged in `data/ledger.md` `## Process changes`.
- 2026-10-20 — Process review (Wk 6): reverted the Sun 11:30 AM ET inactives check (kill date 2026-10-20 passed with no routine created; no `create_trigger` in any review session). `tasks/climb-sun-inactives-check.md` emptied to a pointer. Also reverted the 3:13 AM waiver time (commit b52872e): the Oct 14 clear was 3:14:06. Logged in `data/ledger.md` `## Process changes`.
