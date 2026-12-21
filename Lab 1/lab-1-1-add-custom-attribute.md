# Lab 1.1 — Add a Custom Attribute

**Path:** Define Your Users in Okta  
**Platform:** Okta Admin Console   
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Add a custom attribute.

---

## Scenario

I needed to track the region for users.

---

## What I did

1. From the Admin Console I went to **Directory > Profile Editor**.
2. Selected the **Okta User (default)** profile.
3. Added an attribute with these values:

| Field | Value |
|-------|-------|
| Data type | string |
| Display name | Region |
| Variable name | region |
| Description | Geographic region |

4. Defined an enumerated list of values:

| Display name | Value |
|--------------|-------|
| AMER | AMER |
| APAC | APAC |
| EMEA | EMEA |

5. Verified that the user permission was **Read Only**.
6. Saved the changes.

---

## Why I made it a list

Instead of letting people type anything into the Region field, I gave it
three set choices. That means every user's region is spelled the same way.
This comes back in Lab 2.3, where one lowercase letter in a different field
caused a rule to miss someone.

---

## Why this matters

**The profile is the foundation.** Things like group rules and mappings use
profile information. Adding a field here means it's available to use later.
The Region field shows up when I create Nina Shah in Lab 1.2.

**Read Only.** As I understand it, Read Only means users can see their own
region but can't change it. An admin sets it.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Custom attribute | Added Region to the Okta user profile |
| Enumerated list | Limited the values to AMER, APAC, and EMEA |
| User permission | Set to Read Only |

---

## What I took away

It's a small change, but it made me realize how many other things depend on
the profile. Choosing a list over free text felt like a small decision, and
then it paid off a few labs later.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the Profile Editor, the attribute settings, the list of values,
> and the saved attribute.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 1.2** — Create users in Okta
- **Lab 2.3** — Add a group rule based on a user attribute

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*

