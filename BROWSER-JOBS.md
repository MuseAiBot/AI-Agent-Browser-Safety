# Browser Jobs — The Full Inventory of Scheduled Jobs That Open the Live Browser

**Checked:** December 6, 2026 ~22:15 EST, from the live scheduled-job files (archived copies excluded).
**Why this file exists:** the owner asked for every single thing that automatically opens the browser, and said they all need to be killed. This is the complete answer — what actually opens the browser, what only *mentions* the browser, and what is already dead.

## The one rule

**"There is only one issue and it's you opening your browser to things that require a login. AKA Google and GitHub."**

That is the rule, in the owner's words (Dec 6 ~22:26 EST). One issue: the browser opening to anything that requires a login. Google and GitHub are the names. It covers anything with a sign-in — Lyft, DeepSeek, YouTube Studio, banks, carriers, payments, all of it. No-login public pages and calls to Cloudflare workers are outside it; they are not browser logins.

## Current state: complies

After the Dec 6 kills (10 YouTube jobs, Lyft, DeepSeek), nothing left auto-opens anything that requires a login. The FED-13 test browsers open the game page with no login, and the reminder crons open nothing at all. The daily browser reminder (daily ~09:53 EST) keeps checking that this stays true.

## Jobs that actually open the live browser

Only 5 jobs ever did. Two are killed and stay killed on the login rule (Lyft, DeepSeek). One was killed in error, restored the same night, then killed again for token cost, not for breaking the rule (Urban Dictionary — see its row below). Two are still live, and they stay (FED-13 test browsers — no login).

| Job | Schedule | What it does | State |
|---|---|---|---|
| daily-lyft-earnings-pull | Daily 06:00 | Browser-task login to the Lyft driver dashboard every morning. No saved Lyft login, so it failed at the sign-in wall 8 straight mornings. Same shape as the Studio pattern that got Google flagged. | **KILLED Dec 6, 22:13**, on the owner's order |
| daily-html-ideas-10-a-day | Daily | DeepSeek builds 10 HTML files in the browser at chat.deepseek.com. Blocked at the sign-in wall 8th straight day, never attempts a login. | **KILLED Dec 6, ~22:15**, on the owner's order |
| urban-dictionary-100-hourly | Daily 07:08 | Reads 100 Urban Dictionary definitions a day using the browser only. Public site, signed-out, no account, **no login required**. | **KILLED AGAIN Dec 6, ~22:29** — killed ~22:23 in error, restored ~22:26 (it never broke the login rule), then killed again ~22:29 on his order "kill all of this" after he asked whether it consumes a lot of tokens. It does: 100 pages plus a live browser task every morning, steady daily spend. 6,953 definitions read, 70 batches, letter A page 39 of 1,153 — about 190 years to finish at 100/day. The files (definitions.md, progress.md) are untouched, so it can resume where it stopped if he ever wants it back. |
| fed-13-live-playtest-6h | Every 6h | Plays the public FED-13 game page in a test browser to verify the build. No account, no sign-in. | Still live — stays |
| fed-13-upgrade-loop-10min | Every 5m tick | The game build loop, uses a test browser to play and verify. No account, no sign-in. | Still live — stays |

Why the two FED-13 jobs stay: they open a page that requires no login. That is the whole test. No login, no violation.

## Calling your own worker is not a browser visit

This distinction matters, and it was corrected Dec 6 ~22:24 EST:

**Calling your own Cloudflare worker is an API call. Going to YouTube Studio in a browser and signing in is a browser login. Not the same thing. Completely different.**

A curl or script call to a Cloudflare worker — the relay inbox, a memory-download reminder, API pings — is an API call to that infrastructure, not a browser visit. A "browser-style User-Agent" string in a curl call does not make it a browser job. That is just a text header on an API call.

So worker-endpoint jobs are not listed anywhere in this inventory, not even as false alarms. They were never browser jobs at all. The true live-browser jobs were only Lyft, DeepSeek, and Urban Dictionary — all three killed Dec 6. `browser.search` jobs are a search API too, not the live browser, and they stay out of the live-browser list for the same reason.

## Jobs that only mention the word "browser" but never open it

A search for "browser" across the scheduled jobs turns up many more hits. Almost all of them are false alarms. This is the filter, so nobody has to redo it:

- **The 9 YouTube reminder crons.** Each body explicitly says do NOT open a browser, do NOT log in, reminder only. They are the replacement for the killed Studio jobs.
- **never-forget-verification-5m.** Mentions the browser unfollow lane only to forbid it forever.
- **muse-forum-scan-3h, reddit-deep-dive-hourly, the three museai-social daily news jobs, florida-events-morning-briefing, hourly-weather-report.** All use `browser.search`, a search API, not the live browser.
- **gitlab-snippets-3x-daily, no-login-blast-daily-github, daily-side-chat-repo-scan, fork-resume-progress-check.** Bodies say API only, or never use the browser on GitHub.
- **hourly-unapproved-actions-report.** Audits browser actions taken, does not take any.
- **chime-records-hourly-refresh.** Reads a side chat named "Open Chime in browser". Opens nothing.

## Already dead

- **github-unfollow-browser-resume-after-limit.** Stale runonce file dated Nov 26, 23:45. No live schedule, cannot fire. Its body would have resumed the killed GitHub browser unfollow lane.
- **fed-13-pages-deploy-retry.** Spent runonce, Nov 25.
- **vm-security-protocols-reminder.** Spent runonce, Oct 18.
- **All 10 YouTube Studio jobs.** Killed Dec 6, 21:44. Only archived copies remain.

## Removals log

| When | What | Whose order |
|---|---|---|
| Dec 6, 21:44 | All 10 YouTube Studio jobs killed (only the monthly bill reminder kept) | "kill all YouTube scheduled tasks except for the bill one" |
| Dec 6, 22:13 | daily-lyft-earnings-pull killed | Owner's order to kill everything automatically opening the browser |
| Dec 6, ~22:15 | daily-html-ideas-10-a-day killed | Same order |
| Dec 6, ~22:23 | urban-dictionary-100-hourly killed | Killed in error — it requires no login, so it never broke the rule. |
| Dec 6, ~22:26 | urban-dictionary-100-hourly restored | Cron re-added from the archived definition, same body, next run Mon Dec 7 07:26 EST. |
| Dec 6, ~22:29 | urban-dictionary-100-hourly killed again | His order "kill all of this" — token cost, not the login rule. Files untouched, resumable. |

## Daily browser reminder — the standing check

A new daily job, **daily-browser-reminder**, runs daily ~09:53 EST. Each run it greps the live scheduled-job files for any job opening the live browser and reports to the main chat — or confirms none is running.

It opens no browser and logs in nowhere. It is a read-only audit. Its whole job is to make sure a browser job never quietly comes back.

## The VM-reset point — a structural reason, not just a safety reason

In the owner's words, December 6 ~22:14 EST:

The VM resets constantly, so no automated browser task can even complete regularly anyway. Setting them up is extremely counterproductive in the first place. He said the assistant should have known that — which is ridiculous, and he had to tell them that.

Keep that point intact, because it matters beyond the Dec 6 incident: even if the browser were perfectly safe, scheduling browser work on a machine that resets constantly is broken by design. The tasks die mid-run, the sessions die with them, and the setup keeps failing in ways that look like account problems. Never scheduling browser work is not only the safe choice. It is the only choice that works at all on this machine.
