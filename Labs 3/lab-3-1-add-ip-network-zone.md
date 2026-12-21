# Lab 3.1 — Add an IP Network Zone for the Corporate Network

**Path:** Implement Security Policies  
**Platform:** Okta Admin Console  
**Lab completed:** June 2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Add an IP zone using gateway IPs.

---

## Scenario

I needed to create a corporate network zone that I could use later in
security policies.

---

## What I did

1. From the Admin Console I went to **Security > Networks**.
2. Selected **Add zone > IP Zone**.
3. Entered **Corporate Network** as the zone name.
4. Under the Gateway IPs field, I selected my **current IP address** to add
   it to the list.
5. Saved the changes.
6. On the Networks page, I confirmed the zone showed as **active**.

---

## What a network zone is

A zone is a named group of network locations. On its own it doesn't block or
allow anything. It just gives the network a name that policies can refer to
later. In this path, the Corporate Network zone comes back in Lab 3.8, where
it decides which authentication rule applies to a sign-in.

Okta asks for **gateway IPs**, which as I understand it is the public IP
address a network uses to reach the internet. That's what Okta sees when
someone signs in, not the individual device's address inside the network.

---

## Why this matters

**Policies need something to point at.** I can't write a rule like "if the
user is on the corporate network" until the corporate network exists in Okta
as a zone. This lab was the setup step for that.

**One zone, many policies.** Because the zone has a name, I can use it in
more than one policy. If the company's IP address ever changes, I update the
zone in one place instead of editing every policy.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| IP network zone | Created Corporate Network using a gateway IP |
| Zone as a policy condition | Set it up now so later labs can use it |

---

## What I took away

Nothing in this lab changed how anyone signs in. It was all groundwork. I
liked seeing how much of Path 3 depends on small setup steps like this one,
since the later policies wouldn't work without it.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the Add zone > IP Zone form with my IP added, and the Networks
> page showing Corporate Network as active.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 3.2** — Add a dynamic network zone for allowed countries
- **Lab 3.8** — Add rules based on network zones to the Okta Dashboard authentication policy

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*
