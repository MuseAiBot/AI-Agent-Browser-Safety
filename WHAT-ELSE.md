# What Else Can Be Done — Beyond the Repo and the Guardrails

**Date:** December 6, 2026
**Scope:** read-only research. No logins, no account access, no browser use, nothing posted.
**Context:** the repo exists, and guardrails were added to the owner's own Noble Spark browser the same night (see [GUARDRAILS-BUILT.md](GUARDRAILS-BUILT.md)). This file answers the next question: what else can be done about the problem, for a real setup — a phone as the main device, a Windows PC with no home Wi-Fi (online only via phone hotspot), and tight balances, so anything with a monthly fee has to earn its keep.

## Ranked recommendations

| # | Option | What it fixes | Cost | Needs from the owner |
|---|---|---|---|---|
| 1 | Muse for Chrome on the Windows PC | Removes the datacenter IP, headless fingerprint, fresh profile, and geo-mismatch signals entirely for signed-in work | Free | Install the extension on the PC, finish the intro, hotspot on |
| 2 | Lock down Muse browser permissions + harden Google recovery | Stops the VM browser ever auto-logging in again; makes the next lockout recoverable in minutes | Free | 5 minutes in Settings on the phone, once |
| 3 | Back up all of GitHub NOW while login still works + stick to the ticket plan | The flag hides the public side only; login and push still work today. If that window closes, 115 repos are at risk | Free | One backup session; verify the clones |
| 4 | Weekly unauthenticated flag-watch (curl only, no login) | Early warning if GitHub lifts, or if public pages change state | Free | None; a scheduled check |
| 5 | Google Takeout recurring export | If Google ever disables the account, Drive/YouTube data survives | Free | One setup on the phone |
| 6 | Formalize "Muse directs, he clicks" + browser takeover | The human-in-the-loop pattern that already works, written down so it is the default | Free | Nothing new; it is how Dec 6 already went |
| 7 | vidIQ + SocialBlade instead of Studio for numbers | Covers the analytics need without ever opening Studio | Already connected | Nothing; already in place |

## 1. Muse for Chrome on the Windows PC — the structural fix

The official Muse Chrome extension ("Muse from Meta", offered by Meta Platforms, Inc., announced Nov 20, 2026) puts Muse in Chrome's side panel on the user's own computer, working in the user's own Chrome with the sites they are already signed in to. Install link: https://muse.ai/chrome-extension. Needs Chrome 137+.

**Why it is the biggest fix.** Every signal that got him flagged disappears at once, because the browser is his: residential/mobile IP from his own connection, real device fingerprint, real cookies and history, real human input, no datacenter ASN, no headless Chromium, no fresh profile. The cloud browser's problem was never one setting; it was whose browser it was. This changes whose browser it is.

**Limits, stated plainly.**

- It only works for messages sent from that computer. It cannot be used from a phone, and Chrome on phones and tablets does not support extensions. If the owner messages mostly from a phone, this fixes signed-in work done in PC sessions, not phone sessions.
- The PC needs internet, and with no home Wi-Fi it is online only over the phone hotspot when it is turned on.
- It can touch any site the owner is logged into in that Chrome. Before connecting, log out of any site it must not touch (bank, carrier, payment accounts), and check Settings → Permissions for what it is allowed to do.
- It does not make scheduled automation safe. A Studio check run on a schedule from his own Chrome is still automation, just from a safer IP. Keep the reminder model: he asks in the moment, they do it together.

**Watch out for lookalikes.** "Muse AI Companion" and "Muse AI Assistant" in the Chrome Web Store are third-party products, not Meta's. The official one says "Offered by Meta", developer Meta Platforms, Inc.

## 2. Lock down Muse browser permissions + harden Google recovery — free, immediate

Two separate five-minute actions, both free, both prevent recurrence.

**A. Muse browser permissions.** In Muse, Settings → Connectors → Browser controls four things: visiting websites, downloading files, uploading files, and filling saved credentials, each Allow / Ask / Deny. The agent cannot change them; only the owner can. Setting **"filling saved credentials" to Deny** (or Ask) would have stopped the VM browser from ever auto-logging into anything on its own. This is the guardrail that already exists inside Muse and was never used.

**B. Google recovery hardening, on the phone, while the account is healthy.**

- Confirm the recovery phone is still set at myaccount.google.com → Security.
- Add a recovery email from a different provider (not another Gmail), so a Google-side problem does not take out both.
- Download 2-Step Verification backup codes and keep them offline (not in the phone alone).
- Add a passkey on the phone. Passkeys make sign-ins look consistent and are harder to phish.
- Note: changes to recovery info can take up to 7 days to take effect, so do this now, not during the next lockout.
- If locked out again: go to g.co/recover from a device signed in on before, on familiar Wi-Fi, VPN off, answer every question, use "Try another way" when stuck, and do NOT retry over and over (repeated failed attempts make recovery harder). Never pay anyone who claims they can unlock it. If the message says the account is disabled rather than just unverifiable, use Start Appeal from the sign-in page.

## 3. Back up all of GitHub NOW + stick to the ticket plan — urgent

**Why now.** The flag hides the public side only. Login and push still work today. That window is the only thing standing between the owner and losing 115 repos, and there is no promise it stays open. GitLab already mirrors the estate, but a verified local clone set had not been confirmed.

**What to do.**

