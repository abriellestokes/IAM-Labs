# Lab 3.5 — Add an Enrollment Policy for Okta Verify

**Path:** Implement Security Policies  
**Platform:** Okta Admin Console  
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Add an authenticator enrollment policy.

---

## Scenario

The company wants to enforce these enrollment requirements:

- Allow enrollment in Okta Verify from allowed countries
- Deny enrollment otherwise

The changes get rolled out in phases, starting with the **Pilot Users**
group.

The guide has an important warning: when testing enrollment policies, don't
assign yourself to the policy. If you make a mistake, you could lock yourself
out of the org. So I assigned it to a group I'm not in.

---

## What I did

### Part 1: Created the policy

I went to **Security > Authenticators**, opened the **Enrollment** tab, and
added a policy:

| Setting | Value |
|---------|-------|
| Policy name | Okta Verify Enrollment Policy |
| Description | Require enrollment in Okta Verify |
| Assign to groups | Pilot Users |

In the Authenticators section I set **Okta Verify** and **Password** to
**Required** and everything else to **Optional**, then created the policy.

### Part 2: Allowed enrollment from allowed countries

I added a rule:

| Setting | Value |
|---------|-------|
| Rule name | Allow Enrollment from Allowed Countries |
| IF user's IP is | In zone: Allowed Countries |
| THEN enrollment is | Allowed for all authenticators |

### Part 3: Denied enrollment otherwise

I added a second rule:

| Setting | Value |
|---------|-------|
| Rule name | Deny Enrollment |
| THEN enrollment is | Denied |

I confirmed the Deny Enrollment rule was **priority 2**, so it sits below
the allow rule.

---

## How I tested it

1. Opened an incognito window and went to the Okta training org URL
   (without `-admin`).
2. Signed in as **Krista Scott**.
3. Confirmed **Okta Verify** showed as **Required now**.
4. Set up Okta Verify on my mobile device.
5. Confirmed I was signed in, then signed out.

I didn't test the deny rule from outside the allowed countries. The guide
only has me test the allowed path.

---

## Why there are two rules

The first rule lets people in allowed countries enroll. The second rule
makes sure everyone else is denied. Because the allow rule is first, people
from allowed countries match it and never reach the deny rule. Anyone else
falls down to the deny rule. Without it, the policy would only say what's
allowed, not what isn't.

---

## Why I started with the Pilot Users group

A pilot group keeps a mistake small. If the policy blocked something it
shouldn't have, only a handful of people would notice, and I could fix it
before rolling it out to everyone else. I'll see this same idea again in
Lab 3.8.

---

## Why this matters

**Enrolling a device is a sensitive moment.** Whoever enrolls a device
becomes someone's second factor. Limiting where enrollment can happen makes
it harder for someone to add their own device to an account from somewhere
they shouldn't be.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Enrollment policy | Created one for Okta Verify |
| Network zone condition | Used Allowed Countries from Lab 3.2 |
| Rule priority | Allow first, deny second |
| Phased rollout | Scoped to the Pilot Users group |
| Self-lockout prevention | Didn't assign myself to the policy |

---

## What I took away

The two things I'll remember are the pilot group and keeping myself out of
it. It's an easy mistake to make when you're testing, and the guide's
warning made me slow down. I also liked how this lab reused the Allowed
Countries zone, since it showed why I built it earlier.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the new policy with Pilot Users assigned, the authenticator
> settings, both rules and their priority, and Krista's sign-in showing
> Okta Verify as Required now.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 3.2** — Add a dynamic network zone for allowed countries
- **Lab 3.4** — Enforce user verification when enrolling in Okta Verify
- **Lab 3.6** — Manage registered devices
- **Lab 3.8** — Add rules based on network zones to the Okta Dashboard authentication policy

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*

