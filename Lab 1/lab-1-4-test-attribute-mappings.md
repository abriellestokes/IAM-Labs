# Lab 1.4 — Test Attribute Mappings

**Path:** Define Your Users in Okta  
**Platform:** Okta Admin Console and Okta Workflows    
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Test the attribute mappings from Okta to the Okta Workflows app.

---

## What I did

### Part 1: Looked at the mappings

1. From **Directory > Profile Editor**, I selected **Mappings** next to
   **Okta Workflows User**.
2. Opened the **Okta User to Okta Workflows** tab.
3. Confirmed these mappings:

| Okta user profile | Okta Workflows user profile |
|-------------------|------------------------------|
| `user.firstName` | `givenName` |
| `user.lastName` | `familyName` |
| `user.email` | `email` |
| `isSuperOrgAdmin() ? 'superOrgAdmin' : isWorkflowsAdmin() ? 'workflowsAdmin' : 'member'` | `primaryRole` |

4. Selected the green arrow on the `user.firstName` to `givenName` mapping
   and confirmed the setting was **Apply mapping on user create and
   update**.

The `primaryRole` mapping uses the Okta Expression Language. It picks the
first thing that's true:

- If the user has the Super Administrator role, `primaryRole` is
  `superOrgAdmin`
- Else if they have the Workflows Administrator role, it's `workflowsAdmin`
- Otherwise it's `member`

### Part 2: Checked my admin user in both places

1. In Okta (**Directory > People**), opened my admin user and looked at the
   first name, last name, and email on the Profile tab. On the Admin roles
   tab I confirmed I had the Super Administrator role.
2. In Okta Workflows (**Workflow > Workflows console > Settings > Role
   assignments**), confirmed the name and email matched, and the org-level
   role was **Super Org Administrator**.

### Part 3: Changed the first name with "create and update"

I changed my first name in Okta, saved it, refreshed Okta Workflows, and
the new first name showed up there too.

### Part 4: Switched to "create only" and tested again

1. In the mappings, I selected the green arrow on the first name mapping and
   changed it to **Apply mapping on user create only**.
2. Saved the mappings and applied the updates.
3. Changed my first name in Okta again and refreshed Okta Workflows.
4. This time the first name did **not** change. The guide notes that "create
   only" doesn't update the value when you edit the attribute in Okta.

### Part 5: Put everything back

1. Selected the yellow arrow on the first name mapping and changed it back
   to **Apply mapping on user create and update**.
2. Saved and applied the updates.
3. Refreshed Okta Workflows and confirmed the first name matched the updated
   value in Okta again.
4. Changed my first name back to the original in Okta and confirmed it
   matched in Okta Workflows.

---

## The two mapping settings

| Setting | What happened |
|---------|---------------|
| Apply mapping on user create and update | A name change in Okta showed up in Okta Workflows |
| Apply mapping on user create only | A name change in Okta did **not** show up in Okta Workflows |

---

## Why this matters

**Mappings control what moves between apps.** If a name or email in a
connected app doesn't match what's in Okta, the mapping setting is one of
the first places I'd look.

**The same setting can cause or fix a problem.** Switching one setting from
"create and update" to "create only" changed the result, and I saw that
happen myself.

**Putting it back.** The lab had me restore the original setting and name at
the end, which is a good habit to carry into real work.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Profile mapping | Viewed how Okta attributes map to Okta Workflows |
| Expression Language | Read the conditional `primaryRole` mapping |
| Create vs. create and update | Tested both settings |
| Testing and restoring | Verified each change and then reset it |

---

## What I took away

I liked that I could run the test and see the difference. Reading about
"create only" versus "create and update" doesn't stick, but watching the
first name update in one test and stay the same in the next did. It also
gave me my first look at an expression, which I used again in Lab 2.4.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the mappings page, the `primaryRole` expression, the Role
> assignments page in Okta Workflows, and the first name before and after
> each test.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 1.1** — Add a custom attribute
- **Lab 2.4** — Use the Okta Expression Language in a group rule

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
