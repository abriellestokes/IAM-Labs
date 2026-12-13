# Identity Lifecycle: Joiner, Mover, Leaver (JML)

## In my own words
The identity lifecycle covers everything that happens to an account, from the
day it's created to the day it's shut off. IAM's job is to make sure that at
every stage, a person has exactly the access they need: enough to do their work,
and nothing extra that could become a security risk.

The three stages are called **joiner, mover, leaver (JML)**. Below are two
examples of JML in real workplaces.

---

## Example 1: A pharmacy

A pharmacy handles patient records and controlled medications, so access mistakes
can cause privacy violations, theft, or patient harm. Access covers both
software (the pharmacy system) and physical spaces (the controlled-substances
cabinet).

### Joiner
- A new **pharmacy technician** gets a badge and a login to the pharmacy system.
- They can enter and fill prescriptions, but they **can't** verify
  prescriptions or open the controlled-medications cabinet.
- **IAM concept:** least privilege. The role decides the access from day one.

### Mover
- The technician becomes a **licensed pharmacist**. They now get to verify
  prescriptions and access controlled medications.
- A **floater pharmacist** who covers multiple stores should only have access
  at the store they're working at now.
- **The risk:** if access isn't updated, a former technician keeps permissions
  that no longer match their job, or a floater keeps access at every store
  they've ever covered. This is **privilege creep**.

### Leaver
- When someone leaves, their system login, badge, and cabinet access must be
  removed **right away**.
- **The risk:** a former employee who can still get into patient records or
  controlled medications is a serious incident.

### What this example shows
- **Separation of duties:** the technician fills the prescription, and a
  pharmacist verifies it. Neither person does both.
- **Compliance:** patient records are protected by HIPAA, so the pharmacy has
  to be able to prove who had access and when.
- **Physical and digital access together:** the badge, the cabinet, and the
  software are all part of one identity.

---

## Example 2: A school district

A school district manages thousands of student and teacher accounts across
many learning apps. The **student information system (SIS)** is the source of
truth, and a rostering process syncs it to every app.

### Joiner
- A new teacher is added to the SIS. Rostering creates their accounts in the
  learning apps and assigns their classes automatically.
- A new student is enrolled and gets access to the apps for their grade and
  classes.
- **IAM concept:** automated provisioning from a source of truth.

### Mover
- A teacher transfers to another school in the district, or a student moves
  up a grade.
- Their class rosters and app access should update automatically.
- **The risk:** if the roster sync fails or isn't set up for changes, a teacher
  can still see their old classes and students.

### Leaver
- A student graduates or transfers, or a teacher resigns.
- Their accounts should be deactivated in **every** app, not just the main one.
- **The risk:** districts often leave graduated students' and former staff
  accounts active for years. These are **orphaned accounts**.

### What this example shows
- **Source of truth:** when the SIS is correct and synced, every app stays
  correct.
- **Scale:** handling thousands of accounts by hand isn't realistic, so
  automation is required.
- **Compliance:** student records are protected by FERPA, so leftover access is
  a privacy problem, not just a security one.

---

## Gaps I noticed

| Gap | Example | Why it's risky | How IAM tooling fixes it |
| --- | --- | --- | --- |
| Shared login at the counter | Pharmacy | Can't tell who filled what | Individual accounts plus fast sign-in (badge tap or SSO) |
| Access not updated after a role change | Pharmacy | Privilege creep | Group- or role-based access that changes with the role |
| Floater keeps access at old stores | Pharmacy | Access no one is watching | Location-based assignments and access reviews |
| Roster sync fails on transfers | School district | Teacher sees old students' data | Monitored, automated sync from the SIS |
| Graduated students stay active | School district | Orphaned accounts | Automated deprovisioning when the SIS status changes |
| Changes made by hand | Both | Mistakes and delays | Provisioning automated from a source of truth |
| No record of access changes | Both | Can't prove compliance | Audit logs (like the Okta System Log) and access reviews |

---

## Comparing the two

| | Pharmacy | School district |
| --- | --- | --- |
| Source of truth | HR system | Student information system |
| Biggest risk | Unauthorized access to patient records and controlled substances | Orphaned accounts and student data exposure |
| Regulation | HIPAA | FERPA |
| Key IAM concept | Separation of duties | Automated provisioning at scale |

## Key takeaways
1. Every account follows joiner, mover, leaver, and each stage is a chance to get access wrong.
2. **Movers** are the most overlooked stage. That's where privilege creep comes from.
3. **Leavers** are the highest risk. Access has to come off everywhere, immediately.
4. Automation from a **source of truth** keeps the lifecycle fast, consistent, and auditable.
5. In regulated industries, IAM is also about **proving** access was correct, not only controlling it.
