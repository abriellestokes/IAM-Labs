# Lab 1.3 — Manage User Account Statuses

**Path:** Define Your Users in Okta  
**Platform:** Okta Admin Console    
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

View and manage user account statuses.

---

## Scenarios

This lab used Nina Shah's account from Lab 1.2 and walked through four
situations: a forgotten password, a possibly exposed password, a lockout, and
someone leaving the company.

---

## What I did

### 1. Reset the password

**Scenario:** Nina forgot her password.

1. Opened Nina's account and selected **Reset or Remove password**.
2. Chose the option to **send a reset password email**.
3. Confirmed she'd be signed out of all devices and browsers, then reset it.
4. Refreshed and saw her status was **Password reset**.
5. Used the link in the email as Nina to set a new password, confirmed I was
   signed in, signed out, and closed the tab.
6. Back in the admin account, her status was **Active**.

### 2. Expire the password

**Scenario:** I suspected Nina's password was exposed, so I needed to expire
it and give her a temporary one.

1. Opened **Reset or Remove password** again and chose **create a temporary
   password**.
2. Confirmed she'd be signed out of all devices and browsers, reset it, and
   copied the temporary password.
3. Her status showed **Password expired**.
4. In an incognito window, I opened the Okta training org URL (without
   `-admin`), signed in as Nina, and entered the temporary password.
5. Set a new password and confirmed I was signed in.
6. Back in the admin account, her status was **Active**.

### 3. Handle a lockout

**Scenario:** Nina entered the wrong password too many times.

1. Signed out of Nina's account.
2. Tried to sign in with a wrong password 11 times. The guide notes the
   default password policy locks the user out after 10 unsuccessful
   attempts.
3. In the admin account, her status was **User is locked out**.
4. Unlocked her account from her profile.
5. Her status went back to **Active**.

### 4. Suspend and deactivate

**Scenario:** Nina left the company. Company policy says to suspend the user
right away so she can't sign in to Okta or her apps, then deactivate her
after 30 days.

1. From her account I selected **More Actions > Suspend**.
2. Her status showed **Suspended**.
3. Tried to sign in as Nina and couldn't.
4. Assuming 30 days had passed, I selected **More Actions > Deactivate**.
5. Her status was **Deactivated**.

The guide notes that a deactivated user can be activated again or
permanently deleted.

---

## The statuses I saw

| Status | What caused it |
|--------|----------------|
| Password reset | I sent a reset email |
| Password expired | I created a temporary password |
| User is locked out | Too many wrong passwords |
| Suspended | I suspended her account |
| Deactivated | I deactivated her account |
| Active | After she reset, signed in, or I unlocked her |

---

## Reset vs. expire

Both fix a password problem, but they work differently. With the reset, I
sent an email and Nina picked her own new password. With the expiration, I
created a temporary password myself and she had to use it to sign in and
then pick a new one. The guide uses the second one for the situation where a
password may have been exposed.

---

## Why this matters

**This is everyday admin work.** Password resets and lockouts are the kind
of requests I'd expect to get all the time.

**Offboarding happens in two steps.** I suspended Nina right away to cut off
access, then deactivated her after the retention window.

**Statuses tell me where someone is.** Knowing what each status means makes
it easier to figure out what to do next when someone says they can't sign in.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Password reset | Sent a reset email |
| Password expiration | Issued a temporary password |
| Account lockout | Triggered with 11 wrong attempts and unlocked as admin |
| Suspend and deactivate | Two-step offboarding |

---

## What I took away

The reset versus expire difference was the part I hadn't thought about
before. I also noticed the lockout limit here is 10 attempts by default,
and in Lab 3.9 I got to change that setting myself.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the status after each action (Password reset, Password expired,
> locked out, Suspended, Deactivated) and the unlock action.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 1.2** — Create users in Okta
- **Lab 3.9** — Set up a password policy

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
