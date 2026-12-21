# Lab 3.5 — Add an Enrollment Policy for Okta Verify

**Path:** Implement Security Policies  
**Platform:** Okta Admin Console  
**Lab Guide Version:** Okta 2025.10  
**Skill level:** Intermediate  
**Estimated completion time:** 30–40 minutes  
**Status:** ✅ Completed

---

## Objective

Create a custom authenticator enrollment policy that controls where and
for whom Okta Verify enrollment is permitted — allowing enrollment only
from geographically approved locations and denying it everywhere else —
and validate the policy by testing enrollment behavior for a user in
the Pilot Users group.

---

## Business scenario

The organization wants to ensure that Okta Verify enrollment only occurs
from countries in the approved geographic zone. Allowing enrollment from
anywhere in the world creates risk: a threat actor who has compromised
a user's password could enroll their own device in Okta Verify from a
foreign location, granting themselves persistent MFA access to the
victim's account.

As the IAM administrator, I created a custom enrollment policy named
Okta Verify Enrollment Policy, scoped it to the Pilot Users group for
phased rollout, configured two rules — one to allow enrollment from
allowed countries and one to deny enrollment from all other locations
— and tested the policy to confirm expected behavior.

This lab demonstrates a complete policy deployment workflow: design,
scope, configure, test, and verify. The phased rollout pattern
using a pilot group is a standard enterprise change management
practice that appears across multiple labs in Path 3.

---

## What I configured

### Step 1 — Created the enrollment policy

From the Okta Admin Console, I navigated to **Security > Authenticators**
and selected the **Enrollment** tab. I added a new policy with the
following values:

| Field | Value |
|-------|-------|
| Policy name | Okta Verify Enrollment Policy |
| Policy description | Require enrollment in Okta Verify |
| Assign to groups | Pilot Users |

In the Authenticators section, I set the following:

| Authenticator | Enrollment requirement |
|---------------|----------------------|
| Okta Verify | Required |
| Password | Required |
| All others | Optional |

I created the policy.

**Why assign to Pilot Users first:**
Scoping a new enrollment policy to a pilot group before rolling it
out org-wide is a risk management practice. If the policy has an
unintended consequence — blocking legitimate enrollment, locking
users out — the impact is contained to a small, known group.
Issues can be identified and resolved before the policy affects
the entire organization. This is the phased rollout pattern, and
it is the professional standard for IAM policy deployment.

**Critical safety note documented during lab:**
When testing enrollment policies, the administrator should not
assign themselves to the policy group. If a misconfiguration blocks
enrollment and the administrator is subject to the policy, they
risk locking themselves out of the org. Assigning the policy to
a group the administrator is not in — or explicitly excluding the
administrator from policy rules — is a production safety discipline.

### Step 2 — Created the Allow Enrollment rule

Within the new policy, I added the first rule:

**Rule name:** Allow Enrollment from Allowed Countries

**IF condition:**

| Field | Value |
|-------|-------|
| IF User's IP is | In zone: Allowed Countries |

**THEN condition:**

| Field | Value |
|-------|-------|
| THEN Enrollment is | Allowed for all authenticators |

I created the rule.

### Step 3 — Created the Deny Enrollment rule

I added a second rule to the same policy:

**Rule name:** Deny Enrollment

**IF condition:** Default (catches all traffic not matched by
higher-priority rules)

**THEN condition:**

| Field | Value |
|-------|-------|
| THEN Enrollment is | Denied |

I created the rule and verified that the Deny Enrollment rule was
set to **priority 2** — evaluated only when the Allow Enrollment
rule does not match.

**Why two rules are needed:**
Okta enrollment policies evaluate rules in priority order and stop
at the first match. Without an explicit Deny rule, traffic that
does not match the Allow rule falls through to the Default Policy,
which may permit enrollment. Adding an explicit Deny rule as the
lowest-priority catch-all ensures that only traffic from allowed
countries can enroll — everything else is blocked definitively,
not by default policy inheritance.

### Step 4 — Tested the enrollment policy

I opened an incognito browser and signed in as Krista Scott
(krista.scott) — a member of the Pilot Users group — to test
the policy.

