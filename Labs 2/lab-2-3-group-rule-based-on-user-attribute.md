# Lab 2.3 — Add a Group Rule Based on a User Attribute

**Path:** Organize Users with Groups  
**Platform:** Okta Admin Console  
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Create a group and assign users to it using a rule based on a user
attribute.

---

## Scenario

I needed to create a Finance group and an Accounting group. Users should be
added to them automatically based on their department.

---

## What I did

### Part 1: Created the groups

From **Directory > Groups** I added:

| Name | Description |
|------|-------------|
| Finance | Members of the Finance department |
| Accounting | Members of the Accounting department |

Then I refreshed the page.

### Part 2: Created the Finance rule

On the **Rules** tab I added a rule named **Finance Members**.

For the IF condition I used the basic condition with these values:

| First field | Second field | Third field | Fourth field |
|-------------|--------------|-------------|--------------|
| User attribute | department \| string | Equals | Finance |

The guide notes that the value is **case-sensitive**.

For the THEN condition I assigned users to the **Finance** group. I saved
and activated the rule, then checked that the Finance group included one
user from the Finance department.

### Part 3: Figured out why Ted Jenkins was missing

Ted Jenkins wasn't in the Finance group, so I troubleshot it:

1. Opened Ted Jenkins's user profile.
2. Saw that his Department was **finance**, all lowercase.
3. Edited his profile and changed it to **Finance** with a capital F.
4. Confirmed Ted was now a member of the Finance group.

### Part 4: Created the Accounting rule

I added a rule named **Accounting Members** with the same setup:

| First field | Second field | Third field | Fourth field |
|-------------|--------------|-------------|--------------|
| User attribute | department \| string | Equals | Accounting |

THEN assign users to the **Accounting** group. I saved and activated it, and
confirmed the Accounting group included two users from the Accounting
department.

---

## The Ted Jenkins problem

This was the most useful part of the lab. The rule was fine. The problem was
the data. His department said `finance` and the rule was looking for
`Finance`, so it didn't match, and nothing gave an error. He just wasn't in
the group.

What I learned from it: when someone is missing from a group a rule is
supposed to fill, I should look at the person's profile before I start
changing the rule.

---

## Why this matters

**Attribute rules follow the data.** Once the department is filled in
correctly, the group takes care of itself. That's a lot less work than
adding people by hand.

**But the rule is only as good as the data.** One lowercase letter was
enough to leave someone out. In Lab 1.1 I made Region a list of set values
so people can't type it a different way. Department was free text here,
which is how this happened.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Attribute-based rule | Used the department attribute to fill groups |
| Case sensitivity | `finance` didn't match `Finance` |
| Troubleshooting | Checked the user's profile instead of the rule |
| Multiple rules | Built separate rules for Finance and Accounting |

---

## What I took away

I'll remember Ted Jenkins. When something isn't working, my first instinct
is to look at the settings, and this lab showed me the answer can be in the
data instead.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the two groups, the Finance Members rule, Ted Jenkins's profile
> before and after the fix, the Finance group after the fix, and the
> Accounting group.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 1.1** — Add a custom attribute
- **Lab 2.2** — Add a group rule based on group membership
- **Lab 2.4** — Use the Okta Expression Language in a group rule

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*

