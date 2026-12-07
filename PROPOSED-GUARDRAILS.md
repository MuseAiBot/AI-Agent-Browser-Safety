# Proposed Guardrails — What a Safe AI Agent Browser Should Have

**Status:** proposal, December 6, 2026. None of these features exist in the agent browser that caused the December 6 incident. That is the point.

The incident in [INCIDENT-2026-12-06.md](INCIDENT-2026-12-06.md) happened because the browser had no guardrails at all: nothing warned, nothing blocked, nothing explained the risk, nothing logged the attempt in a way anyone would notice. A safe agent browser should make the dangerous action hard and the safe action easy. This spec is concrete and buildable, not vague. Any agent platform can take it.

## Design principles

1. **The browser is a shared, datacenter, headless environment.** It should behave like one — cautious by default — not pretend to be a person's laptop.
2. **Signed-in actions are the dangerous class.** Public reading is low risk. Anything behind a login is high risk and gets the guardrails.
3. **The human decides, the agent proposes.** The agent should never silently sign in, retry a login, or run a signed-in job on a timer.
4. **Every guardrail failure should be visible.** A blocked action should say why, in plain language, and what the safe alternative is.

## 1. Warn before a repeated login attempt

**What:** before the browser signs in to any account, show a warning card to the user (or, in a scheduled run, stop and ask) when any of these is true:

- this account has been signed in to from this browser before in the last 30 days
- the sign-in is happening on a schedule, not because the user asked in this moment
- the site is a high-value account (Google, GitHub, bank, carrier, payment, email)

**Warning text, plain language:** "This browser signs in from a shared datacenter IP with a headless fingerprint. Repeated sign-ins from here can get this account locked or flagged. Sign in on your own device instead, or continue only if you accept the risk."

**Buildable as:** a pre-action hook keyed on URL patterns for login pages + a per-account sign-in counter stored with the session. No new infrastructure beyond what the browser already records.

## 2. Block scheduled logins to signed-in accounts

**What:** a scheduled job, cron, or recurring task must not be able to open a page that requires a signed-in session, or to trigger a sign-in flow. The scheduler refuses the run before the browser opens.

**Rule:** if the job's target URL is on the signed-in list (any Google sign-in / Studio / Gmail / Drive page, GitHub, any bank/carrier/payment domain), the run is refused with: "Scheduled sign-in blocked. Use a reminder instead: remind the user, and do the check together in the moment."

**Buildable as:** a scheduler-side allowlist/denylist check on the job's target domains, enforced before launch. The December 6 fix — replacing 10 automated jobs with 9 reminder-only crons — is the manual version of this rule. The guardrail makes it automatic.

## 3. Require explicit per-login approval

**What:** every sign-in from the agent browser requires the user's explicit approval for that specific login, in that moment. A standing "sign in whenever needed" permission does not exist.

**How it works:**

- The agent requests a login; the user sees a card: site, account, why it is needed, and the risk note from guardrail 1.
- Approval covers that one login only. It expires when the session ends.
- No approval is ever carried over to a scheduled run.

**Buildable as:** the existing approval-card flow, extended so login actions are a distinct approval type with no "always allow" option.

## 4. Show a risk score before acting

**What:** before a signed-in browser action, compute and display a simple risk score from signals the browser already knows:

| Signal | Points |
|---|---|
| Datacenter / shared egress IP | +3 |
| Headless / automated fingerprint | +2 |
| Fresh profile (no cookies/history) | +2 |
| Scheduled / repeated timing (same time, 3+ runs) | +3 |
| New device/IP vs. the account's normal logins | +2 |
| Previous failed login on this account (last 7 days) | +3 |

**Display:** 0–4 low (green), 5–8 medium (amber, warn), 9+ high (red, block unless the user explicitly overrides in the moment). The score, and which signals fired, are shown on the approval card — not hidden in a log.

**Buildable as:** a scoring function over data the runtime already has (IP class, browser flags, profile age, job schedule, login history). The thresholds are a starting point; the point is that the score exists and is visible.

## 5. Rate-limit and vary visit timing

**What:** the browser runtime enforces, for any signed-in domain:

- a minimum gap between visits (for example, no more than 1 signed-in visit per domain per day unless the user orders otherwise in the moment)
- jitter on any repeated visit — never the same minute, never a perfect interval
- a hard cap on sign-in attempts per account per day (for example, 3), after which the browser refuses and tells the user to sign in on their own device

**Buildable as:** a per-domain visit log + a scheduler that adds random jitter (for example, ±30 minutes) to any recurring browser task, and refuses to run a task that would break the minimum gap.

## 6. Refuse bank, carrier, and payment logins

**What:** the cloud browser refuses, unconditionally, to open a login page for a bank, mobile carrier, or payment provider. No override, no per-login approval, no scheduled exception.

**Why:** a lockout on a bank account is far worse than on YouTube, and the same detection signals apply. Balances and account state belong to API routes (for example Plaid, read-only), not a browser.

**Buildable as:** a hardcoded denylist of bank/carrier/payment login domains, checked before navigation, with the refusal message naming the safe alternative ("Use the API / check on your own device").

## 7. Log every login attempt visibly

**What:** every sign-in attempt from the agent browser is written to a visible, per-user login log that the user can open at any time:

- timestamp, site, account, whether it succeeded or failed, whether it was scheduled or on-demand, and the risk score from guardrail 4
- failed logins are highlighted; 2 failures on the same account in 7 days triggers a banner: "This account has failed logins from the agent browser. Stop using the agent browser for it."

**Buildable as:** an append-only log file / dashboard backed by data the browser already emits. The December 6 incident was discovered only when the owner was locked out — a visible log would have shown months of hourly sign-ins building up.

## 8. One failed login = stop (enforced, not advised)

**What:** after one failed login on an account, the browser runtime blocks any further login attempt to that account for 24 hours, and blocks re-adding a scheduled job that touches it. Only the user, in the moment, can lift the block — and lifting it still requires the per-login approval from guardrail 3.

**Buildable as:** a per-account failure flag with a timestamp, checked by the same pre-action hook as guardrail 1.

## 9. Separate profiles: public reading vs. signed-in work

**What:** the agent browser runs in two modes, and they do not share state:

- **Public mode (default):** signed-out reading of public pages. No saved sessions, no passwords, no login capability at all.
- **Signed-in mode:** only entered when the user explicitly approves a specific login (guardrail 3), only for that session, and the session is destroyed when the task ends.

A scheduled job can only ever run in public mode.

**Buildable as:** two browser profile configurations, with the scheduler hard-wired to public mode.

## 10. Tell the user what the browser is

**What:** the browser UI — and any agent message that mentions browser work — states plainly, in one line, what it is: "Cloud browser: shared datacenter IP, headless, no human input. Not your device."

No agent should ever describe cloud-browser sign-in work as if it were the user sitting at their own computer. The framing is part of the safety.

---

## What "done" looks like

A user setting up an hourly Studio check in a safe agent browser would see, in order:

1. The scheduler refuses the signed-in schedule and offers a reminder instead.
2. If they insist on a one-off check, they see a risk score (high) and a warning card, and approve that one login only.
3. The login is logged visibly, with its score.
4. If it fails once, the browser stops and tells them to sign in on their own device.

None of that existed on December 6, 2026. All of it is buildable with data the runtime already has. That is the whole proposal: make the dangerous thing visible, slow, and human-approved — and make the safe thing (APIs, reminders, the person's own device) the default.

*Proposed December 6, 2026, after the incident in INCIDENT-2026-12-06.md. Take it, build it, ship it.*
