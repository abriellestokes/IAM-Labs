# Lab 2.2 — Add a Group Rule Based on Group Membership

**Path:** Organize Users with Groups  
**Platform:** Okta Admin Console  
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Create a group and assign users to it using a rule based on group
membership.

---

## Scenario

I needed to create a Revenue group and an Intellectual Property group. Users
in the Executives group should be added to both of them automatically.

---

## What I did

### Part 1: Created the groups

From **Directory > Groups** I added two groups:

| Name | Description |
|------|-------------|
| Revenue | Users who need access to revenue apps |
| Intellectual Property | Users who need access to intellectual property |

Then I refreshed the page.

### Part 2: Created the rule

1. On the Groups page I opened the **Rules** tab.
2. Added a rule named **Group Assignments for Executives**.
3. For the IF condition, I used the basic condition based on **Group
   membership**, and searched for and selected the **Executives** group.
4. For the THEN condition, I assigned the users to the **Revenue** and
   **Intellectual Property** groups.
5. Saved the rule.
6. Selected **Actions > Activate** for the rule.
7. Confirmed the Revenue and Intellectual Property groups now contain the
   same users as Executives.

The guide notes that this rule manages the users in those two groups.

### Part 3: Checked the log

From the **Intellectual Property** group I selected **View logs**. It showed:

| Event | Target | Result |
|-------|--------|--------|
| Group membership rule triggered | Group Assignments for Executives (rule) / Intellectual Property | SUCCESS |
| Add user to group membership | Ping Yang / Intellectual Property | SUCCESS |
| Add user to group membership | Sarah James / Intellectual Property | SUCCESS |
| Add user to group membership | Jay Kumar / Intellectual Property | SUCCESS |
| Create okta group | Intellectual Property | SUCCESS |

---

## Why this matters

**This time I didn't touch the members.** In Lab 2.1 I added each person
myself. Here I only built the rule, and both groups filled up on their own.

**The log shows why.** The "Group membership rule triggered" line tells me a
rule added the users, not a person. If someone asked why a user has access to
a group, I could point to the rule.

**Fewer things to keep in sync.** Because the rule manages these two groups,
I shouldn't add people to them by hand. As I understand it, changing who's
in Executives is what changes who's in the other two.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Group rule | Built a rule that adds users to groups automatically |
| Group membership condition | Used the Executives group as the IF condition |
| Rule activation | The rule had to be activated before it did anything |
| Log verification | Saw the rule trigger and each user being added |

---

## What I took away

The difference between this lab and 2.1 stuck with me. Same result, but one
took manual work and the other runs by itself. It also made me remember that
a rule has to be activated, which is easy to forget.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the two new groups, the rule settings, the populated Revenue and
> Intellectual Property groups, and the Intellectual Property log.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 2.1** — Manually assign users to a group
- **Lab 2.3** — Add a group rule based on a user attribute

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
