# Research — Why the Cloud Browser Gets Accounts Flagged

**Date:** December 6, 2026
**Scope:** read-only research from public sources. No logins, no account access, no browser use, nothing posted.
**Full report:** the findings here are drawn from `browser-safety-investigation/report-2026-12-06.md` (December 6, 2026). This file is the public version of that report.

## 1. The core finding: detection is a cumulative risk score

The core fact from every public source: detection is a risk score, not one flag. Each leaked signal adds weight; crossing a threshold gets you challenged, locked out, or silently flagged. No single fix (like hiding `navigator.webdriver`) makes an automated browser safe.

## 2. How detection works, layer by layer

![The three layers of detection](images/detection-layers.png)

### Network layer — checked before any page loads

- **Datacenter ASN / IP reputation.** Traffic from cloud hosting ASNs (AWS, DigitalOcean, Hetzner, etc.) scores higher than residential ISP or mobile carrier IPs. IP-intelligence services flag `is_hosting` (datacenter IP), `is_proxy`, `is_vpn`, `is_abuse` (recent abuse reports on that IP). A mobile user-agent arriving from a hosting IP is treated as near-certain bot traffic. Shared egress IPs are worse: the same IP is used by many unrelated users, so its abuse history is not yours.
- **TLS fingerprint (JA3) and HTTP/2 fingerprint.** Cipher suite order, extensions, and frame settings identify the client stack at the TCP handshake, before any JavaScript runs. Headless Chromium's TLS/HTTP2 signature differs from real desktop Chrome.
- **IP/geo inconsistency.** Real users log in from roughly one place and one device. An account that suddenly appears from a new city/country, a new device, and a datacenter IP at the same time stacks three signals at once. Google's own help pages say exactly this: sign-ins from a different location or device than normal trigger "suspicious sign-in prevented" blocks and extra verification steps.

### JavaScript / fingerprint layer

- **`navigator.webdriver === true`.** A W3C-standard property. Chrome sets it under `--enable-automation`, `--headless`, or `--remote-debugging-port=0`. It is the cheapest possible check and the first thing every evasion tool patches, so passing it proves nothing by itself.
- **Empty `navigator.plugins` / `navigator.mimeTypes`.** Real Chrome reports 3–7 plugins; headless reports 0. One-line detection.
- **Canvas / WebGL / audio fingerprint.** Headless and virtualized environments report software renderers like `Google SwiftShader` or `llvmpipe` instead of a real GPU, and return fixed or abnormal canvas/audio values.
- **Consistency checks.** The User-Agent must agree with Client Hints (`Sec-CH-UA-*`); a Chrome 90+ UA with no Client Hints is impossible. Detectors re-run probes inside Web Workers and iframes, where main-frame patches often don't reach.
- **CDP (Chrome DevTools Protocol) leaks.** Playwright/Puppeteer drive Chromium over CDP; injected init scripts leave globals, `//# sourceURL` markers in error stacks, and `Runtime.enable` side-effects a page can trip.
- **Missing human environment.** No cookies, no history, no cache on a fresh profile; default viewport sizes (800x600, 1280x720); no extensions, no real font list, no toolbar.

### Behavioral layer

- **Robotic input.** Scripts jump straight to DOM coordinates, click with no mouse movement, and type an 80-character password in 10 milliseconds. Real users pause, misclick, scroll at variable speeds.
- **Rigid timing.** Visits at exact intervals (every hour on the hour, every 30 minutes) are machine-shaped. Real usage is irregular.
- **Direct navigation.** Going straight to a login page or a specific endpoint with no referrer, no prior browsing, no dwell time looks like a scraper, not a person.
- **No human to step in.** When a site wants a one-time 2FA code or a CAPTCHA, a headless session on a server has no screen. It just fails, and repeated failures add to the risk score.

### Google's login risk engine specifically

Google runs every login through a real-time risk engine that weighs location, device, IP, and behavior against the account's normal history. Documented triggers: login from a country/city never used, IP tied to a botnet/datacenter/VPN exit node, a device never seen on the account, rapid-fire login attempts in sequence, unusual time-of-day patterns. Google's own support pages confirm the block happens before access, and repeated suspicious attempts push toward lockout and forced password reset. That matches what happened December 6: the saved password was rejected, Google demanded phone confirmation, and the password had to be changed.

### GitHub's spam flag specifically

Public reports and GitHub community discussions agree on the symptoms seen here: **profile returns 404 to unauthenticated visitors, collaborator invites fail with 422, Pages builds suppressed** — described as a shadowban/quarantine flag from automated spam-defense heuristics. Reported triggers:

