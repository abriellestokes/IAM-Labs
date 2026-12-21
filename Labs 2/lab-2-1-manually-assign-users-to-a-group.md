# Lab 2.1 — Manually Assign Users to a Group

**Path:** Organize Users with Groups  
**Platform:** Okta Admin Console    
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Create a group and manually assign users to it.

---

## Scenario

I needed to create a group for Executives.

---

## What I did

### Part 1: Created the group

1. From the Admin Console I went to **Directory > Groups**.
2. Added a group with these values:

| Field | Value |
|-------|-------|
| Name | Executives |
| Description | Executive team |

3. Saved the group and refreshed the page.

### Part 2: Assigned the users

1. Opened the **Executives** group.
2. Selected **Assign people**.
3. Searched for **Jay Kumar**, **Sarah James**, and **Ping Yang** and
   selected **+** next to each one.
4. Selected **Done**.
5. Confirmed all three showed up as members of the group.

### Part 3: Checked the log

From the Executives group I selected **View logs**. The log showed:

| Event | Target | Result |
|-------|--------|--------|
| Add user to group membership | Ping Yang / Executives | SUCCESS |
| Add user to group membership | Sarah James / Executives | SUCCESS |
| Add user to group membership | Jay Kumar / Executives | SUCCESS |
| Create okta group | Executives | SUCCESS |

---

## Why this matters

**Groups are how access gets handed out at scale.** Instead of giving
every person their own access one by one, I put people in a group and
then work with the group. This lab is the simplest version of that.

**Manual works, but only for small groups.** Adding three people took a
couple of minutes. It would get tedious fast with a lot of people, and
it relies on someone remembering to update the group when people change
roles. The next three labs are about making that automatic.

**The log is a record.** Every group creation and every added user shows
up as its own event, which is how I'd answer "who was added to this group
and when?"

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Creating a group | Made Executives with a name and description |
| Manual assignment | Added three users by hand |
| Group log | Confirmed creation and membership events |

---

## What I took away

The description field looked like an afterthought, but a clear one is what
tells the next admin what a group is for. I also liked that the log showed
each user being added as its own line, since it made the audit trail feel
real.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the new group, the Assign people screen, the member list, and
> the group log.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 2.2** — Add a group rule based on group membership (uses this Executives group)

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
