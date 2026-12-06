# How do I run an AI ads agent workflow in n8n?

Channel: Cross-channel, reporting, competitor research  
Schedule: Mondays 8:00, daily 7:00, Thursdays 9:00, or on chat

## When to use it

You want the Sprites MCP server driven by n8n's MCP Client Tool and an AI Agent, with the result posted to Slack or email.

## The workflows

Import the JSON files from the [sprites-ai/n8n-workflows](https://github.com/sprites-ai/n8n-workflows) repo.

| Workflow | Trigger | What it does | Sprites tools it can use |
|---|---|---|---|
| Weekly ad performance brief to Slack | Mondays 8:00 | Last 7 days vs the 7 before, per channel, three biggest movers, posted to Slack | `analyze` (read-only) |
| Daily wasted ad spend check by email | Daily 7:00 | Wasted spend, biggest first, with the fix Sprites queued for approval | `optimize` |
| Weekly competitor ad watch to Slack | Thursdays 9:00 | What your competitors are advertising now, plus three test ideas | `research` (read-only) |
| Chat with your ad accounts | n8n chat | Ask about Google, Meta, LinkedIn, TikTok, Reddit and Microsoft Ads in plain words | `analyze`, `optimize`, `research`, `create_creative`, `change`, `launch` |

## Use one

1. In n8n: Workflows, Import from file (or paste the JSON onto the canvas).
2. Open the Sprites MCP node and create an MCP OAuth2 API credential with server URL `https://mcp.sprites.ai/mcp`, then Connect and sign in to Sprites. You need a Sprites account with your ad accounts connected in its integrations menu.
3. Add an Anthropic credential to the Claude chat model node (or swap in another chat model node).
4. Fill in Settings (Slack channel id, email addresses, competitors), add the Slack or SMTP credential, run it once, then activate.

Built and checked on n8n 2.48 (AI Agent 3.1, MCP Client Tool 1.4), per the n8n-workflows README.

## What you get back

Every change Sprites proposes waits as an approval card in Sprites. Nothing in your ad accounts changes until a person approves it there.

## Learn more

- [sprites-ai/n8n-workflows on GitHub](https://github.com/sprites-ai/n8n-workflows)
- [Sprites MCP server](https://www.sprites.ai/mcp)
- [All workflows](../README.md)
