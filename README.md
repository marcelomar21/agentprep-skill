# AgentPrep — Claude Code Skill (discontinued)

> **AgentPrep was shut down on August 31, 2026.** The API, the website, the Telegram bot and the
> checkout are offline, and license keys no longer work. This repository stays public as a
> reference for how the skill was built. **Installing it will not give you a working product.**

AgentPrep was a prep coach for Anthropic's Claude certifications. This skill ran the Socratic
tutoring inside Claude Code: the LLM engine was the customer's own Claude Code subscription, so
the AgentPrep backend never called an LLM. The skill shipped no question content; everything came
live from the AgentPrep API.

## What is worth reading here

The whole skill is one file, [`agentprep/SKILL.md`](agentprep/SKILL.md), kept as it was when the
product closed. It mentions prices, endpoints and links that no longer exist. What it shows:

- **A product with no LLM cost on the server.** The API returned the raw material (questions,
  explanations, progress) and the user's own agent did the tutoring.
- **Access enforced by the API, not by the skill.** The skill sent a license key and rendered what
  came back. It held no entitlement logic and no exam content.
- **A skill that speaks three languages** (en / pt-BR / es) from a single set of instructions.
- **A small, stated footprint.** Two Markdown files, no dependencies, no install step, and local
  state kept under `~/.agentprep/`.

The original README, with the install and usage instructions, is in the
[history](https://github.com/marcelomar21/agentprep-skill/blob/5a8a864fbd2bdcea3b7bdb9dfc5221a094e1425f/README.md).

## If you installed it

```bash
rm -rf ~/.claude/skills/agentprep
rm -rf ~/.agentprep   # removes the saved license key and local preferences
```

## Who built it

[Marcelo Mendes](https://github.com/marcelomar21). Current work: [AI Journey](https://aijourney.agency).
