# How do I exclude Apple Search Ads search terms that spent with no installs?

Channel: Apple Ads

## When to use it

You want the queries people actually typed that spent money and never installed the app.

## The prompt

Paste into Claude, ChatGPT, Cursor, Codex or Gemini CLI with the Sprites MCP server connected. See [setup](../setup/claude-code.md).

```text
Ask Sprites which Apple Ads search terms spent money in the last 30 days with no install. Name Apple Ads.
```

```text
Have Sprites add those terms as negative keywords on the campaign or ad group. Show the list on an approval card first.
```

## What you get back

The search terms with spend and no installs, and a proposed negative-keyword change. Anything that changes an account comes back as an approval card first. You approve, edit or decline it.

## Learn more

- [Apple Ads MCP from Sprites](https://www.sprites.ai/apple-ads-mcp)
- [All workflows](../README.md)