- Clone (or verify existing clones of) every repo to local disk, plus the gists. Do it from his own device, not the VM browser.
- Verify the GitLab mirrors are current for the repos that matter most.
- Then leave it alone. Do not resume automation, do not create a new account, do not delete anything, do not file a duplicate ticket, do not switch the ticket to Appeal.

**Ticket #5081092 plan.** Filed Nov 30, status Open. Odds ~55% (range 50–60%). Milestones: Dec 7 (1 week, normal silence), Dec 28 (4 weeks, modal window for a first reply), Jan 25 2027 (8 weeks, far edge of normal, odds fall), May 30 2027 (6-month filing deadline). Next step: one concise comment on the ticket around Dec 7–10, adding the login detail as context (not as the single cause) and asking which activity triggered it; then silence until the ~Dec 28 escalation window. One escalation only if silent at Dec 28. If denied, one fresh Reinstatement filing referencing #5081092, never a reply into a closed ticket. Only GitHub Support can settle what triggered the flag.

## 4. Weekly unauthenticated flag-watch — early warning with zero login risk

A weekly scheduled check that does ONLY unauthenticated public checks with curl. No browser, no login, no session, so it cannot add risk score to anything:

- `GET api.github.com/users/Git-FED` — 404 while flagged, 200 when restored.
- `curl -I` on the GitHub Pages URLs — 404 while flagged.
- `curl` the public YouTube channel page — confirms the channel is still public.
- SocialBlade numbers as a cross-check.

If GitHub lifts, this is how it is found out within a week instead of by accident. This is safe precisely because it never authenticates: it reads the same public internet anyone can read.

## 5. Google Takeout recurring export — insurance against a disable

At takeout.google.com, select Mail, Drive, Photos, Contacts, Calendar (and YouTube data), choose "Export every 2 months for 1 year", deliver to a non-Google destination (Dropbox, OneDrive, or Box) so the copy lives outside Google. If Google ever disables the account, Google's own help says the owner *may* be able to download some data, and for some violations nothing at all. A standing export removes that gamble. Related: reduce dependence on "Sign in with Google" where a password or second account can replace it, since a disabled Google account takes every Google-login site down with it.

## 6. Formalize "Muse directs, he clicks" + browser takeover

This is not new. It is the pattern that already worked Dec 6: he signed into Studio himself and the session was fine; he created repos himself in the web UI and Muse filled them; he filed the GitHub ticket himself. The working shape is: Muse writes exact click-by-click instructions, he executes them on his phone or PC, he sends back screenshots or confirmation, Muse verifies through public pages or API. Worth writing down as the default so it is not re-decided each time:

- Signed-in work is his hands, Muse's eyes. Muse never holds or types his passwords.
- Browser takeover gives him manual control of the live browser from his phone (he clicks, types, and gets past a challenge himself). When a browser task stalls at a login or a bot check, offering him takeover is the documented move.
- Scheduled work never touches a signed-in account. Reminders only. That is the Dec 6 model and it stays.

## 7. vidIQ + SocialBlade instead of Studio for numbers

The analytics need does not require Studio. The vidIQ connector reads channel analytics; SocialBlade reporting already covers the channels daily/weekly/monthly. The reminder crons point at these, not at Studio. Nothing new to build; this is listed so the gap is visibly closed.

## Not recommended

**Residential / mobile proxy for the VM.** A residential IP would fix exactly one layer (the datacenter ASN) and leave the rest: headless Chromium fingerprint, rigid timing, no human input, fresh profile, direct-to-login navigation. Public guides are explicit that a residential IP with a script's fingerprint still gets caught, and that rotating IPs are worse for logins (geo mismatch reads as account takeover). Cost is real: roughly $0.49–8 per GB, static ISP IPs $2–5 per IP per month, about $3–12 per account per month, with plan minimums. The owner's phone already IS a trusted mobile endpoint for free; moving the browsing to his phone or PC gets all the layers at once for nothing. Verdict: do not buy a proxy.

**YouTube Data API.** Declined by the owner twice. Do not offer it again. vidIQ + SocialBlade (option 7) already cover the need.

**A "bot experiment" to test what flagged GitHub.** Ruled out: it proves nothing either way and risks flagging the backup bot account, which holds the forks of his important repos and the repo-creation fallback. Ask GitHub in the ticket which activity triggered it instead.

**Re-adding any killed YouTube job.** The 10 jobs are dead by his order. The reminder model replaces them. Never re-add without his explicit fresh order.

## What to do first, in order

1. **Today:** browser permissions (credentials fill → Deny) + Google recovery check on the phone. Five minutes, free, prevents recurrence.
2. **This week:** install Muse for Chrome on the Windows PC (hotspot on, log out of bank/carrier/payment sites first, finish the intro). This is the long-term home for signed-in work.
3. **This week:** full GitHub backup (verify local clones of all repos + GitLab mirrors) while login still works; send the one concise ticket comment Dec 7–10, then silence until Dec 28.
4. **Set and forget:** weekly unauthenticated flag-watch; Google Takeout recurring export.
5. **Ongoing:** reminder model + "Muse directs, he clicks" as the default; vidIQ/SocialBlade for numbers.

## Sources

- The Dec 6 research report this builds on (see RESEARCH.md)
- Muse browser docs (Muse for Chrome install link, "Use this browser", browser permissions, takeover)
- support.google.com/accounts/answer/7684753 — Avoid getting locked out of your Google Account (recovery phone/email, backup codes)
- builtwithmuse.com — Muse Chrome Extension guide (official "Muse from Meta", announced Nov 20 2026, Chrome 137+, lookalike warning)
