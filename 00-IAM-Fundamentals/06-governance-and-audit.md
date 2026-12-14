# Governance and Audit

## In my own words
**Identity governance and administration (IGA)** makes sure the right people
have the right access, **and that the organization can prove it**. Access
management controls who gets in; governance checks over time that access is
still correct and leaves a record that it was checked.

## Core parts of governance
| Practice | What it is | Why it matters |
| --- | --- | --- |
| Access requests | Users ask for access through a formal process with approvals | No one gets access informally or without a record |
| Access reviews (certifications) | Managers or app owners regularly confirm who still needs access, and remove what isn't needed | Catches privilege creep and orphaned accounts |
| Separation of duties (SoD) | Rules that stop one person from holding conflicting access | Prevents fraud and errors (e.g., creating and approving a payment) |
| Entitlement management | Knowing exactly which permissions exist in each app and who has them | You can't govern access you can't see |
| Audit logs | A record of who did what, when (sign-ins, access changes, admin actions) | Investigations and compliance evidence |

## Why compliance drives governance
Regulations require organizations to control and prove access:
- **SOX:** public companies must control access to financial systems.
- **HIPAA:** healthcare organizations must protect patient records.
- **FERPA:** schools must protect student records.

During an audit, an organization has to show **evidence**: completed access
reviews, approval records, and logs. Governance tooling makes that evidence
easy to produce.

## Common tools
Okta Identity Governance, Microsoft Entra ID Governance, SailPoint, and Saviynt.
ServiceNow is often used for the request and approval side.

## Applying it to my examples
- **Pharmacy:** a quarterly review confirms who has controlled-medications
  cabinet access. Any former technician or floater who no longer works there
  gets removed, and the review itself is saved as HIPAA evidence.
- **School district:** at the end of each school year, a review checks for
  graduated students and departed staff who still have accounts, protecting
  FERPA data.

## Key takeaways
1. Governance makes sure access stays correct **over time**, not just at
   onboarding.
2. Access reviews catch privilege creep and orphaned accounts.
3. Separation of duties prevents one person from completing sensitive tasks alone.
4. Compliance requires **proof**, so approvals, reviews, and logs must be recorded.
5. IGA is one of the largest areas of IAM hiring.
