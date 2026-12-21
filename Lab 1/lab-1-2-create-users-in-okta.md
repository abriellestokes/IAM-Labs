# Lab 1.2 — Create Users in Okta

**Path:** Define Your Users in Okta  
**Platform:** Okta Admin Console    
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Create a user account in Okta.

---

## Scenario

Nina Shah needs access to Okta.

---

## What I did

### Part 1: Created the account

1. From the Admin Console I went to **Directory > People**.
2. Added a person with these values:

| Field | Value |
|-------|-------|
| First name | Nina |
| Last name | Shah |
| Username | nina.shah@oktaice.com |
| Primary email | My own email address |

3. Confirmed the account would activate now.
4. Did **not** set a password. The guide notes that when you set a password,
   the system doesn't send an activation email, which is usually only done
   for test accounts.
5. Saved, then refreshed the page.
6. Confirmed Nina's status was **Pending user action**.

### Part 2: Filled in her profile

I opened Nina's profile and set:

| Field | Value |
|-------|-------|
| Title | IT Admin |
| Primary phone | 925-555-1000 |
| User type | Employee |
| Cost center | IT |
| Organization | OktaIce |
| Department | IT |
| Region | AMER |

Region is the attribute I added in Lab 1.1.

### Part 3: Activated the account

1. Opened the email account I used as Nina's primary email.
2. From the **Welcome to Okta** email, activated the account.
3. Set a password.
4. Set up **Okta Verify** on a mobile device. The guide says to select
   Cancel if a message appears asking to open Okta Verify.
5. Confirmed I was signed in, signed out, and closed the tab.

### Part 4: Checked the status and the log

1. Back in the admin account, I looked at the People page and confirmed
   Nina's status was **Active**.
2. Went to **Reports > Reports** and selected **User lifecycle activity**
   under System log filters.
3. Confirmed the log had both of these, targeting Nina Shah:

| Event | Result |
|-------|--------|
| Create Okta user | SUCCESS |
| Activate Okta user | SUCCESS |

---

## Why this matters

**Creating a user takes more than one step.** Nina went from not existing,
to Pending user action, to Active. The account existed after I saved it, but
she couldn't use it until she activated it from the email.

**Details on the profile get used later.** Department and user type are
what the group rules in Labs 2.3 and 2.4 look at, so filling them in here
matters.

**Checking the log.** Seeing Create and Activate as separate events gave me
a record that the account was set up the way I thought it was.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Creating a user | Added Nina Shah in Directory > People |
| Activation by email | Left the password blank so Okta sent the activation email |
| Account status | Went from Pending user action to Active |
| Profile attributes | Filled in title, department, user type, region, and more |
| User lifecycle log | Confirmed the Create and Activate events |

---

## What I took away

Walking through it as both the admin and Nina gave me a good feel for what
onboarding looks like from each side. It also showed me why the profile
needs to be right from the start.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the new user form, the Pending user action status, Nina's
> profile, the Active status, and the user lifecycle log.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 1.1** — Add a custom attribute
- **Lab 1.3** — Manage user account statuses
- **Lab 2.3** — Add a group rule based on a user attribute

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
