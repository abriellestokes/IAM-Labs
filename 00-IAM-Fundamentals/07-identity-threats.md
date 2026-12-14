# Identity Threats

## In my own words
Most breaches today involve identity: attackers would rather **log in** than
break in. Knowing the common attacks and which control stops each one is how
IAM connects to security.

## Common attacks and how to stop them
| Attack | How it works | How to stop it |
| --- | --- | --- |
| Phishing | A fake site or email tricks a user into entering their password or code | Phishing-resistant MFA (passkeys, FIDO2, Okta FastPass), user awareness |
| Credential stuffing | Attackers try usernames and passwords leaked from other sites | MFA, breached-password checks, no password reuse |
| Password spraying | Attackers try a few common passwords against many accounts to avoid lockouts | MFA, banning common passwords, detecting many failed sign-ins across accounts |
| MFA fatigue (push bombing) | Attackers spam push approvals until the user taps "Approve" | Number matching, limiting push attempts, phishing-resistant factors |
| Adversary-in-the-middle (AiTM) | A phishing proxy sits between the user and the real site, passing the real login through and stealing the session | Phishing-resistant MFA, which won't work on the fake site |
| Session hijacking/token theft | Attackers steal a session cookie or token and use it without needing to sign in | Short session lifetimes, binding sessions to devices, continuous risk checks that end suspicious sessions |
| SIM swapping | Attackers move a victim's phone number to their own SIM to receive SMS codes | Avoid SMS as a factor |
| Orphaned accounts | Accounts of people who left are still active and unmonitored | Automated deprovisioning, access reviews |
| Privilege escalation | Attackers or insiders gain more access than intended, often through admin roles | Least privilege, just-in-time admin access (PIM), monitoring admin changes |
| Leaked machine credentials | API keys or service account passwords end up in code or logs | Secrets management, short-lived tokens, rotating credentials (NHI controls) |

## Detection
Prevention isn't enough. **Identity threat detection and response (ITDR)**
watches sign-ins and sessions for signs of attack: impossible travel, sudden
spikes in failed logins, or a session that suddenly changes device. Logs like
the Okta System Log and Entra sign-in logs are where investigations start.

## Applying it to my examples
- **Pharmacy:** a shared counter login makes attacks and misuse impossible to
  trace. Individual sign-ins with badge taps fix both.
- **School district:** password spraying against student accounts is common
  because student passwords are often simple and follow patterns. MFA for
  staff and monitoring for spraying help.

## Key takeaways
1. Attackers target identities because logging in is easier than breaking in.
2. Not all MFA stops all attacks: push and codes can be phished; passkeys and
   FastPass can't.
3. After sign-in, the **session** becomes the target, so session controls matter too.
4. Lifecycle gaps (orphaned accounts, privilege creep) are threats, not just
   housekeeping.
5. Logs and detection matter as much as prevention.
