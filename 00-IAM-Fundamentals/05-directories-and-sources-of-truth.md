# Directories and Sources of Truth

## In my own words
A **directory** is where identities are stored: the list of users, groups, and
their attributes that other systems look up. A **source of truth** (also called
the system of record) is the system whose data **wins** when two systems
disagree. Good IAM starts with knowing where each piece of identity data comes
from.

## Common directories
| Directory | What it is | Where it fits |
| --- | --- | --- |
| Active Directory (AD) | Microsoft's on-premises directory. Organizes users and computers into domains and OUs, uses security groups for access and Group Policy for settings | Traditional workplaces, Windows networks; Project 2 |
| LDAP | The protocol many directories (including AD) use to look up and authenticate identities | Legacy apps that query the directory directly |
| Okta Universal Directory | Okta's cloud directory. Can hold users directly or pull them from AD, HR, or other sources | Cloud SSO and lifecycle; Project 1 |
| Microsoft Entra ID | Microsoft's cloud directory for Microsoft 365 and Azure | Microsoft-heavy organizations; Project 3 |

## Attributes
An **attribute** is a piece of information on a profile: name, email, job
title, department, manager, location, employment status. Attributes drive
automation: group rules, app assignments, and access policies all read them.
If an attribute is wrong, everything built on it is wrong too.

## Source of truth
- **HR** is usually the source of truth for **people**: who works here, their
  start date, department, manager, and status.
- **AD** is often the source of truth for **legacy network access**.
- The IdP (Okta or Entra) often becomes the **hub** that pulls from the source
  of truth and pushes to apps.
- Different attributes can have different sources: HR might own department,
  while IT owns the email address.

**The rule:** fix data at the source. If you correct a department in an app but
not in HR, the next sync overwrites your fix.

## Applying it to my examples
- **Pharmacy:** HR is the source of truth for employees. When a technician is
  promoted to pharmacist in HR, that change should flow to the directory, then
  to the pharmacy system and cabinet access.
- **School district:** the student information system (SIS) is the source of
  truth. Rostering platforms like Clever or ClassLink read from it and update
  every learning app.

## Key takeaways
1. Directories store identities; the source of truth decides which data is correct.
2. Attributes like department and status drive group membership and access.
3. HR is usually the source of truth for people; the IdP connects it to apps.
4. Fix data at the source, or the next sync will undo your change.
