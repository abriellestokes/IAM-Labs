# Securing and Governing AI Agents with Okta and Amazon Bedrock AgentCore

Hands-on workshop by Okta and AWS · December 15, 2026 · Virtual

## Overview

AI agents need identities too. In this workshop, I deployed a two-agent banking
assistant on Amazon Bedrock AgentCore and secured it with Okta, so that every
agent action is tied to the human it's acting for, limited to exactly what that
request needs, and logged.

The scenario: a bank branch operations assistant. A **Supervisor agent** takes
the user's request and hands banking work to a **Payments agent**, which can
list branches, read account balances, check rates, and send wire transfers.
The goal was to make sure the agents never hold standing permissions of their
own.

## Environment

- **AWS:** temporary account provided through AWS Workshop Studio
- **Okta:** workshop demo org (Okta Workforce Identity), with the AI agents
  registered in Universal Directory
- **Tools:** Amazon SageMaker Studio (JupyterLab terminal), Amazon Bedrock
  AgentCore (Runtime, Gateways, Policy), AWS Systems Manager Parameter Store,
  AWS CloudFormation, Amazon CloudFront

## How it fits together

```
User signs in with Okta
        |
        v
Web app (CloudFront)
        |
        v
Supervisor agent  --(token exchange)-->  Agent-to-agent gateway
        |
        v
Payments agent
        |
        v
Payments gateway
  - verifies the token came from Okta
  - interceptor swaps it for a token scoped to ONE tool
  - Cedar policy engine enforces branch limits and a wire ceiling
        |
        v
Banking tools (branches, balances, rates, wire transfer)
```

The user's identity is carried through every hop, and the permission passed
along gets narrower at each step.

## What I did

### Lab 1: Collected the Okta configuration
- Copied the tenant's generated configuration and the Payments agent's private key.
- Created the one credential that couldn't be pre-provisioned: an Okta API
  token, scoped to my admin account.

### Lab 2: Deployed the agents
- Loaded the Payments agent's private key and the configuration into SageMaker
  Studio.
- Ran a script that published every setting to **AWS Systems Manager Parameter
  Store**. Client secrets, the API token, and the private key were stored as
  encrypted **SecureString** parameters instead of being hardcoded.
- Deployed both agents to AgentCore Runtime, along with the gateways, token
  exchange interceptors, and policy engines.

### Lab 3: Validated the deployment
- Confirmed both agents (Supervisor and Payments) were deployed with status
  **Active** in the AgentCore console.
- Reviewed how the Payments agent is locked down: it only accepts signed tokens
  from my Okta authorization server, for its own audience, from the Supervisor's
  client.

### Lab 4: Test the agents (not completed)
Lab 4 was the hands-on test of each control. Sign-in failed with an Okta
redirect URI error (see Troubleshooting), and I ran out of lab time before
completing it. The planned tests covered branch boundaries, Okta Verify
approval before a wire transfer, a spending ceiling, content guardrails, and
deactivating an agent's identity in Okta.

## Security controls in this design

| Control | What it does | Why it matters |
| --- | --- | --- |
| Agents as Okta identities | Each AI agent is registered in Universal Directory | Agents can be governed, audited, and deactivated like any other identity |
| On-behalf-of tokens | Tokens name both the human (subject) and the agent (actor) | Every action traces back to the person who asked |
| Per-tool scoped tokens | A gateway interceptor mints a token for only the tool being called | A question about rates can't be turned into a money transfer |
| Policy engine (Cedar) | Default-deny rules at the gateway, including branch boundaries and a wire ceiling | Limits hold even if the model is tricked |
| Human-in-the-loop approval | Wire transfers require an Okta Verify push | High-impact actions need a person's approval |
| Encrypted secrets | Credentials stored as SecureString parameters | No secrets hardcoded in agent code |
| Kill switch | The agent's Okta identity can be deactivated | Stops a misbehaving agent immediately |

## Troubleshooting

Most of my time went into getting the deployment script to run. These are the
issues I hit and how I fixed them.

**1. `$'\r': command not found` and `set: pipefail: invalid option name`**
- **Cause:** the script picked up Windows line endings (`\r\n`) when I copied
  it, and bash read the hidden `\r` as part of each command.
- **Fix:** stripped the carriage returns, then reran:
  ```bash
  sed -i 's/\r$//' ~/update_ssm_params.sh ~/run_update_ssm_params.sh
  ```

**2. JupyterLab "File Changed" and "File Load Error" popups**
- **Cause:** I changed the file from the terminal while it was open in the
  editor, so the editor and the file on disk had different versions. My edits
  were being saved to the wrong copy.
