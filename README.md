# helpdesk-feature-researcher

This is a Claude Code **agent** (a subagent, not a skill or plugin). It researches how Zendesk, Zoho Desk, BoldDesk, Freshdesk, Help Scout and Linear implement a feature, then recommends a functional (and optionally technical) approach for Frappe Helpdesk.

## Install

```
git clone https://github.com/RitvikSardana/helpdesk-feature-researcher
```

As an agent (recommended, keeps the research out of your main conversation):

```
cp helpdesk-feature-researcher/helpdesk-feature-researcher.md ~/.claude/agents/
```

As a skill (runs in your main conversation, invoked with `/helpdesk-feature-researcher`):

```
mkdir -p ~/.claude/skills/helpdesk-feature-researcher
cp helpdesk-feature-researcher/helpdesk-feature-researcher.md ~/.claude/skills/helpdesk-feature-researcher/SKILL.md
```

## Use

Run Claude Code inside a bench that has the Helpdesk app, then ask:

```
do research on merge tickets
research SLA escalation and give me a technical approach
```
