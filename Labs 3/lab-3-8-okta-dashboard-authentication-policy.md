# Lab 3.8 — Add Rules Based on Network Zones to the Okta Dashboard Authentication Policy

**Path:** Implement Security Policies  
**Platform:** Okta Admin Console  
**Lab Guide Version:** Okta 2025.10  
**Status:** ✅ Completed

---

## Objective

Add rules to the Okta Dashboard authentication policy that change what a
user has to do to sign in, depending on where they're signing in from.

---

## Scenario

The company wants these requirements when someone signs in to Okta and opens
the dashboard:

- **Deny** access from restricted countries
- **Allow** access from a public network, but only with a hardware-protected
  possession factor that requires user interaction
- **Allow** access from the corporate network with a possession factor that
  requires user interaction

The changes get rolled out in phases, starting with the **Pilot Users**
group.

One safety note from the guide that I took seriously: when you test
authentication policy rules for the Okta Dashboard, don't assign yourself to
the rule. If you make a mistake, you can lock yourself out of the org. I
scoped everything to Pilot Users, a group I'm not in.

---

## What I did

I went to **Security > Authentication Policies > App sign-in**, opened the
**Okta Dashboard** policy, and added three rules.

### Rule 1: Restricted Countries (priority 1)

| Setting | Value |
|---------|-------|
| IF user's group | At least one of: Pilot Users |
| AND user's IP is | Not in zone: Allowed Countries |
| THEN access is | Denied |

I checked that this rule was priority 1 and that the rule summary showed
Access: Denied.

### Rule 2: Public Network (priority 2)

| Setting | Value |
|---------|-------|
| IF user's group | At least one of: Pilot Users |
| AND user's IP is | Not in zone: Corporate Network |
| THEN access is | Allowed after successful authentication |
| User must authenticate with | Any 2 factor types |
| Possession factor constraints | Hardware protected, require user interaction (any interaction) |
| Authentication methods | Any method that can meet the requirement |
| Prompt for authentication | Every time user signs in to resource |

I checked that **Okta Verify – TOTP is not** in the list of authenticators
that satisfy this rule, and that it was priority 2.

### Rule 3: Corporate Network (priority 3)

| Setting | Value |
|---------|-------|
| IF user's group | At least one of: Pilot Users |
| AND user's IP is | In zone: Corporate Network |
| THEN access is | Allowed after successful authentication |
| User must authenticate with | Any 2 factor types |
| Possession factor constraints | Require user interaction (any interaction) |
| Authentication methods | Any method that can meet the requirement |
| Prompt for authentication | Every time user signs in to resource |

This time I checked that **Okta Verify – TOTP is** in the list, and that the
rule was priority 3.

The one setting that differs between Rules 2 and 3 is the **hardware
protected** constraint. That one setting is what removes the TOTP code option
on the public network.

---

## How I tested it

I tested both network rules as Krista Scott, using a different browser
window, and checked the System Log as the admin each time.

**Testing the public network rule:**

1. I changed the **Corporate Network** zone to `10.10.10.10`. My real IP was
   no longer in the zone, so Okta treated me as being on a public network.
2. I entered Krista's username and selected Next.
3. **Enter a code (Okta Verify)** was **not** an available option.
4. I signed in with a push notification and signed out.
5. In the System Log I searched for **evaluation of sign-on policy**, opened
   the top result, and confirmed the event had a target for the **Public
   Network Rule**.

**Testing the corporate network rule:**

1. I changed the Corporate Network zone back to my current IP address.
2. I entered Krista's username, selected Next, then **Verify with something
   else**.
3. This time **Enter a code (Okta Verify)** **was** available.
4. I signed in with a code and password and signed out.
5. In the System Log, the top **evaluation of sign-on policy** event had a
   target for the **Corporate Network Rule**.

I didn't test the Restricted Countries rule by signing in from outside the
allowed country. The guide only has me confirm the rule is configured to deny
and sits at priority 1.

---

## Why the rule order matters

Okta checks the rules from top to bottom and stops at the first one that
matches. So the order matters:

1. Someone outside the allowed countries hits **Restricted Countries** first
   and is denied. They never get as far as the other rules.
2. Someone in an allowed country but off the corporate network matches
   **Public Network** and has to use a hardware-protected factor.
3. Someone on the corporate network matches **Corporate Network** and gets
   the lighter requirement.

If I'd put the deny rule last, a person in a restricted country could match a
more permissive rule first.

---

## Why this matters

**Where you sign in from changes how risky the sign-in is.** A sign-in from
the office network is less risky than one from a random public network, and
this policy reflects that. It doesn't skip authentication on the corporate
network. It just asks for something lighter.

**Hardware-protected is the stronger requirement.** A TOTP code is a number
someone could be tricked into typing into a fake page. Requiring a
hardware-protected factor on the public network takes that option away when
the risk is higher.

**Testing and checking the log is part of the job.** Seeing the "Public
Network Rule" and "Corporate Network Rule" targets in the System Log was my
proof that the policy did what I thought it did.

**Piloting protects the admin and the users.** Starting with a small group
means a mistake in the rules doesn't lock everybody out at once.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Authentication policy rules | Built three rules on the Okta Dashboard policy |
| Network zones as conditions | Used Allowed Countries (Lab 3.2) and Corporate Network (Lab 3.1) |
| Rule priority | Deny first, public network second, corporate network third |
| Possession factor constraints | Hardware protected vs. user interaction only |
| Phased rollout | Scoped all three rules to Pilot Users |
| System Log verification | Confirmed which rule fired using "evaluation of sign-on policy" events |

---

## What I took away

The part that made it click for me was the testing. Changing the Corporate
Network zone to a fake IP and watching the "Enter a code" option disappear
made the difference between the two rules obvious. Putting the real IP back
and seeing the option return, then confirming both in the System Log, showed
me the policy working end to end.

I also noticed how much of this lab depended on earlier ones. The two network
zones from Labs 3.1 and 3.2 and the Pilot Users group are what the rules are
built on. Without that groundwork, none of this would work.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the three rule configurations, the rule list showing priorities
> 1, 2, and 3, the Corporate Network zone changed to 10.10.10.10, the sign-in
> screen without "Enter a code," the sign-in screen with it, and the System
> Log events showing the Public Network Rule and Corporate Network Rule
> targets.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 3.1** — Add an IP network zone for the corporate network
- **Lab 3.2** — Add a dynamic network zone for allowed countries
- **Lab 3.5** — Add an enrollment policy for Okta Verify
- **Lab 3.7** — Add a rule to the default global session policy

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
