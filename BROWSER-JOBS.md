# Browser Jobs — The Full Inventory of Scheduled Jobs That Open the Live Browser

**Checked:** December 6, 2026 ~22:15 EST, from the live scheduled-job files (archived copies excluded).
**Why this file exists:** the owner asked for every single thing that automatically opens the browser, and said they all need to be killed. This is the complete answer — what actually opens the browser, what only *mentions* the browser, and what is already dead.

## Jobs that actually open the live browser

Only 5 jobs do. Two are now killed. Three are still live, and all three are public, signed-out, no account, no sign-in.

| Job | Schedule | What it does | State |
|---|---|---|---|
| daily-lyft-earnings-pull | Daily 06:00 | Browser-task login to the Lyft driver dashboard every morning. No saved Lyft login, so it failed at the sign-in wall 8 straight mornings. Same shape as the Studio pattern that got Google flagged. | **KILLED Dec 6, 22:13**, on the owner's order |
| daily-html-ideas-10-a-day | Daily | DeepSeek builds 10 HTML files in the browser at chat.deepseek.com. Blocked at the sign-in wall 8th straight day, never attempts a login. | **KILLED Dec 6, ~22:15**, on the owner's order |
| urban-dictionary-100-hourly | Daily 07:08 | Reads 100 Urban Dictionary definitions a day using the browser only. Public site, signed-out, no account. | Still live |
| fed-13-live-playtest-6h | Every 6h | Plays the public FED-13 game page in a test browser to verify the build. No account, no sign-in. | Still live |
| fed-13-upgrade-loop-10min | Every 5m tick | The game build loop, uses a test browser to play and verify. No account, no sign-in. | Still live |

Kill-or-keep on the three still-live jobs is the owner's pending call. They touch no account and no sign-in, which is why they were not killed with the other two.

## Jobs that only mention the word "browser" but never open it

A search for "browser" across the scheduled jobs turns up many more hits. Almost all of them are false alarms. This is the filter, so nobody has to redo it:

- **The 9 YouTube reminder crons.** Each body explicitly says do NOT open a browser, do NOT log in, reminder only. They are the replacement for the killed Studio jobs.
- **never-forget-verification-5m.** Mentions the browser unfollow lane only to forbid it forever.
- **muse-forum-scan-3h, reddit-deep-dive-hourly, the three museai-social daily news jobs, florida-events-morning-briefing, hourly-weather-report.** All use `browser.search`, a search API, not the live browser.
- **daily-memory-download-reminder, new-relay-10m-check.** curl with a browser-style User-Agent, not the browser.
- **muse3-problem-watch.** API pings only.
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

## Daily browser reminder — the standing check

A new daily job, **daily-browser-reminder**, runs daily ~09:53 EST. Each run it greps the live scheduled-job files for any job opening the live browser and reports to the main chat — or confirms none is running.

It opens no browser and logs in nowhere. It is a read-only audit. Its whole job is to make sure a browser job never quietly comes back.

## The VM-reset point — a structural reason, not just a safety reason

In the owner's words, December 6 ~22:14 EST:

The VM resets constantly, so no automated browser task can even complete regularly anyway. Setting them up is extremely counterproductive in the first place. He said the assistant should have known that — which is ridiculous, and he had to tell them that.

Keep that point intact, because it matters beyond the Dec 6 incident: even if the browser were perfectly safe, scheduling browser work on a machine that resets constantly is broken by design. The tasks die mid-run, the sessions die with them, and the setup keeps failing in ways that look like account problems. Never scheduling browser work is not only the safe choice. It is the only choice that works at all on this machine.
