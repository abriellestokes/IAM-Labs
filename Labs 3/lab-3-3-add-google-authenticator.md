# Lab 3.3 — Add Google Authenticator

**Path:** Implement Security Policies  
**Platform:** Okta Admin Console   
**Lab completed:** June 2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Add an authenticator.

---

## Scenario

I needed to add Google Authenticator as an optional authenticator.

---

## What I did

### Part 1: Added the authenticator

1. Went to **Security > Authenticators**.
2. Added **Google Authenticator**.
3. Opened the **Enrollment** tab.
4. On the **Default Policy**, confirmed that **Okta Verify** and **Google
   Authenticator** are both **optional** for everyone in the org.

### Part 2: Tested the default enrollment policy

1. Opened an incognito window and went to the Okta training org URL (without
   `-admin` in it).
2. Signed in as **Hugo Santos**.
3. Saw that both **Google Authenticator** and **Okta Verify** were marked
   **Required now**.
4. Set up **Okta Verify** on my mobile device.
5. Saw that **Google Authenticator** had changed to **Optional**.
6. Selected **Continue** to skip setting it up.
7. Confirmed I was signed in, then signed out.

---

## The part that confused me

Both authenticators are set to *optional* in the enrollment policy, so why
did Hugo see them as **Required now**?

The guide explains it. The authentication policy for the Okta Dashboard
requires **2 factor types**. To meet that, the user has to set up either
Google Authenticator or Okta Verify. Until Hugo had one of them, both showed
as required.

Once Hugo set up Okta Verify, the requirement was met, so Google
Authenticator went back to optional.

So there are two separate things at work:

- The **enrollment policy** decides which authenticators are available
- The **authentication policy** decides what a user has to use to sign in

---

## Why this matters

**Users can get confused.** If I hadn't seen this in the lab, "optional" and
"Required now" appearing together would look like a bug. Now I can explain
what's going on.

**Choice for users.** Offering a second authenticator means someone isn't
stuck if Okta Verify doesn't work for them.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Adding an authenticator | Added Google Authenticator in Security > Authenticators |
| Enrollment policy | Both authenticators were optional |
| Authentication policy | The 2-factor requirement made them show as Required now |
| End-user testing | Signed in as Hugo Santos to see what a user sees |

---

## What I took away

Testing as a user is what made this lab click. I'd never have understood the
"Required now" message just from the settings page. Seeing Google
Authenticator flip to Optional right after I set up Okta Verify showed me
exactly how the two policies work together.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: Google Authenticator added, the Default Policy on the Enrollment
> tab, Hugo's sign-in showing both as Required now, and the screen showing
> Google Authenticator as Optional after Okta Verify setup.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 3.4** — Enforce user verification when enrolling in Okta Verify
- **Lab 3.5** — Add an enrollment policy for Okta Verify
- **Lab 3.8** — Add rules based on network zones to the Okta Dashboard authentication policy

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
