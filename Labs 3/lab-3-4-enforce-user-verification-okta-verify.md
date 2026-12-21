# Lab 3.4 — Enforce User Verification When Enrolling in Okta Verify

**Path:** Implement Security Policies  
**Platform:** Okta Admin Console   
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Modify the settings for Okta Verify.

---

## Scenario

When users enroll in Okta Verify, they're required to enable a device
passcode or biometric confirmation for their account.

---

## What I did

1. Went to **Security > Authenticators**.
2. Next to **Okta Verify**, selected **Actions > Edit**.
3. Checked that users can verify with **TOTP**, **Push notification**, and
   **Okta FastPass**.
4. In the **Device passcode or biometric user verification** section, set
   **Enrollment** to **Required**.
5. Saved the changes.

The guide has a note on step 4: if the device doesn't have a passcode or
biometrics enabled, leave this set to **Preferred** instead.

---

## Preferred vs. Required

- **Preferred** means Okta encourages the passcode or biometric but doesn't
  insist on it.
- **Required** means the user has to turn on a device passcode or biometric
  confirmation as part of enrolling.

---

## Why this matters

Okta Verify lives on someone's phone. If that phone has no lock on it,
anyone who picks it up could open Okta Verify and approve a sign-in. Making
a passcode or biometric part of enrollment means the phone itself has some
protection.

This is also a setting on the authenticator itself, so it applies to
enrollments across the org instead of one group at a time. That makes it
different from the enrollment policy in Lab 3.5, which is scoped to a group.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Authenticator settings | Edited Okta Verify directly under Security > Authenticators |
| User verification | Set the device passcode or biometric enrollment option to Required |
| Verification methods | Confirmed TOTP, Push, and FastPass were all available |

---

## What I took away

It was a quick lab, but it made me think about the device as part of the
security. Having Okta Verify isn't much help if the phone itself is
unprotected. It was also good to learn that the setting has a Preferred
option, since not every device or lab setup can support Required.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the Okta Verify edit screen, the supported verification methods,
> and the device passcode or biometric section with Enrollment set.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 3.3** — Add Google Authenticator
- **Lab 3.5** — Add an enrollment policy for Okta Verify
- **Lab 3.6** — Manage registered devices

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