- Creating many repositories in a short window.
- Posting the same comment/issue text across multiple repos.
- **Following or starring numerous repositories/users rapidly.**
- New-account bulk actions that match spam-bot patterns.
- **Using a data center VPN** (named explicitly in a GitHub community discussion as a trigger for this exact flag).
- API abuse rate limits also apply: rapid content creation, aggressive polling, many concurrent requests.

GitHub's Acceptable Use Policy names it directly: **"rank abuse, such as automated starring or following."** The prohibition targets inflating rank. Unfollowing removes signal rather than manufacturing it, so it is lower risk than mass following — but a mass unfollow run is still a bulk follow-graph change on an account already under scrutiny.

## 3. Which signals applied to this setup

| Signal | Applies here? | Why |
|---|---|---|
| Datacenter / shared egress IP | **Yes, strongly** | The VM's traffic goes through an egress proxy/forwarder on shared cloud infrastructure. Every site sees a datacenter ASN, not a residential ISP, and the IP is shared with other users. |
| Headless Chromium fingerprint | **Yes** | The cloud browser is a headless/automated Chromium. `navigator.webdriver`, empty plugins, SwiftShader WebGL, TLS/HTTP2 fingerprints, CDP leaks are all in play unless specifically mitigated, and mitigation is an arms race. |
| Fresh/empty browser profile | **Yes** | Ephemeral sessions with no cookies, history, or cache going straight to a login page look like a scraper. |
| Rigid repeated timing | **Yes, the worst one** | Studio was opened every hour, on the hour, for months, plus retention/analytics/titling jobs on fixed schedules. Perfectly regular visits from a new device/IP are exactly what risk engines score. |
| No human input signals | **Yes** | No mouse movement, no scrolling, no pauses, instant navigation and form fills. |
| IP/geo/device inconsistency | **Yes** | Real logins come from a phone in Boynton Beach, FL. The VM's logins come from a datacenter, a different device, and a different apparent location. |
| Automated login attempts | **Yes** | The Studio checks re-used a saved session and hit Google's sign-in flow repeatedly; when the session expired the browser sat at password pages. Repeated automated sign-in attempts are the classic credential-stuffing shape, even when the password is correct. |
| GitHub browser unfollow day | **Plausible** | The unfollow run combined a datacenter IP, a headless browser, and a bulk follow-graph change — three flag signals at once, on the same day the account went down. |

## 4. Safer patterns, ranked

1. **Official APIs instead of the browser — always first.** APIs are authenticated, rate-limited, and expected to be automated. The browser is for humans; the API is for machines. Same applies wherever an API exists (YouTube Data API for read-only stats exists, but note: even API use must stay within quotas and must never do bulk follow-graph actions).
2. **The person's own device browser for signed-in work.** When a site must be opened while signed in, the safest browser is the one on their phone or PC: residential/mobile IP, real device fingerprint, real cookies and history, real human input. The agent can direct and the person clicks; or a device browser session can be used with the person watching. The cloud browser should be treated as untrusted for signed-in work.
3. **Human-in-the-loop.** The person does the sign-in and the clicks; the agent only reads what the person shows or what is public. This is already the model that works: the owner signed into Studio himself on December 6 and the session was fine. Never let the agent hold or type passwords.
4. **On-demand only, never scheduled, for anything signed in.** The 9 reminder crons set December 6 are the right shape: a reminder tells the person, the person tells the agent, they do it together in the moment. No job should ever open a signed-in page on a timer.
5. **Reduce frequency and vary it.** If a check must happen, once a day at an irregular time beats hourly on the hour. Every repeated visit adds risk score.
6. **Never automate logins.** No saved-password sign-ins from the VM, no auto-reauth, no retrying a failed login. If a session is dead, stop and tell the person; they sign in themselves on their own device.
7. **Keep the cloud browser to public, signed-out reading.** Public pages, search results, and pages that don't need an account are low risk. The moment a login wall appears, stop.

## 5. What is NOT safe to do in a browser on these accounts going forward

- **Automated follow/unfollow on any platform, browser or API, at volume.** GitHub's AUP names automated following as rank abuse. The GitHub unfollow lane stays stopped forever. API-based follow lanes on other platforms carry the same class of risk and should stay at the owner's explicit direction only.
- **Repeated YouTube Studio visits from the cloud browser.** Killed December 6 and must stay killed. Studio checks happen only when asked for in the moment, and ideally from the owner's own device.
- **Bank, carrier, or financial logins from the VM browser.** The mechanism is real: banks use the same IP/fingerprint/behavior scoring, and a lockout on a bank account is far worse than on YouTube. Never open a bank, T-Mobile/Lyca, or payment account in the cloud browser. Plaid (API, read-only, already connected) is the safe route for balances.
- **Repeated sign-in attempts after a failure.** One failed login, stop. Retrying is what credential-stuffing detectors look for.
- **Any scheduled job that touches a signed-in account.** No exceptions. Reminders only.
- **Using the cloud browser to create accounts, authorize OAuth apps, or change security settings.** These are the highest-risk actions and the ones GitHub's spam flag explicitly blocks while flagged.

