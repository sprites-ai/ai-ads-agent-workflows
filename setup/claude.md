# How do I connect Claude and Claude Desktop to the Sprites ads MCP server?

Claude (claude.ai and Claude Desktop) is configured in the app, not with a file.

1. Settings, Customize, Connectors, then + and Add custom connector.
2. Paste `https://mcp.sprites.ai/mcp`, click Add, then Connect.
3. Leave Advanced settings empty: Sprites publishes its own OAuth client metadata.

On Team and Enterprise an Owner adds it once under Organization settings, Connectors.

There is no `claude_desktop_config.json` here on purpose. Claude Desktop connects to remote servers through the same custom connector screen as claude.ai, so no local bridge process is needed.

The URL must be exactly `https://mcp.sprites.ai/mcp`. Every sign-in is bound to that address, so a variant of it is refused.

For Claude Code, see [Claude Code setup](claude-code.md). Next: [pick a workflow](../README.md). More on [Claude Ads with Sprites](https://www.sprites.ai/claude-ads).
