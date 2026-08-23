# Installation and First Run

## A. Install OpenClaw

Follow the official installation instructions rather than pinning an old command:

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

Then:

```bash
openclaw onboard
openclaw doctor
```

For Windows, use the official PowerShell installer or WSL2.

## B. Create the four agents

Run:

```bash
openclaw agents add master-coach --workspace ~/.openclaw/workspace-master-coach --non-interactive
openclaw agents add cissp-coach --workspace ~/.openclaw/workspace-cissp-coach --non-interactive
openclaw agents add banking-simulator --workspace ~/.openclaw/workspace-banking-simulator --non-interactive
openclaw agents add executive-examiner --workspace ~/.openclaw/workspace-executive-examiner --non-interactive
```

Make Master Coach the default agent if it is not already:

```bash
openclaw config set agents.entries.master-coach.default true
```

Then verify:

```bash
openclaw agents list --bindings
```

## C. Copy the agent files

For each agent, copy the matching `SOUL.md` and `AGENTS.md` from this repository into that agent's workspace.

Example:

```bash
cp openclaw/agents/master-coach/SOUL.md ~/.openclaw/workspace-master-coach/SOUL.md
cp openclaw/agents/master-coach/AGENTS.md ~/.openclaw/workspace-master-coach/AGENTS.md
```

Repeat for the other three agents.

## D. Knowledge base

For the first prototype, copy:

```text
knowledge/
scenarios/
```

into the Master Coach workspace:

```bash
cp -R knowledge ~/.openclaw/workspace-master-coach/
cp -R scenarios ~/.openclaw/workspace-master-coach/
```

Later, we can build a proper RAG/vector layer.

## E. Provider credentials

Do not put API keys in the repository.

Use the OpenClaw trusted environment, for example:

```text
~/.openclaw/.env
```

The exact provider variable depends on the provider you select. Keep it outside Git.

## F. Verify

```bash
openclaw doctor
openclaw agents list --bindings
openclaw gateway status
```

Then open the OpenClaw Control UI and send:

```text
/today
```

or:

```text
Teach me CISSP Domain 1 from a Director-at-a-bank perspective.
```
