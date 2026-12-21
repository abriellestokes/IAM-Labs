# Lab 2.4 — Use the Okta Expression Language in a Group Rule

**Path:** Organize Users with Groups  
**Platform:** Okta Admin Console    
**Lab completed:** mid-2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Create a group and assign users to it using a rule that uses the Okta
Expression Language.

---

## Scenario

I needed to create a group for **Finance and Accounting – Employees Only**.
Users should be added automatically based on their department and their user
type.

---

## What I did

### Part 1: Created the group

From **Directory > Groups** I added:

| Field | Value |
|-------|-------|
| Name | Finance and Accounting – Employees Only |
| Description | Employees in the Finance and Accounting departments |

Then I refreshed the page.

### Part 2: Created the rule

1. On the **Rules** tab I added a rule named **Finance and Accounting
   Employees**.
2. For the IF condition I selected **Use Okta Expression Language**.
3. Entered this expression:

```
(user.department=="Finance" || user.department=="Accounting") && user.userType=="Employee"
```

4. For the THEN condition, I assigned users to the **Finance and Accounting
   – Employees Only** group.
5. Saved and activated the rule.
6. Confirmed the group included two employees from the Finance group and
   one employee from the Accounting group.

The guide points out that **Bo Wong** isn't in the group, because he's a
Contractor in the Accounting department, not an Employee.

---

## Reading the expression

| Part | What it means |
|------|---------------|
| `user.department=="Finance"` | The user's department is Finance |
| `\|\|` | OR |
| `user.department=="Accounting"` | The user's department is Accounting |
| `&&` | AND |
| `user.userType=="Employee"` | The user is an Employee |
| Parentheses | Group the two departments together, so the department check is one test and the user type is a second test |

Putting it together: the user has to be in Finance **or** Accounting, **and**
they have to be an Employee. Bo Wong passes the first test and fails the
second, so he's left out.

---

## Why I needed the expression

The basic attribute rule from Lab 2.3 looks at one thing, like department
equals Finance. This group needed two things at once, department and user
type, with an OR inside one of them. That's what the expression language is
for.

---

## Why this matters

**It lets a rule be specific.** If I'd only matched on department, Bo Wong
the contractor would have been added to a group meant for employees. The
second condition keeps him out.

**Same language as earlier.** The mapping I looked at in Lab 1.4 also used
an expression. Learning to read it here helps me read that kind of logic
elsewhere in Okta.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Okta Expression Language | Wrote one rule that checks more than one thing |
| OR and AND | Combined departments with user type |
| User type | Used Employee vs. Contractor to filter people out |
| Verification | Checked the group's members, including who wasn't in it |

---

## What I took away

Checking who wasn't in the group was as important as checking who was.
Bo Wong not showing up told me the AND part of the expression was working.
It also showed me how a rule across Labs 2.2, 2.3, and 2.4 goes from
simple to specific: group membership, then one attribute, then a combination.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the new group, the rule with the expression, and the group's
> member list.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 1.4** — Test attribute mappings
- **Lab 2.3** — Add a group rule based on a user attribute

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
