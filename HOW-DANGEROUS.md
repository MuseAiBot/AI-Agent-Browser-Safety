# How Dangerous Is an Agent Browser, Really?

Short answer: dangerous enough to take your accounts away, quietly, over months, with no warning — and the danger is not a bug. It is what the browser is.

This page filters everything learned on December 6, 2026 into one plain explanation. If you only read one file in this repo besides the README, read this one.

## What "dangerous" means here

Not "a hacker gets in." The browser is not hacked. The danger is that Google, GitHub, Lyft, your bank — every site with a login — runs a risk check on every sign-in, and an automated cloud browser fails that check in almost every way at once.

The result is not an error message. It is:

- **Locked out.** Google rejects your password, demands phone confirmation, and you have to change the password to get back in. That happened December 6.
- **Flagged and invisible.** GitHub marks the account as spammy. Your profile returns 404 to the public. Collaborator invites fail. Pages builds stop. You can still log in — but the public side of your work is gone. That also happened December 6.
- **Worse on a bank.** The same scoring applies to banks and carriers. A lockout there does not cost you a video channel. It costs you your money.

## Why it happens: the score

Detection is a cumulative risk score, not one flag. Each signal adds weight. Cross the line and you get challenged, locked, or silently flagged.

![How a risk score adds up](images/risk-score-stack.png)

The setup that got flagged scored on every line:

| Signal | Why it fires on a cloud browser |
|---|---|
| Datacenter / shared egress IP | The traffic comes from cloud hosting, not a home or mobile connection, and the IP is shared with other users. Its abuse history is not yours. |
| Headless Chromium fingerprint | `navigator.webdriver`, empty plugins, a software GPU, a TLS fingerprint that is not real Chrome. |
| Fresh profile | No cookies, no history, no cache. Every visit looks like a stranger walking straight to the login page. |
| Rigid timing | The same check every hour, on the hour, for months. Real people are irregular. Machines are exact. |
| New device, new place | Your real logins come from your phone in one town. The browser logs in from a datacenter, a different device, a different place. |
| Repeated sign-in attempts | The session expires, the browser hits the password page again, and again. That shape is what credential-stuffing detectors look for — even when the password is right. |

![The three layers of detection](images/detection-layers.png)

## The part people get wrong: "it worked for months"

"It worked for weeks" is not proof it is safe. It is proof the score had not crossed the line yet.

The Studio checks ran hourly for months. Nothing warned. Nothing slowed down. Then, in one evening, Google locked the account and GitHub flagged it. A risk score builds silently and then crosses a line in a day. There is no warning shot you can count on.

![The day it crossed the line](images/timeline-dec-6.png)

## What does NOT save you

These are the fixes people reach for first. None of them fixes the problem, because the problem is the sum of all three layers, not one tell.

- **Hiding `navigator.webdriver`.** Fixes one line in the fingerprint layer. The network and behavior layers still score. Evasion tools patch the cheapest check first, so passing it proves nothing.
- **A residential or mobile proxy.** Fixes exactly one layer (the datacenter IP) and leaves the rest: headless fingerprint, rigid timing, no human input, fresh profile, direct-to-login navigation. Rotating IPs is worse for logins — a changing location reads as account takeover. And it costs real money every month for one layer of cover. Your own phone already is a trusted mobile endpoint, for free.
- **"But I used the API."** The API does not make bulk automation safe. GitHub's Acceptable Use Policy names automated following as rank abuse, with no API-vs-browser distinction. About 100,000 automated follows through the API were part of the same cumulative flag. The API only makes it rate-limited.
- **"But I only unfollowed."** Unfollowing removes signal instead of manufacturing it, so it is lower risk than following — but a bulk unfollow from a flagged-looking browser session is still a bulk change to the follow graph, on an account already under scrutiny.
- **"It never logged in, it just hit the sign-in wall."** Presenting an automated browser to a login page every day still scores. A daily job that fails at the sign-in wall 8 mornings in a row is the same shape as the Studio pattern — the site sees the same datacenter browser knocking on its auth flow, successful login or not.

## What actually saves you

![Dangerous pattern vs. safe pattern](images/safe-vs-dangerous.png)

1. **Official APIs first.** APIs are built to be automated. Browsers are built for humans. (And even API use has limits — never bulk follow-graph actions.)
2. **Your own device browser for signed-in work.** Your phone or PC: real IP, real fingerprint, real cookies and history, real human input. Every flag signal disappears at once, because the browser is yours.
3. **You sign in and click.** The agent directs, you execute. It never holds or types your passwords.
4. **On-demand only, never scheduled.** A reminder tells you, you say go, you do it together in the moment. No job ever opens a signed-in page on a timer.
5. **One failed login = stop.** Never retry. Retrying is the credential-stuffing shape.

The full version of this list is the 8 rules in [RULES.md](RULES.md). The proof that the danger was real, and how far it reached, is the [exposure audit](EXPOSURE-AUDIT.md). What was actually built the same night to stop it happening again is in [GUARDRAILS-BUILT.md](GUARDRAILS-BUILT.md). What a safe agent browser *should* have is the spec in [PROPOSED-GUARDRAILS.md](PROPOSED-GUARDRAILS.md).

## The one-sentence version

An agent browser that signs in to your accounts on a schedule will eventually look exactly like a bot to the sites that guard those accounts — because, from their side of the connection, that is what it is.