Upon sign-in, I confirmed that Okta Verify was presented as
**Required now**, consistent with the enrollment policy's
Required setting for Okta Verify. I set up Okta Verify on a
mobile device for the account, verified successful sign-in,
and signed out.

**What the test confirmed:**
- The policy correctly identified Krista Scott as a Pilot Users
  group member
- The Allow Enrollment rule matched (user's IP was in the
  Allowed Countries zone)
- Okta Verify enrollment proceeded successfully
- The policy enforced Okta Verify as required for this user

---

## Policy rule priority and evaluation order

Understanding how Okta evaluates enrollment policy rules is
critical to designing policies that behave as intended:

```
User attempts to enroll in Okta Verify
              │
              ▼
Policy: Okta Verify Enrollment Policy
(applies to Pilot Users group)
              │
              ▼
Rule 1 — Priority 1: Allow Enrollment from Allowed Countries
   IF User's IP is in Allowed Countries zone → MATCH?
              │
         Yes  │  No
              │   └──────────────────────────────┐
              ▼                                  ▼
   Enrollment allowed              Rule 2 — Priority 2: Deny Enrollment
   for all authenticators          Default catch-all → Enrollment denied
```

**What happens if no custom policy applies:**
If a user is not in the Pilot Users group, the custom Okta Verify
Enrollment Policy does not apply to them. They fall through to the
Default Policy, which may have different enrollment rules. This is
the intended behavior during a phased rollout — the new policy
applies only to the pilot group until it is expanded.

---

## The phased rollout pattern in enterprise IAM

This lab implements a deployment pattern that appears across
multiple labs in Path 3 and is standard practice in enterprise
IAM change management:

| Phase | Action | Purpose |
|-------|--------|---------|
| 1. Design | Define policy rules and expected behavior | Ensure policy logic is correct before deployment |
| 2. Scope to pilot | Assign policy to a small, known group | Contain impact of any unintended consequences |
| 3. Test | Validate behavior with a pilot user | Confirm policy works as designed in the live environment |
| 4. Monitor | Review system logs for unexpected events | Catch edge cases not anticipated during design |
| 5. Expand | Extend policy to additional groups or org-wide | Roll out with confidence after pilot validation |

In Labs 3.5 and 3.8, the Pilot Users group serves as the rollout
vehicle. The pattern itself is transferable to any policy type —
authentication policies, session policies, password policies —
and to any IAM platform, not just Okta. It is a fundamental
discipline of responsible policy deployment.

---

## Enrollment policy in the context of the MFA architecture

This lab completes the three-layer MFA architecture framework
introduced across Labs 3.3 and 3.4:

| Layer | Lab | What was configured |
|-------|-----|---------------------|
| Authenticator settings | 3.4 | Device passcode/biometric required for Okta Verify enrollment |
| Enrollment policy | 3.5 | Okta Verify enrollment allowed only from Allowed Countries; denied elsewhere; required for Pilot Users |
| Authentication policy | 3.8 | Factor requirements for accessing the Okta Dashboard, differentiated by network zone |

A user enrolling in Okta Verify now passes through all three layers:
their device must be protected (authenticator setting), their network
location must be permitted (enrollment policy), and the factor they
enroll will be evaluated against the authentication policy requirements
when they next sign in. Each layer adds a control; together they form
a coherent, defense-in-depth MFA architecture.

---

## Why this matters

**Enrollment security is as important as authentication security.**
An MFA system is only as strong as its enrollment process. If an
attacker can enroll their own device in a victim's MFA factor —
by compromising the victim's password and enrolling from an
unrestricted location — they have effectively taken over the
account's second factor. Geographic enrollment restrictions close
this attack vector by ensuring that new MFA device enrollment can
only happen from trusted locations.

**The Allow/Deny rule pattern is a security design principle.**
Configuring an explicit allow rule followed by an explicit deny
rule — rather than relying on default policy fallthrough — is
the more secure and auditable approach. The intent of the policy
is unambiguous: enrollment is permitted from allowed countries
and denied everywhere else. Relying on default policy inheritance
for the deny behavior introduces ambiguity and makes the policy
harder to audit and explain to stakeholders.