## 6. Verdict on the GitHub theory

**The theory:** the browser unfollow day caused the GitHub flag; the ~100,000 API follows had nothing to do with it.

**Honest verdict: the browser is a plausible trigger, possibly the tipping point — but the API following is NOT exonerated by public evidence, and the theory as stated ("following had nothing to do with it") does not hold up.**

For the browser side:

- The timing correlation is real and specific: weeks of API following with no flag, then the flag lands the same day the browser was first used for follow/unfollow.
- The browser run combined three documented flag signals at once: datacenter IP, headless/automated browser, bulk follow-graph change. GitHub community reports name data-center VPN use as a trigger for exactly this 404/422 shadowban pattern.
- Unfollowing alone is lower risk than following per the AUP, but a bulk unfollow from a flagged-looking session is still a bulk graph change.

Against the "following had nothing to do with it" half:

- GitHub's Acceptable Use Policy explicitly prohibits **"automated starring or following"** as rank abuse. Following ~100,000 users by automation is squarely the prohibited behavior, regardless of transport (API or browser). The API does not make it safe; it only makes it rate-limited.
- Public guidance on GitHub spam flags lists "following numerous users rapidly" as a trigger, with no API-vs-browser distinction.
- Spam detection is cumulative and pattern-based. An account that did 100,000 automated follows was already deep in risky territory; the browser unfollow day may simply have been the last straw that pushed the score over the threshold, not the sole cause.

**What would disprove or settle it:**

- GitHub Support's response to ticket #5081092, if it names the triggering activity. Support has full internal audit logs; only they can say which action tripped it.
- The exact flag date vs. the exact unfollow date: if the flag predates the browser unfollow run, the browser cannot be the cause.
- If the flag lifts while the API follow history stands and no browser use resumes, that weakens the browser-only explanation.

**Bottom line:** do not argue the theory with the owner — it is his read of his own timeline, and the browser unfollow lane stays stopped regardless. But do not adopt "the API following was safe" as a standing belief either. The safe operating conclusion is the same either way: no more bulk follow-graph automation in any form, no browser on GitHub ever, API only for reads and small writes, and let ticket #5081092 be the path back.

## Sources

- dev.to — "Why Headless Browsers Get Detected: A Technical Breakdown" — https://dev.to/imkyssa/why-headless-browsers-get-detected-a-technical-breakdown-12op
- blog.crawlex.net — "Headless Chrome detection: every tell from navigator.webdriver to missing codecs" — https://blog.crawlex.net/blog/headless-chrome-detection/
- clearcotelabs.com — "How automation gets caught, layer by layer" — https://www.clearcotelabs.com/research/how-automation-gets-caught-layer-by-layer
- macmyths.com — "How to Detect Headless Chrome" — https://macmyths.com/how-to-detect-headless-chrome-without-mistaking-automation-for-abuse/
- developers.soax.com — "Account Bans & Protection" — https://developers.soax.com/troubleshooting/account-bans-protection
- mostlogin.com — "Why Headless Browsers Still Get Detected Even When Using Proxies?" — https://www.mostlogin.com/industry/why-headless-browsers-get-detected-with-proxies
- cubicles.cloud — "Why headless browsers get blocked, and what fixes it" — https://cubicles.cloud/blog/why-headless-browsers-get-blocked
- support.google.com — "'Suspicious sign in prevented' email" — https://support.google.com/accounts/answer/6063333
- support.google.com — "Unusual sign-in location detected" — https://support.google.com/accounts/answer/2506340
- infinenetech.com — "Google Suspicious Sign-In Prevented" — https://infinenetech.com/blog/google-suspicious-sign-in-prevented-should-you-be-worried
- rithub.dev — "GitHub Account Flagged as Spam — How to Fix It" — https://rithub.dev/assets/seo/github-account-flagged-as-spam.html
- GitHub community discussion #214006 — public profile 404 / collaborator invites 422 — https://github.com/orgs/community/discussions/214006
- wpreset.com — "How to Stop GitHub from Flagging Your Account as Spam" — https://wpreset.com/how-to-stop-github-from-flagging-your-account-as-spam/
- GitHub Acceptable Use Policies — automated starring/following as rank abuse — https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies
