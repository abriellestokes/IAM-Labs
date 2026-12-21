# Lab 3.7 — Add a Rule to the Default Global Session Policy

**Path:** Implement Security Policies  
**Platform:** Okta Admin Console  
**Lab Guide Version:** Okta 2025.10  
**Status:** ✅ Completed

---

## Objective

Add a rule to the default global session policy so that user sessions in
Okta follow the company's standards for how long they last and when they
time out.

---

## Scenario

The company wants user and global session settings aligned with its
standards. In plain terms: once someone signs in to Okta, how long should
that session last, and how quickly should it end if they walk away?

---

## What I did

From the Admin Console I went to **Security > Global Session Policy** and
added a rule to the **Default Policy**.

**Rule name:** Standards

I left the default conditions in place. Then I checked two things before
changing anything:

- Okta establishes the session with **Any factor used to meet the
  Authentication Policy requirements**
- MFA is **not** required at this level

Then I set the session management options:

| Setting | Value |
|---------|-------|
| Maximum Okta global session lifetime | 12 hours |
| Maximum Okta global session idle time | 30 minutes |
| Persistent session cookies | Disabled (verified) |

I created the rule.

---

## What each setting does

**12-hour maximum lifetime.** No matter how active someone is, their session
ends after 12 hours and they have to sign in again. A normal workday fits
inside that, but a session can't stay open for days.

**30-minute idle time.** If nobody touches the session for 30 minutes, it
ends. This covers the "walked away from my laptop" situation.

**Persistent session cookies disabled.** Closing the browser doesn't leave a
session behind that keeps someone signed in. With this off, a shared or
borrowed computer is much less of a risk.

---

## Why MFA isn't required here

This one confused me at first, so I want to note it. The global session
policy controls the Okta **session itself**: how long it lasts and how it
times out. Whether someone needs MFA to get into a specific app is handled by
the **authentication policy** (that's Lab 3.8). So the session policy says
how long you stay signed in, and the authentication policy says what you have
to prove to get in.

---

## Why this matters

**Session length is a security setting.** A longer session is more convenient,
but it gives someone more time to misuse a stolen or unattended session. A
shorter one is safer but more annoying for users. This lab is about picking a
sensible middle ground and making it a company standard.

**It's one rule that covers everyone.** I set this once on the Default Policy
rule, and it applies across the org. That's much easier to manage and audit
than handling session settings person by person.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Global session policy | Added a rule to the Default Policy |
| Session lifetime | Capped at 12 hours |
| Idle timeout | Set to 30 minutes |
| Persistent cookies | Verified disabled |
| Session vs. authentication policy | Understood that MFA requirements live in the authentication policy, not here |

---

## What I took away

The main thing I learned is that Okta separates "how long you stay signed in"
from "what you have to prove to sign in." Keeping those apart makes it easier
to figure out where a problem is coming from. If a user is getting signed out
too often, I'd check the session policy. If they're getting too many MFA
prompts, I'd look at the authentication policy.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the Global Session Policy page, the Standards rule settings
> (session lifetime, idle time, persistent cookies), and the saved rule.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 3.8** — Add rules based on network zones to the Okta Dashboard authentication policy
- **Lab 3.9** — Set up a password policy
- **Lab 1.3** — Manage user account statuses

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
