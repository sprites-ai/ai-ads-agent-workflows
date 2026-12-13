# How do I get a weekly ad account audit across every channel?

Channel: Reporting
Schedule: Mondays, 7am

## When to use it

You want a fix list every Monday, separate from the Monday performance brief that compares last week with the week before.

## The prompt

Paste into Claude, ChatGPT, Cursor, Codex or Gemini CLI with the Sprites MCP server connected. See [setup](../setup/claude-code.md).

```text
Set up an autopilot that runs every Monday at 7am: audit every connected ad account for the last 7 days. For each channel, list spend, results, the campaigns that spent with no results, and one change to make. Propose only. Do not apply changes.
```

## Make it recurring

This is an autopilot starter. Paste the prompt. Sprites proposes the schedule and you confirm it. Cadence: Mondays, 7am. The [Monday performance brief](weekly-ad-performance-brief-autopilot.md) is the week-over-week numbers. This one is the fix list.

## What you get back

A fix list per connected channel: spend, results, campaigns that spent with nothing to show, and one proposed change. The change waits on an approval card. You approve, edit or decline it.

## Learn more

- [Sprites autopilots](https://www.sprites.ai/autopilots)
- [Sprites Ads MCP](https://www.sprites.ai/ads-mcp)
- [All workflows](../README.md)
