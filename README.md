# helpdesk-feature-researcher

A Claude Code agent that researches how Zendesk, Zoho Desk, BoldDesk, Freshdesk, Help Scout and Linear implement a feature, then recommends a functional (and optionally technical) approach for Frappe Helpdesk.

## Install

In Claude Code:

```
/plugin marketplace add RitvikSardana/helpdesk-feature-researcher
/plugin install helpdesk-feature-researcher@helpdesk-feature-researcher
```

Or without the plugin system, copy `agents/helpdesk-feature-researcher.md` into `~/.claude/agents/`.

## Use

Run Claude Code inside a bench that has the Helpdesk app, then ask:

```
do research on merge tickets
research SLA escalation and give me a technical approach
```
