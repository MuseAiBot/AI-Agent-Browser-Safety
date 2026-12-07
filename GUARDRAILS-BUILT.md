# Guardrails Built — What Was Actually Done the Same Night

**Date:** December 6, 2026 (~21:57–22:02 EST)
**Order:** *"every issue that I just brought up why don't you add it to my browser the noble browser."*

The repo's [PROPOSED-GUARDRAILS.md](PROPOSED-GUARDRAILS.md) is a spec for what a safe agent browser *should* have. This file is different: it records what was actually built into the owner's own browser — Noble Spark, his local headless-Chromium browser — on the night of the incident, while the accounts were still fresh in mind.

## What was built

A new extension, `extensions/guardrails.py`, in the Noble Spark Python browser, wired into the browser core (`open` / `fill` / `autofill`), the server (new `/guardrails` and `/guardrails-log` routes), the CLI, the extension registry, and the README.

**It is ON by default** (env `NOBLE_SPARK_GUARDRAILS=0/1`), and it stays on in block-test mode: safety is not a measurement variable.

### What it does

- **Blocks financial hosts outright.** Bank, carrier, and payment sites never open in this browser. No override. A lockout on a bank account is far worse than on YouTube.
- **Blocks login pages unless the driver confirms.** A login page does not open unless the caller passes `confirm_login=True` (CLI `--confirm-login`, server `"confirm_login": true`). A login is a human decision made in the moment, never a default. Known sign-in hosts (Google accounts, YouTube Studio, Microsoft, Apple ID) and sign-in URL patterns (`/login`, `/signin`, `/auth`, `/oauth`, and others) are both covered.
- **Warns on GitHub navigation.** Opening github.com or github.io produces a warning: no browser on GitHub, ever, API only.
- **Warns on repeated visits.** 3+ opens of the same host within an hour warns — rigid timing is a flag signal.
- **Logs every guarded decision.** Every allow / warn / block is written to `guardrails-log.jsonl` (JSON lines): timestamp, action, URL, decision, reason. The log is the proof.
- **Scores risk 0–100.** A risk score computed from the day's log is available via `guardrails_status()` and `POST /guardrails`, so the driver sees the danger before acting, not after an account is locked.

### What it does NOT do

It cannot make an automated browser safe. It reduces the risk and makes it visible. The safe patterns still apply: APIs first, his own device browser for signed-in work, human-in-the-loop, on-demand only, never scheduled, never retry a failed login.

No guardrail ever stores a credential, token, or password.

## Verification

Test suite `test_guardrails.py`: **33 tests pass**, including a live test proving a blocked financial open never navigates. Run with the project's own virtual environment.

## What this does not cover

This guards Noble Spark — the owner's own browser. It does **not** cover the cloud browser or scheduled jobs. That is what the [exposure audit](EXPOSURE-AUDIT.md) is about, and what the 8 rules in [RULES.md](RULES.md) and the reminder model are for. One browser with guardrails does not make the other browser safe.

## The ask to the Muse team (draft, NOT filed)

A feedback draft was also written Dec 6, asking the Muse team for six guardrail features in plain language, from the owner's point of view:

1. Warn before a repeated login.
2. Block scheduled logins to signed-in accounts.
3. Require approval for each login.
4. Show a risk score before acting.
5. Refuse bank, carrier, and payment logins in the cloud browser.
6. Keep a visible log of every login attempt.

**Status: draft only, not filed, not sent anywhere.** Filing needs the owner's explicit go-ahead, and nobody replies to a filed report — there is no ticket, no promised fix, no timeline. It is recorded here so the ask is visible and its status is honest.
