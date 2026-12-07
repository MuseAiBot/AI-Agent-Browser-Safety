# Exposure Audit — What Else the Automation Had Touched

**Date:** December 6, 2026 (~22:00 EST)
**Method:** read-only. Every scheduled job definition was read (180 goal cron files, 138 enabled, plus 85 scheduler files) and every body was searched for browser, login, Studio, and sign-in patterns. No logins, no account access, no browser use, nothing posted, nothing changed.
**Question it answers:** after Google locked the account and GitHub flagged it, what else had the automation touched — and what was still live?

**Update, Dec 6 ~22:23–22:29 EST:** job #7 below, urban-dictionary-100-hourly, was killed after this audit ran, restored ~22:26, then killed again ~22:29. It requires no login, so it never broke the only rule — anything that requires a login should not ever be automatically opened. The re-kill was for token cost (100 pages plus a live browser task every morning), not the rule. Its files are untouched, so it can resume where it stopped. The audit stands as a record of what was live at ~22:00; the current state is in [BROWSER-JOBS.md](BROWSER-JOBS.md).

## Still-live risky jobs

| # | Job | Risk | What it does | What to do |
|---|---|---|---|---|
| 1 | Daily Lyft earnings pull (daily 06:00) | **HIGH** | Browser-task login attempt to the Lyft driver dashboard every morning. No saved login, so it fails at the sign-in wall — 8 straight failed mornings. Same shape as the Studio pattern. | Convert to a reminder or kill it. Do not keep a daily browser login attempt running against an account someone drives for a living. |
| 2 | Daily HTML ideas (every 24h) | **MEDIUM** | Daily browser visit to a chat AI site that requires sign-in. Blocked at the sign-in wall 8 straight days. Never attempts a login, but it is a daily automated visit to a login-required page. | Convert to a reminder, or leave it failing closed — but the daily visit itself is the exposure. |
| 3 | GitHub browser unfollow resume (stale runonce, dated Nov 26) | **HIGH if ever re-fired** | A leftover scheduled file whose body resumes the GitHub *browser* unfollow lane. The lane was killed Nov 30 by direct order. The date is past so it should not fire again — but the file must not exist. | Remove it. This was the single most dangerous leftover file in the audit. |
| 4 | NSFW follow check (hourly) | LOW, stale body | Watches two follow lanes that are both finished since Dec 3, but its body still calls them LIVE and would restart them if it misread a stale log. | Fix the body to mark them complete. Do not kill the job. |
| 5 | Social media report (hourly) | LOW, stale body | Still names finished lanes as the live ones; the actual live lane (Bluesky TechCrunch) is not in the body at all. Report-only, no restarts, no logins. | Fix the body so reports are built on the real map. |
| 6 | Bluesky TechCrunch follow lane (daily 06:00) | **MEDIUM, API not browser** | ~101,000 API follows and counting. API route, not browser, and under explicit order — leave alone. But name the risk: bulk follow automation is the behavior GitHub's rules name as rank abuse; Bluesky could apply the same logic. | Leave alone. No action without a fresh order. |
| 7 | Urban Dictionary (daily) | LOW | Live browser, but public signed-out pages only, no account. The only remaining daily live-browser job that is allowed under the rules. | Leave alone. |

## Verified clean

- **No live job opens a bank, carrier, or payment login in any browser.** Money access is read-only API only.
- **No live job opens a Google sign-in page.** All 10 YouTube jobs are gone.
- **No live job uses the browser on GitHub.**

## Google / YouTube — killed, verified gone

All 10 YouTube scheduled jobs were removed Dec 6 ~21:44. Verified: none of the 10 job IDs exists in any live scheduler file. The only copies are archived files. Kept: the monthly YouTube bill reminder (reminder text only, no Studio).

