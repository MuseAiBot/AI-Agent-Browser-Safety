# AI Agent Browser Safety

![AI Agent Browser Safety](assets/hero.svg)


## What this is

A public record of what happens when an AI agent uses a cloud browser to sign in to real accounts, over and over, with no guardrails — and a set of rules and proposals so other people, and other agent builders, do not have to learn it the same way.

This is not a product. It is not a tool. It is education: a real incident, real research, real rules, and a concrete spec for what a safe agent browser should have looked like.

## Why it exists

On December 6, 2026, a working AI assistant setup lost two accounts in one day.

A Google account was locked out after months of hourly automated YouTube Studio checks from a cloud browser. The saved password was rejected, Google demanded phone confirmation, and the password had to be changed.

The same day, a GitHub account went publicly invisible — its profile returned 404 to visitors — after the cloud browser was used for the first time to do GitHub unfollowing, following weeks of about 100,000 automated follows done through the API.

The assistant's browser had no guardrails. Nothing warned before a repeated login. Nothing blocked a scheduled login to a signed-in account. Nothing said "this looks like a bot, stop." Nothing explained the risk at all.

The owner's words, that night: *"if we can't fix this at least we can fucking talk about this."* Even the smallest bit of education and worldwide knowledge is worth doing.

That is what this repo is.

![December 6, 2026 — the day two accounts went down](images/timeline-dec-6.png)

## The core finding

Detection is a cumulative risk score, not one flag.

A cloud browser stacks signals that a real person's browser does not:

- traffic from a datacenter / shared egress IP, not a home or mobile connection
- a headless Chromium fingerprint (`navigator.webdriver`, empty plugins, software GPU, TLS fingerprint)
- a fresh profile with no cookies, history, or cache
- rigid timing — the same check every hour, on the hour, for months
- no human input: no mouse movement, no pauses, instant form fills
- a new device, in a new place, signing in to an account whose real logins come from a phone in one town

No single one of those gets an account flagged. Together, over months, they push the score over the line. Then the account gets challenged, locked, or silently flagged.

The fix is not a better disguise. The fix is: do not use an automated browser to sign in to real accounts in the first place.

![The three layers of detection](images/detection-layers.png)

![How a risk score adds up](images/risk-score-stack.png)

## The short version of the safe pattern

1. **Official APIs first.** APIs are built to be automated. Browsers are built for humans.
2. **Signed-in work happens on the person's own device** — their phone or PC — or it does not happen.
3. **Human in the loop.** The person signs in and clicks. The agent reads what is public, or what the person shows it.
4. **On-demand only, never scheduled,** for anything signed in. Reminders, not automation.
5. **Never automate a login.** One failed login means stop, not retry.
6. **Cloud browser for public, signed-out reading only.** The moment a login wall appears, stop.

## What is in this repo

- [HOW-DANGEROUS.md](HOW-DANGEROUS.md) — start here after this page. The plain-language explainer: what "dangerous" actually means, why the score builds silently for months, what does NOT save you (hiding one fingerprint tell, a proxy, "but I used the API"), and what does. With diagrams.
- [INCIDENT-2026-12-06.md](INCIDENT-2026-12-06.md) — the timeline of what happened on December 6, 2026: the Google lockout, the GitHub flag, the 10 scheduled jobs that were killed, and the 9 reminder-only jobs that replaced them.
- [RULES.md](RULES.md) — the 8 browser rules now in force. Short, plain, and written to be copied.
- [RESEARCH.md](RESEARCH.md) — the full findings: how detection works layer by layer, which signals applied here, the safer patterns ranked, and an honest verdict on what caused the GitHub flag, with sources.
- [EXPOSURE-AUDIT.md](EXPOSURE-AUDIT.md) — the audit run the same night: every scheduled job checked, what was still live and risky (a daily Lyft login attempt, a daily visit to a login wall, one stale file that could re-arm the killed GitHub unfollow lane), and what was verified clean.
- [BROWSER-JOBS.md](BROWSER-JOBS.md) — the full inventory of scheduled jobs that automatically open the live browser: only 5 ever did. The kills that stand on the login rule are the 10 YouTube jobs, Lyft, and DeepSeek. Urban Dictionary was killed in error, restored the same night because it needs no login, then killed again ~22:29 on his order for token cost, not for breaking the rule. The 2 still live are test browsers on the FED-13 game page, which stay. Headline rule, his words: there is only one issue, the browser opening to things that require a login, AKA Google and GitHub. Plus every job that only *mentions* the browser but never opens it, the removals log, the daily read-only browser reminder, the distinction that calling a Cloudflare worker is an API call and not a browser visit, and the VM-reset point: on a machine that resets constantly, scheduled browser work cannot even complete regularly, so setting it up is counterproductive in the first place.
- [GUARDRAILS-BUILT.md](GUARDRAILS-BUILT.md) — what was actually built into the owner's own Noble Spark browser that night: financial hosts blocked outright, logins blocked unless confirmed in the moment, warnings, a visible log, a risk score, 33 tests passing. Plus the feedback draft to the Muse team (not filed).
- [WHAT-ELSE.md](WHAT-ELSE.md) — what else can be done, ranked: Muse for Chrome on his own PC, locking down browser permissions and hardening Google recovery, backing up all of GitHub while login still works, a weekly no-login flag watch, Google Takeout. And what is NOT recommended (residential proxy, re-adding killed jobs).
- [PROPOSED-GUARDRAILS.md](PROPOSED-GUARDRAILS.md) — a concrete, buildable spec for what a safe AI agent browser should have. These features do not exist today. They should.

![Dangerous pattern vs. safe pattern](images/safe-vs-dangerous.png)

## A note on the GitHub flag

This repo does not claim the browser alone caused the GitHub flag. The honest verdict, documented in [RESEARCH.md](RESEARCH.md), is: the browser unfollow day was plausibly the tipping point, but the ~100,000 automated follows were also against GitHub's Acceptable Use Policy — automated following is named rank abuse — and likely contributed. The flag was cumulative, not one cause. Only GitHub Support (ticket #5081092) can settle which action tripped it.

That honesty matters. If this repo blamed one thing and ignored the other, it would teach the wrong lesson.

## Who this is for

- Anyone running an AI agent that touches a browser.
- Anyone building agent browsers, agent runtimes, or agent platforms.
- Anyone who has been locked out of an account and wondered why.

If you build agent tools: the guardrails spec in this repo is yours to take. Build it. Ship it. The next person should get a warning before they lose an account, not a post-mortem after.

## License

MIT. See [LICENSE](LICENSE).
