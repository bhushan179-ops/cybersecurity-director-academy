# Cybersecurity Director Academy — OpenClaw Starter

A practical CISSP + Banking Cybersecurity Director learning system for OpenClaw.

## What this starter contains

Version 0.1 has four agents:

1. **Master Coach** — orchestrates learning and maintains the Director-level learning model.
2. **CISSP Coach** — teaches the eight CISSP domains and distinguishes exam knowledge from implementation.
3. **Banking Simulator** — creates realistic banking cybersecurity/GRC/risk scenarios.
4. **Executive Examiner** — challenges the learner as CISO, CRO, CIO, regulator, auditor and Board.

The design deliberately separates:
- CISSP/exam knowledge
- technical implementation
- GRC/control implementation
- cyber risk
- banking/regulatory context
- executive/Board communication

## Current OpenClaw approach

The repository is designed to be used as an external workspace/config source for OpenClaw rather than replacing the OpenClaw runtime itself.

OpenClaw currently reads JSON5 configuration from `~/.openclaw/openclaw.json`, supports multiple isolated agents under `agents.entries`, and gives each agent its own workspace/session store.

See the official documentation:
- https://docs.openclaw.ai/install
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/multi-agent

## Recommended free hosting

### Preferred: Oracle Cloud Always Free

For this project, OCI is the preferred zero-cost host because OpenClaw needs mutable state, sessions and workspaces. Oracle currently lists Always Free Compute, Block Volume and Object Storage. The current Always Free Ampere A1 allowance is 2 OCPU / 12 GB RAM total after the June 2026 change, so size the VM within the current free quota.

Use Ubuntu 24.04 or another supported Linux image and run OpenClaw using the official installer or Docker instructions.

### Alternative: Render Free

Render Free is useful for a disposable prototype, but Free web services sleep after 15 minutes and their local filesystem is ephemeral. Do not keep OpenClaw state, SQLite, learning progress or secrets only on the Render filesystem.

## Security baseline

Do not commit:
- API keys
- OAuth tokens
- passwords
- private certificates
- employer/customer information
- raw sensitive transcripts

Use environment variables or `~/.openclaw/.env` for provider credentials.

## First setup

1. Install OpenClaw using the official installer.
2. Run `openclaw onboard`.
3. Create the four agents using the commands in `docs/01-install.md`.
4. Copy each agent's `SOUL.md` and `AGENTS.md` into its OpenClaw workspace.
5. Copy `knowledge/` into the Master Coach workspace or use the repo as the workspace.
6. Configure the model provider using environment variables.
7. Start the gateway.
8. Run the smoke tests in `docs/03-smoke-tests.md`.

## Important knowledge-base rule

Do not place a complete copyrighted CISSP study guide in this repository unless you have the necessary rights. Use the official ISC2 exam outline, your own notes, public standards/regulations, and licensed material you are entitled to use.

## Learning philosophy

Every topic follows:

CONCEPT → CISSP VIEW → TECHNICAL VIEW → BANKING VIEW → GRC VIEW → RISK VIEW → REGULATORY VIEW → DIRECTOR VIEW → BOARD VIEW → SCENARIO → ASSESSMENT

The target is not only passing CISSP. The target is Director/CISO-level practical competence.
