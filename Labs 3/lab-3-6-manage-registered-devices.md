# Lab 3.6 — Manage Registered Devices

**Path:** Implement Security Policies  
**Platform:** Okta Admin Console  
**Lab Guide Version:** Okta 2025.10  
**Status:** ✅ Completed

---

## Objective

Manage the devices a user has registered for Okta Verify, from both sides:
as the user removing and re-registering a device, and as the admin viewing
that device and its details in the Admin Console.

---

## Scenario

A user needs to register Okta Verify on a different device. This is one of
the most common requests an IT team gets: someone gets a new phone, loses
their old one, or just wants to switch. It sounds simple, but it touches
MFA, so it matters that it's handled correctly.

---

## What I did

### Part 1: Removed and re-registered a device as the user

I signed in as Krista Scott in an incognito window, opened **Krista >
Settings**, and went to the **Security Methods** section. From there I:

1. Removed my mobile device
2. Selected **Set up** for Okta Verify
3. Set up Okta Verify on my mobile device again
4. Confirmed my device showed up in the list again

Then I signed out of Krista's account.

### Part 2: Looked at the device as the admin

Back in the admin account, I went to **Directory > Devices** and opened the
device I had just registered. On the device page I could see:

- The users tied to the device
- Security signals
- Device identifiers

From the **Device users** section I selected Krista Scott, opened her
**Devices** tab, and confirmed my mobile device was listed.

### Part 3: Looked at the admin reset option, but didn't run it

From Krista's profile I opened **More Actions > Reset Authenticators**. This
is the admin option that resets Okta Verify and lets the user re-enroll from
scratch. The lab had me look at it and then select **Cancel**, so I didn't
actually reset anything. I wanted to understand where it lives and what it
does without changing Krista's setup.

---

## Why this matters

**Device registration is part of the MFA trust chain.** Okta Verify is only
as trustworthy as the devices registered to it. If a lost or old phone stays
registered, it can still be used to approve sign-ins. Removing devices that
shouldn't be there is a real security task, not just housekeeping.

**The user and admin views show different things.** As the user, I could see
and remove my own devices. As the admin, I could see the device record,
security signals, and which users were tied to it. When someone says "my MFA
isn't working," knowing which view to check, and what each one tells you, saves
time.

**Reset Authenticators is a powerful tool.** It clears a user's Okta Verify
enrollment so they can start over. That's the right fix when a phone is lost
or stolen, but it's also something you want to do deliberately, after
confirming the person asking is really the user. Reset requests are a known
social engineering target, so identity verification comes before the reset.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Device registration | Removed and re-registered Okta Verify on a device |
| User self-service | Managed my own devices from Settings > Security Methods |
| Admin device visibility | Viewed device users, security signals, and identifiers in Directory > Devices |
| Authenticator reset | Reviewed the admin reset option and canceled without applying it |

---

## What I took away

The two-sided view was the most useful part. Doing the self-service steps
first and then checking the admin side gave me a clear picture of what the
user does versus what IT can see, which is exactly what you need when
troubleshooting.

I also liked that the lab told me to cancel the reset. It's a good reminder
that being able to do something as an admin doesn't mean you should do it
without a reason.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: Krista's Security Methods before and after removing the device,
> Okta Verify setup, the Directory > Devices page, the device details view,
> and the Reset Authenticators prompt.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 3.4** — Enforce user verification when enrolling in Okta Verify
- **Lab 3.5** — Add an enrollment policy for Okta Verify
- **Lab 1.3** — Manage user account statuses

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
