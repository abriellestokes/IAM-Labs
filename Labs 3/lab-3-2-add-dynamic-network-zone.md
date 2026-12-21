# Lab 3.2 — Add a Dynamic Network Zone for Allowed Countries

**Path:** Implement Security Policies  
**Platform:** Okta Admin Console   
**Lab completed:** June 2026 (write-up revised December 2026)  
**Status:** ✅ Completed

---

## Objective

Add a dynamic zone using locations.

---

## Scenario

I needed to create an allowed countries network zone to use in security
policies.

---

## What I did

### Part 1: Found out which country I was signing in from

1. Went to **Reports > Reports**.
2. Under System log filters, selected **Authentication activity**.
3. Opened the top entry with the arrow on the left.
4. Selected **Expand All**.
5. In the **Client** section, found the **Country / region**.

The guide has an important note here: this is the country I have to include
in the Allowed Countries zone.

### Part 2: Created the zone

1. Went to **Security > Networks**.
2. Selected **Add zone > Dynamic Zone**.
3. Named it **Allowed Countries**.
4. In the Locations dropdown, searched for and selected the country I found
   in the System Log.
5. Did **not** select a state or region.
6. Saved, then confirmed the zone was **active** on the Networks page.

The guide says I can add more countries, but the one I'm signing in from has
to be in the list.

---

## Why I checked the log first

The later labs use this zone to deny things, like enrollment and dashboard
access, for anyone outside it. If I'd left my own country out, I could have
locked myself out of the org. Checking the System Log first meant I was
using the real country instead of guessing.

---

## IP zone vs. dynamic zone

| | IP zone (Lab 3.1) | Dynamic zone (this lab) |
|---|-------------------|-------------------------|
| Defined by | A specific IP address | A location (country) |
| Used for | Identifying the corporate network | Allowing or restricting by country |

---

## Where this zone gets used

Allowed Countries comes back three times later in Path 3:

- **Lab 3.5:** Okta Verify enrollment is only allowed from these countries
- **Lab 3.8:** Dashboard access is denied from outside these countries
- **Lab 3.9:** Self-service account recovery is only allowed from these
  countries

---

## Why this matters

**Most users only sign in from a few places.** If a company only operates in
certain countries, a sign-in from somewhere else is worth treating
differently. A country zone is a simple way to do that.

**It's not perfect.** Location is based on the IP address, so it's a useful
layer but I wouldn't treat it as the only protection.

---

## Key concepts

| Concept | How it showed up in this lab |
|---------|-----------------------------|
| Dynamic network zone | Created Allowed Countries based on location |
| System Log lookup | Used Authentication activity to find my sign-in country |
| Reusable zone | Set up for use in Labs 3.5, 3.8, and 3.9 |

---

## What I took away

The part I'll remember is checking the log before building the zone. It's a
small step, but it keeps a mistake from turning into a lockout. I also
liked seeing the two zones side by side: one for where a network is, and
one for which countries I trust.

---

## Screenshots

> 📁 Screenshots for this lab are in the
> [Lab Screenshots folder](https://drive.google.com/your-folder-link-here)
>
> Includes: the Authentication activity log with the Country / region field,
> the Dynamic Zone form, and the Networks page showing the zone as active.

*Replace the link above with your actual screenshot folder link.*

---

## Related labs

- **Lab 3.1** — Add an IP network zone for the corporate network
- **Lab 3.5** — Add an enrollment policy for Okta Verify
- **Lab 3.8** — Add rules based on network zones to the Okta Dashboard authentication policy
- **Lab 3.9** — Set up a password policy

---

*Part of the [IAM-Labs portfolio](https://github.com/abriellestokes/IAM-Labs)
by Abrielle Stokes*

