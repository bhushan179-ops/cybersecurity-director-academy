# Free Hosting Decision

## Recommended: Oracle Cloud Always Free

Use OCI when you want an always-on OpenClaw gateway with persistent local state.

Current Oracle documentation says Always Free resources do not expire. The current Ampere A1 allowance is 2 OCPU / 12 GB RAM total for Always Free tenants after the June 2026 quota change.

Recommended VM target:

- Ubuntu Linux
- 2 OCPU maximum
- 12 GB RAM maximum
- Use a single VM initially
- Keep OpenClaw state on the VM
- Back up the learning repository to GitHub

### OCI setup outline

1. Create an Oracle Cloud Free Tier account.
2. Choose the home region carefully.
3. Create an Always Free eligible VM.
4. Configure SSH.
5. Install Docker or Node/OpenClaw.
6. Clone this repository.
7. Run OpenClaw onboarding.
8. Create the four agents.
9. Copy the workspaces/prompts.
10. Configure your model provider.
11. Lock down the gateway with authentication and firewall rules.

## Render Free

Render can be used for experimentation, but do not treat the free filesystem as durable.

Free web services:
- sleep after 15 minutes of inactivity
- restart/wake on a new request
- lose local filesystem changes on restart/redeploy/spindown
- do not support persistent disks

Therefore Render is suitable only if:
- the source of truth is GitHub
- state is stored externally
- you accept cold starts

For this OpenClaw project, OCI Always Free is the better long-term zero-cost prototype host.