**Pilot group deployment reduces organizational risk.** Rolling
out a new enrollment policy to the entire org simultaneously
creates a single high-stakes moment: if the policy is wrong,
everyone is affected at once. The pilot group approach distributes
that risk across time — the policy is validated on a small group
first, then expanded with confidence. This pattern applies to
any significant IAM configuration change.

**Policy assignment to groups, not individuals, is a scalability
principle.** The Pilot Users group can have members added or
removed without touching the policy configuration. The policy
governs the group; group membership governs the individuals.
This separation means the IAM administrator manages two
independent concerns — policy logic and group membership —
without coupling them, which keeps both simpler and more
maintainable.

---

## Key concepts applied

| Concept | Application in this lab |
|---------|------------------------|
| Custom enrollment policy creation | Built Okta Verify Enrollment Policy with group scope and authenticator requirements |
| Geographic enrollment restriction | Allowed enrollment only from Allowed Countries zone |
| Explicit deny rule | Added catch-all Deny Enrollment rule to block all non-matching traffic |
| Rule priority and evaluation order | Configured Allow (priority 1) before Deny (priority 2) for correct evaluation |
| Phased rollout via pilot group | Scoped policy to Pilot Users for controlled deployment |
| Administrator self-lockout prevention | Documented and applied the discipline of not including self in pilot policy group |
| Three-layer MFA architecture completion | Placed enrollment policy in context of authenticator settings and authentication policy |

---

## Lessons learned

The two-rule structure — explicit allow followed by explicit deny
— was the most important design decision in this lab. The temptation
when building a policy is to only write the affirmative rule: allow
enrollment from allowed countries. But without the deny rule, users
outside the allowed zone fall through to the default policy, which
may permit enrollment. The explicit deny rule removes that ambiguity
completely. Writing security policies with explicit deny as the
default — rather than relying on implicit fallthrough — is a security
engineering discipline that translates across platforms and policy
systems.

The pilot group pattern also landed with more weight in this lab
than in earlier labs. The safety note about not assigning the
administrator to the pilot group made the risk concrete: a
misconfigured enrollment policy could prevent the administrator
from enrolling their own MFA device, effectively locking them out
of the org. The discipline of testing policies on accounts you do
not depend on for admin access is something I will carry into any
production IAM environment.

Finally, placing this lab in the three-layer MFA architecture
framework completed a picture that had been building across Labs
3.3, 3.4, and 3.5. Authenticator settings govern device requirements.
Enrollment policy governs where and for whom enrollment is permitted.
Authentication policy governs what factors are required for access.
Understanding which layer controls which behavior is what makes
effective MFA troubleshooting possible — and this lab completed
that framework.

---

## Screenshots

> 📁 Screenshots for this lab are available in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: Enrollment tab showing new Okta Verify Enrollment Policy,
> policy configuration with Pilot Users group assignment and Required
> authenticator settings, Allow Enrollment from Allowed Countries rule
> configuration, Deny Enrollment rule configuration, rule priority
> verification showing Allow at priority 1 and Deny at priority 2,
> Krista Scott sign-in showing Okta Verify as Required now, and
> successful enrollment and sign-in confirmation.

*Replace the link above with your actual Google Drive or GitHub-hosted
screenshot folder link.*

---

## Related labs

- **Lab 3.2** — Add a dynamic network zone for allowed countries *(created
  the Allowed Countries zone referenced in the Allow Enrollment rule —
  the zone definition from Lab 3.2 is what makes geographic enrollment
  restriction possible here)*
- **Lab 3.4** — Enforce user verification when enrolling in Okta Verify
  *(authenticator-level settings configured in Lab 3.4 apply during the
  enrollment process governed by this lab's policy — both layers affect
  the enrollment experience)*
- **Lab 3.6** — Manage registered devices *(devices enrolled in Okta
  Verify through this policy appear in the device registry — Lab 3.6
  covers how administrators manage those registered devices)*
- **Lab 3.8** — Add rules based on network zones to the Okta Dashboard
  authentication policy *(authentication policy layer that completes
  the three-layer MFA architecture — Pilot Users group and Allowed
  Countries zone appear in both labs, showing how the same
  infrastructure serves multiple policy purposes)*

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
