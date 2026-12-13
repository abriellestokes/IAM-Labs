# Authentication

## In my own words
Authentication (AuthN) answers the question **"Are you really who you say you
are?"** It happens before authorization (AuthZ), which answers **"What are you
allowed to do?"**

A simple way to remember it: authentication is showing your ID at the door;
authorization is which rooms your badge opens once you're inside.

## The three factor types
| Factor type | What it is | Examples |
| --- | --- | --- |
| Something you **know** | A secret you remember | Password, PIN, security question |
| Something you **have** | A device or object you hold | Phone with an authenticator app, security key, smart card, badge |
| Something you **are** | A physical trait | Fingerprint, face scan |

**Multi-factor authentication (MFA)** means using factors from **two or more
different types**. A password plus a security question is still one type
(both are "know"), so it isn't true MFA.

## Comparing authenticators
| Authenticator | Factor type | Phishing-resistant? | Notes |
| --- | --- | --- | --- |
| Password | Know | No | Can be guessed, reused, phished, or leaked |
| Security questions | Know | No | Answers are often public or guessable |
| SMS or voice code | Have | No | Can be phished or intercepted (SIM swapping); NIST treats these as restricted |
| Email code or link | Have | No | Only as strong as the email account |
| Authenticator app code (TOTP) | Have | No | Better than SMS, but a fake site can still ask for the code |
| Push notification | Have | No | Open to MFA fatigue (spamming approvals); number matching helps |
| Okta FastPass | Have (+ are, with biometrics) | Yes | Checks it's talking to the real site and can check device health |
| Passkey / FIDO2 security key | Have (+ are or know to unlock) | Yes | Tied to the real website, so a fake site can't use it |
| Smart card (PIV/CAC) | Have + know (PIN) | Yes | Common in government and healthcare |

## Phishing resistance
An authenticator is **phishing-resistant** when a fake website can't capture it
and reuse it. Passkeys and FIDO2 keys do this by checking the website's real
address before they respond, so they simply won't work on a lookalike site.

Codes and push approvals aren't phishing-resistant because a person can be
tricked into typing the code or tapping "Approve" for an attacker.

## Passwordless
**Passwordless** means signing in without a password at all, usually with a
passkey, a security key, or Okta FastPass, unlocked with a fingerprint, face,
or device PIN. It's both more secure (nothing to steal or reuse) and easier for
users (nothing to remember or reset).

## Adaptive authentication and step-up
- **Adaptive (risk-based) authentication** changes what's required based on
  context: new device, unusual location, or risky network means more checks.
- **Step-up authentication** asks for a stronger factor only when someone tries
  something sensitive, even if they're already signed in.

## Applying it to my examples
**Pharmacy**
- Technicians and pharmacists sign in many times a shift, so a badge tap or
  fingerprint (passwordless) keeps things fast while ending shared logins.
- Opening the controlled-medications cabinet or approving a controlled
  prescription should trigger **step-up** authentication.

**School district**
- Young students can't manage passwords or MFA, so districts often use QR
  badges or simple picture passwords, with protection handled by the school
  network and devices.
- Teachers and admins handle student records protected by FERPA, so they
  should use MFA, ideally phishing-resistant.

## How strong is "strong enough"?
NIST SP 800-63B groups authentication into **Authenticator Assurance Levels**:
- **AAL1:** a single factor is acceptable (low-risk access).
- **AAL2:** two factors are required.
- **AAL3:** the strongest level; requires a phishing-resistant, hardware-backed
  authenticator.

The higher the risk of the data or action, the higher the level should be.

## Key takeaways
1. Authentication proves who you are; authorization decides what you can do.
2. Real MFA uses two **different** factor types.
3. Not all MFA is equal: SMS, codes, and push can be phished, while passkeys,
   FIDO2 keys, and Okta FastPass can't.
4. Passwordless improves both security and user experience.
5. Match the strength of authentication to the risk, and use step-up for
   sensitive actions.
