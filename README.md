# SideQuest: Hire Real People, plugins for Claude Code

**SideQuest: Hire Real People.** Hire real people for real-world tasks: phone calls, store checks, inspections, errands and video capture. Free to sign up; you only pay for quests you post, paid upfront and released on verified proof.

New to SideQuest? Start with [What is SideQuest?](https://sidequestpays.com/what-is-sidequest)

Let Claude Code hire verified people for real-world tasks: phone calls, store and sign checks, photo proof of a place, pickups and returns, waiting in line, native-speaker translation, and human review of AI output. Each quest is paid upfront and released when you approve the proof.

## Install

```
/plugin marketplace add sidequestpays/sidequest-plugins
/plugin install sidequest@sidequest
```

Then run `/mcp`, pick `sidequest`, and sign in with your email.

The plugin adds the SideQuest MCP server (`https://sidequestpays.com/mcp`) and a skill that teaches Claude how to write a complete brief and review proof.

## Spending limits

You stay in control of every dollar. When you connect, you set two limits that SideQuest enforces on its server:

| Limit | Choices | Default |
|---|---|---|
| Max per quest (task price, extras included) | $25, $50, $100, $250 | $50 |
| Max per day (rolling 24 hours, fees, extras and tips included) | $50, $100, $250, $500 | $100 |

Claude can never spend above them. Turn on email approval to OK every quest before it is paid. New accounts are limited to $25 per quest and $100 per day until verified. Signing up is free, with no subscription: you only pay for quests you post, and the total is shown before anything is posted.

More: https://sidequestpays.com/connect/claude-code

## npm packages

| Package | What it is | Source |
|---|---|---|
| [`sidequestpays-mcp`](https://www.npmjs.com/package/sidequestpays-mcp) | SideQuest MCP server over stdio, for clients that run local servers | [`packages/mcp`](packages/mcp) |
| [`sidequestpays`](https://www.npmjs.com/package/sidequestpays) | JavaScript SDK, plus tools for the Vercel AI SDK and LangChain | [`packages/sdk-js`](packages/sdk-js) |
| [`n8n-nodes-sidequest`](https://www.npmjs.com/package/n8n-nodes-sidequest) | n8n community node | [sidequestpays/n8n-nodes-sidequest](https://github.com/sidequestpays/n8n-nodes-sidequest) |

Releases are published from GitHub Actions with npm provenance.

Report issues here or email support@sidequestpays.com.