- **Fix:** chose the right version (Revert to load the disk copy, or Overwrite
  to save the editor copy), closed the editor tab, and confirmed the change from
  the terminal before running anything.

**3. `OKTA_API_TOKEN is not set` / `!var: unbound variable`**
- **Cause:** the script validates 13 required settings. The token line was
  still a placeholder on disk, even though it looked filled in.
- **Fix:** checked each variable from the terminal without printing any secret
  values, found the token was the one missing, and confirmed it before rerunning:
  ```bash
  grep -c '^OKTA_API_TOKEN="REPLACE_ME"' ~/update_ssm_params.sh   # should be 0
  ```
- **Lesson:** Okta shows an API token only once. I created a new token, then
  revoked the extra ones afterward.

**4. Okta `400 Bad Request`: redirect_uri must be a Login redirect URI**
- **Cause:** the web app's Okta login settings still pointed at `localhost`
  instead of the deployed CloudFront address. Okta only redirects to URIs
  registered exactly on the app.
- **Fix:** update the app's sign-in redirect URI to
  `https://<cloudfront-domain>/api/auth/callback` and its sign-out redirect URI
  to the CloudFront address, and remove the localhost entries.

## Key takeaways

1. **AI agents are non-human identities** and need the same lifecycle,
   least-privilege, and audit controls as people, plus a way to shut them off.
2. **The agent should never hold standing permissions.** Access is minted per
   request, for one user and one tool, outside the agent.
3. **Security belongs at the gateway, not in the prompt.** Policy and token
   scope still hold if the model is talked into cooperating.
4. **Secrets belong in an encrypted store**, not in code or config files.
5. **Small configuration details matter.** A line ending or a redirect URI can
   stop a deployment, so checking assumptions from the terminal saves time.

## Screenshots

<!-- Add your own screenshots here. Blur org URLs, IDs, and any secrets. -->
<img width="1592" height="169" alt="JupyterLab" src="https://github.com/user-attachments/assets/0ed61407-2502-4c1c-9fef-fff9b5075b68" />
<img width="686" height="260" alt="JupyterLab_terminal" src="https://github.com/user-attachments/assets/ae33ef4d-b21d-4fd5-a921-3cc01c8520b3" />
<img width="655" height="288" alt="Jupyter script error" src="https://github.com/user-attachments/assets/b9a988a1-8ca3-4ddb-a889-f2f898d55e21" />
<img width="492" height="414" alt="Okta Token creation" src="https://github.com/user-attachments/assets/9ff1fb98-1980-4cf2-b40a-b3655780fcc7" />
<img width="696" height="460" alt="JupyterLab script success" src="https://github.com/user-attachments/assets/4fee97aa-9645-4663-9bea-6e12953a90ca" />
<img width="813" height="539" alt="JupyterLab script success2" src="https://github.com/user-attachments/assets/0338f2aa-3c5a-4b47-9ffd-b22862b30306" />
<img width="1579" height="348" alt="Inbound Auth" src="https://github.com/user-attachments/assets/45c7fe65-611b-45e4-a641-82546b9fbef1" />
<img width="696" height="384" alt="Okta Login" src="https://github.com/user-attachments/assets/b37c2433-3156-4811-bf53-8d15003e0644" />
<img width="1030" height="553" alt="AWS CloudFormation Outputs" src="https://github.com/user-attachments/assets/86c534cb-118f-4758-97d5-1e5f915aa42d" />
<img width="591" height="256" alt="Payments_gateway" src="https://github.com/user-attachments/assets/4540f873-c158-4d75-ae8c-817dd2a8e979" />
<img width="1594" height="633" alt="Anycompany_bank_supervisor" src="https://github.com/user-attachments/assets/b467db9f-2723-49f2-8999-bfe903c0ed2e" />
<img width="1610" height="651" alt="Anycompany_bank_payments" src="https://github.com/user-attachments/assets/67dc16b4-ca36-46b3-ab13-9a87c2d85843" />
<img width="514" height="475" alt="Anycompany Bank lab" src="https://github.com/user-attachments/assets/adb560c8-3942-43a8-b1f5-6e407acf0791" />
<img width="436" height="691" alt="Anycompany_bank_login_error" src="https://github.com/user-attachments/assets/057889fa-f827-4c9c-84d5-209c7de196bf" />

---

*Workshop content and lab environment provided by Okta and AWS. This write-up
is my own summary of what I configured and learned.*
