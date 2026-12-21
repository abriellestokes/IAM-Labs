# Identity & Access Management (IAM) Labs
Hi, I'm Abrielle. This repository is a living record of my hands-on IAM work. Each lab documents a real configuration in a live Okta org, so it shows what I can actually do, not just what I've studied. Every write-up covers what the lab was for, the steps I did, how I tested it, and what I took away from it.

My background spans technical/IT support, implementation, large-scale user onboarding, and ServiceNow administration. IAM is the natural evolution of that work: moving from managing access processes to engineering and securing the identity systems that power them.

The labs follow Okta's training lab guides, and the write-ups are my own notes on the work I did.

# A Note on Dates
**Most of this work was completed around mid-2026.** I added these write-ups to GitHub afterward, and I'm still editing and improving them. So the dates GitHub shows on the files and commits (December 2026 and later) reflect when I uploaded or edited the documentation, not when I did the labs.

Each lab write-up also lists when the lab was completed and when the write-up was last revised.

# What These Labs Cover
- Creating and managing users and their account statuses
- Building groups and automatic group rules, including the Okta Expression Language
- Network zones, authenticators, and enrollment policies
- Authentication, session, and password policies
- Checking the System Log to confirm that things worked

# Why These Labs Matter
Identity and Access Management is no longer a supporting IT function. It is the front line of enterprise security.

Attackers increasingly get in through exposed systems and misused access instead of fighting their way past defenses. IBM's 2026 X-Force Threat Intelligence Index reported a 44% year-over-year increase in attacks that began with exploitation of public-facing applications, and found that vulnerability exploitation was the leading cause of incidents, at 40%. At the same time, organizations are managing a rapidly expanding identity surface: not just employees and contractors, but APIs, bots, service accounts, and AI agents. Entro Security's 2025 report found non-human identities outnumbering human ones by 144 to 1 on average, up from 92 to 1 the year before.

These are hands-on labs in a live Okta org, built around the access control problems IAM engineers solve every day:

- Who should have access to what, and under what conditions?
- How do you enforce least privilege without breaking workflows?
- How do you detect when access has drifted beyond its original scope?
- How do you govern identities that aren't human at all?

Every lab is documented the way I'd document real work, with context, configuration decisions, observations, and lessons learned.

# Labs Index

- [Securing AI Agents with Okta and AWS (workshop)](okta-aws-ai-agents/README.md)

## Path 1: Define Your Users in Okta

- [Lab 1.1: Add a custom attribute](path-1-define-users/lab-1-1-add-custom-attribute.md)
- [Lab 1.2: Create users in Okta](path-1-define-users/lab-1-2-create-users-in-okta.md)
- [Lab 1.3: Manage user account statuses](path-1-define-users/lab-1-3-manage-user-account-statuses.md)
- [Lab 1.4: Test attribute mappings](path-1-define-users/lab-1-4-test-attribute-mappings.md)

## Path 2: Organize Users with Groups

- [Lab 2.1: Manually assign users to a group](path-2-organize-users-with-groups/lab-2-1-manually-assign-users-to-a-group.md)
- [Lab 2.2: Add a group rule based on group membership](path-2-organize-users-with-groups/lab-2-2-group-rule-based-on-group-membership.md)
- [Lab 2.3: Add a group rule based on a user attribute](path-2-organize-users-with-groups/lab-2-3-group-rule-based-on-user-attribute.md)
- [Lab 2.4: Use the Okta Expression Language in a group rule](path-2-organize-users-with-groups/lab-2-4-okta-expression-language-group-rule.md)

## Path 3: Implement Security Policies

- [Lab 3.1: Add an IP network zone for the corporate network](path-3-implement-security-policies/lab-3-1-add-ip-network-zone.md)
- [Lab 3.2: Add a dynamic network zone for allowed countries](path-3-implement-security-policies/lab-3-2-add-dynamic-network-zone.md)
- [Lab 3.3: Add Google Authenticator](path-3-implement-security-policies/lab-3-3-add-google-authenticator.md)
- [Lab 3.4: Enforce user verification when enrolling in Okta Verify](path-3-implement-security-policies/lab-3-4-enforce-user-verification-okta-verify.md)
- [Lab 3.5: Add an enrollment policy for Okta Verify](path-3-implement-security-policies/lab-3-5-add-enrollment-policy-okta-verify.md)
- [Lab 3.6: Manage registered devices](path-3-implement-security-policies/lab-3-6-manage-registered-devices.md)
- [Lab 3.7: Add a rule to the default global session policy](path-3-implement-security-policies/lab-3-7-global-session-policy.md)
- [Lab 3.8: Add rules based on network zones to the Okta Dashboard authentication policy](path-3-implement-security-policies/lab-3-8-okta-dashboard-authentication-policy.md)
- [Lab 3.9: Set up a password policy](path-3-implement-security-policies/lab-3-9-password-policy.md)

*More labs will be added here as they are completed and documented.*

# Connect

LinkedIn: https://www.linkedin.com/in/abrielle-stokes/
