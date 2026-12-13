# Authorization

## In my own words
Authorization (AuthZ) answers the question **"What are you allowed to do?"**
It happens **after** authentication. Once a system knows who you are, it
decides which apps, data, and actions you can access.

Using the same comparison as my authentication notes: authentication is showing
your ID at the door; authorization is which rooms your badge opens once you're
inside.

## Models

- **RBAC (role-based access control):** access is based on your **role**. You're
  placed in a role or group (for example, "Pharmacist" or "Teacher"), and the
  role comes with a set of permissions. Simple to manage and easy to audit, but
  it can lead to "role explosion" when too many special cases need their own role.
  - *Pharmacy:* the Pharmacist role can verify prescriptions; the Technician
    role can't.
  - *School district:* the Teacher role can grade students; the Student role
    can only view their own work.

- **ABAC (attribute-based access control):** access is based on **attributes**
  of the user, the resource, and the situation, such as department, location,
  time of day, or device. More flexible and precise than RBAC, but more complex
  to design and troubleshoot.
  - *School district:* a teacher can see only students whose class attribute
    matches their own assigned classes.
  - *Hotel:* a guest's keycard opens one room, only until checkout; a
    housekeeper's card opens assigned floors, only during their shift.

Most real organizations use **both**: RBAC for broad access by job, and ABAC
rules to narrow it by context.

## Principles

- **Least privilege:** give people only the access they need to do their job,
  only for as long as they need it. A pharmacy technician doesn't need access
  to the controlled-medications cabinet; a teacher doesn't need access to
  another school's students.

- **Separation of duties (SoD):** split sensitive tasks so no one person can
  complete them alone. In a pharmacy, a technician fills the prescription and a
  pharmacist verifies it. In finance, the person who creates a payment
  shouldn't be the one who approves it.

- **Zero trust:** "never trust, always verify." Don't grant access just because
  someone is on the company network or signed in earlier. Check identity,
  device, and context on every request, and give the least access needed.

## Role design: 50-person company

| Group | Who's in it | Apps and access |
| --- | --- | --- |
| Everyone | All 50 employees | Email, chat, HR portal, IT help desk (ServiceNow) |
| Sales | Sales reps and the sales manager (about 20) | CRM (Salesforce): reps edit their own accounts; the manager sees the whole team's pipeline |
| IT | IT support and admins (about 5) | Okta admin console (help-desk admin role for support; super admin only for the IT lead, with MFA step-up), ServiceNow fulfiller access |
| Finance | Accountants and the finance manager (about 8) | Accounting system: accountants create invoices; only the finance manager approves payments (separation of duties) |

**How this connects to Project 1:** In Okta, each user gets a `department`
attribute. Group rules use that attribute to place users in the right group
automatically, and apps are assigned to groups, not individuals. When someone's
department changes, their groups and apps change with it, which handles the
"mover" stage from my lifecycle notes.

## Key takeaways
1. Authorization decides what you can do **after** authentication proves who you are.
2. RBAC is simple and auditable; ABAC adds precision with context like location
   and time. Most organizations combine both.
3. Least privilege limits damage if an account is compromised.
4. Separation of duties prevents any one person from completing a sensitive task alone.
5. Assigning access to **groups**, driven by user attributes, is what makes
   authorization scale and keeps it correct when people change roles.
