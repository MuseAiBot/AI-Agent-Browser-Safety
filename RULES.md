# The Browser Rules

These are the rules now in force after December 6, 2026. They are written to be copied, posted on a wall, and followed without interpretation.

## The one rule

**Anything that requires a login should not ever be automatically opened. Ever.**

That is the clean rule, in the owner's words (Dec 6 ~22:24 EST). It covers Lyft, DeepSeek, YouTube Studio, GitHub, banks, carriers, payments — anything with a sign-in. No-login public pages and calls to his own Cloudflare workers are outside it; they are not browser logins.

Ownership is NOT the issue. That framing was raised and then retracted by the owner the same night ("No man, ownership is not the issue. Logging in is the issue. Focus."). Do not use it. The rule is about the login, not about whose site it is.

The 8 rules below are how the one rule is applied in practice.

## The 8 rules

## 1. No scheduled or automated access to YouTube Studio or any Google sign-in page

No scheduled job, no automated task, and no browser task opens YouTube Studio or any Google sign-in page unless the owner orders it in the moment, for that specific check.

Studio checks happen only when asked for, in the moment, and stop at any password prompt without entering anything.

## 2. No browser on GitHub, ever. API only.

No browser on GitHub, including github.io pages. API only, for reads and small writes.

This was already a standing rule. December 6 confirmed why it exists.

## 3. No automated logins from the VM, on any account

No saved-password sign-ins from the virtual machine, no auto-reauth, no retrying a failed login.

If a session is dead, stop and tell the owner. He signs in himself on his own device.

## 4. Signed-in work happens on his device browser, or not at all

The cloud browser is for public, signed-out reading only.

When a site must be opened while signed in, the safest browser is the one on the person's own phone or PC: residential or mobile IP, real device fingerprint, real cookies and history, real human input. The agent can direct; the person clicks. Or a device-browser session is used with the person watching.

## 5. No bulk follow/unfollow automation without a fresh explicit order — and GitHub unfollowing never resumes

No bulk follow/unfollow automation in any form, on any platform, by browser or API, without a fresh explicit order for that specific run.

GitHub unfollowing never resumes, by any route.

## 6. No bank, carrier, or payment logins in the cloud browser, ever

Never open a bank, carrier (for example T-Mobile / Lyca), or payment account in the cloud browser. A lockout on a bank account is far worse than on YouTube.

Use API routes for balances — for example Plaid, read-only, already connected — instead.

## 7. Reminders, not automation, for recurring signed-in checks

For anything that needs checking on a schedule, the job is a reminder to the person, not the check itself.

The December 6 model is the template: a reminder tells him, he tells the agent, they do it together in the moment. No job ever opens a signed-in page on a timer.

## 8. One failed login = stop

Never retry a login. Never re-add a killed check job without an explicit order.

Repeated failed sign-in attempts are exactly what credential-stuffing detectors look for — even when the password is correct.

---

*Source: section 8 of the research report `browser-safety-investigation/report-2026-12-06.md`, December 6, 2026. The rules were adopted the same night the incident happened.*
