# Federation and Provisioning

## In my own words
**Federation** lets one trusted system vouch for who you are so that you can sign in
to many apps without a separate password for each. It's how single sign-on
(SSO) works.

**Provisioning** is creating, updating, and removing accounts in those apps
automatically, so the right accounts exist before anyone signs in and disappear
when they leave.

The difference: federation handles **signing in**; provisioning handles
**whether the account exists and what it contains**. Most organizations need
both, because SSO alone doesn't delete an account when someone leaves.

### Key terms
- **Identity provider (IdP):** the system that authenticates the user and
  vouches for them (for example, Okta or Entra ID).
- **Service provider (SP)/relying party (RP):** the app that trusts the IdP
  (for example, Salesforce or ServiceNow).
- **Assertion/token:** the signed message the IdP sends the app saying who the
  user is.

## Protocols

| Protocol | What it does (2 sentences) | Where I've used it or will use it |
| --- | --- | --- |
| SAML 2.0 | The IdP sends the app a signed XML message (an assertion) saying who the user is and what attributes they have. It's the long-standing standard for workforce SSO into business apps. | My Okta–Salesforce SSO lab; Project 1 (app 1); Project 3 (Entra enterprise app); Project 4 (ServiceNow) |
| OAuth 2.0 | A framework for **authorization**: it gives an app an access token so it can call an API on a user's or service's behalf, limited by scopes. It doesn't tell the app who the user is by itself. | Okta API mini-project (service app with scopes **coming soon**); offboarding script (coming soon) |
| OpenID Connect (OIDC) | An identity layer built on OAuth 2.0 that adds an **ID token** (a JWT) saying who signed in. It's the modern standard for web and mobile app sign-in. | Project 1 (app 2) |
| SCIM | A standard REST API (with JSON) for creating, updating, and deactivating users and groups in apps. It's how an IdP keeps app accounts in sync automatically. | Project 4 (provisioning to ServiceNow); Okta Learning's Automate User Provisioning path |

**Related from my experience:** in education, rostering platforms like
**Clever** and **ClassLink** play the role of the IdP and the provisioning
engine together. They sync students, teachers, and classes from the student
information system into learning apps (provisioning) and give students and
teachers one sign-in to reach those apps (SSO). ClassLink's rostering is based
on **OneRoster**, an education data standard that does a similar job to SCIM.
I supported Clever and ClassLink rostering during onboarding work at Amplify.

## SSO flow (SAML, service-provider-initiated)
1. The user opens the app (for example, Salesforce) and clicks sign in.
2. The app doesn't know the user yet, so it redirects them to the IdP (Okta)
   with an authentication request.
3. Okta checks whether the user already has a session. If not, it asks them to
   authenticate, including MFA if policy requires it.
4. Okta creates a signed SAML assertion with the user's identity and attributes.
5. The user's browser carries the assertion back to the app.
6. The app verifies the signature using Okta's certificate, matches the user,
   and signs them in.

**IdP-initiated** SSO skips steps 1–2: the user starts from the Okta dashboard
and clicks the app tile.

## Provisioning approaches
| Approach | How it works | Trade-off |
| --- | --- | --- |
| Manual | An admin creates accounts by hand | Slow, error-prone, accounts get missed at offboarding |
| Just-in-time (JIT) | The account is created the first time the user signs in through SSO | Easy, but doesn't update or remove accounts |
| SCIM/API provisioning | The IdP creates, updates, and deactivates accounts automatically | Full lifecycle coverage; needs app support |

## Applying it to my examples
- **Pharmacy:** staff signs in once (SSO) to reach the pharmacy system,
  scheduling, and training apps. When someone leaves, provisioning deactivates
  every account at once, not just their main login.
- **School district:** the SIS feeds OneRoster or SCIM provisioning into each
  learning app, and teachers use SSO so they aren't juggling passwords for every
  app.

## Key takeaways
1. Federation is about **signing in**; provisioning is about **accounts existing
   and being correct**. You need both.
2. SAML and OIDC handle SSO; OAuth handles **API authorization**; SCIM handles
   **provisioning**.
3. OAuth alone isn't for authentication. OIDC adds the ID token that identifies
   the user.
4. SSO without deprovisioning leaves orphaned accounts in apps.
5. Standards like SCIM and OneRoster replace manual work and fragile CSV imports
   with automated, consistent lifecycle management.