What the automation did before the kill: hourly Studio checks every hour on the hour for months (review, retention, analytics, titling, channel audits, stats graphs, dead-video review, video progress), all through the cloud browser on the same Google session. Sessions expired repeatedly; the owner signed in himself multiple times; Dec 6 the saved password was rejected, phone confirmation was demanded, and he had to change the password.

Replaced by 9 reminder-only jobs. Their bodies are reminder text only — no browser, no login, no work. Safe by design.

Other Google touch, still live: the daily calendar update writes events via the **Calendar API**, not the browser. Safe route, leave alone.

## GitHub — browser use dead, one stale file left, API writes continue

- **Browser unfollow lane: killed Nov 30, never resume.** It unfollowed 1,692 people on Nov 26 before GitHub started silently rejecting unfollow clicks. The flag landed the same day.
- **API follows (history, not live):** follow batches finished Dec 4. No live GitHub follow job.
- **API writes, still live:** a daily GitHub update job writes to repos through the API connector, guardrailed (never delete repos/files/code, never edit workflows, never push binary, never create a repo without a separate ask). API route, not browser. Leave alone — but note that if GitHub tightens the flag, this is the job that would start failing.
- **Daily backup dump, still live but blocked:** a daily clone/push to the backup bot account has been blocked 25 straight runs by a system execution check, so it never actually pushes. Leave alone.

## Banks, carriers, payments — no browser logins anywhere

No live job opens a bank, carrier, or payment site in any browser, and none ever did on a schedule. Balance checks run through the Plaid API (read-only). Toll and carrier items are reminders only — one line telling the owner to check it himself. This is the direct answer to the fear of a bank lockout: there is no live browser banking exposure to fix, and the API stays the money route.

## Historical one-off browser exposures (already happened, no live job)

For completeness — the browser sign-ins and account touches that already occurred and cannot be undone by killing a job:

- **Nov 22:** GitHub sign-in via browser (one email rejected; the owner signed in himself); backup-mirror pull requests merged via browser after he signed in with password + 2FA.
- **Nov 26:** GitHub browser unfollow lane, 1,692 unfollows, rate-limited; flag landed the same day.
- **Nov 28–Dec 4:** Studio titling and publishing runs in the cloud browser (he signed in himself each time a session expired).
- **Nov 29:** Toll-account browser check, read-only, no sign-in.
- **Nov 30:** A GitHub Pages site opened in the cloud browser (closed the same night after he called it out).
- **Dec 1:** Studio questions in the browser; sign-in wall, he signed in himself.
- **Dec 4:** A database OAuth browser task (died, app never created).
- **Dec 6 morning:** A legal-case browser task died waiting on his sign-in; forensic recovery confirmed nothing was sent.
- **Dec 6 evening:** A video-performance research browser task stopped at the Google password page (saved password dead); full channel analytics later that night, read-only, after he changed his password and signed in himself.
- **Ongoing:** Daily chat-AI browser checks hitting the sign-in wall (see job #2 above).

## Recommendations from the audit

1. **Remove the stale GitHub unfollow resume file.** One removal; verify it is gone. The only leftover that could re-arm the killed browser unfollow lane.
2. **Convert the Lyft earnings pull to a reminder** (same model as the 9 YouTube reminders). Do not re-ask for sign-in.
3. **Convert the daily HTML-ideas job to a reminder**, or leave it failing closed — but stop the daily browser visit to a login wall if not wanted.
4. **Fix the two stale bodies** (NSFW follow check, social media report) so they name the live lanes correctly.
5. **Leave everything else alone.** The Bluesky follow lane, the multi-platform blog auto-post, the GitHub daily update, the Plaid balance checks, and the game playtests are all API or artifact routes under explicit orders; their risk is platform-automation risk, not browser-login risk, and killing them would break ordered work.
6. **No bank/carrier action needed.** There is no live browser banking exposure to fix.

*Source: the full audit run Dec 6, 2026 ~22:00 EST. Internal scheduler paths and account balances have been left out of this public version; the findings and job names are unchanged.*
