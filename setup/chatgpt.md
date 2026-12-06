# How do I connect ChatGPT to the Sprites ads MCP server?

ChatGPT is configured in the app, not with a file.

1. Settings, Security and login, turn on Developer mode.
2. Settings, Plugins, + to create an app.
3. Paste `https://mcp.sprites.ai/mcp`, set Authentication to OAuth, tick the trust box, Create, and connect.

The URL must be exactly `https://mcp.sprites.ai/mcp`. Every sign-in is bound to that address, so a variant of it is refused.

Next: [pick a workflow](../README.md). Config source: [sprites-ai/ads-mcp-servers](https://github.com/sprites-ai/ads-mcp-servers/tree/main/configs).
