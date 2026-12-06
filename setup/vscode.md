# How do I connect VS Code and GitHub Copilot to the Sprites ads MCP server?

Server URL: `https://mcp.sprites.ai/mcp`. Sign-in is OAuth, and your client stores the token, never the file.

## Where it goes

`.vscode/mcp.json` (workspace). Top-level key is `servers`, with `"type": "http"`.

## Config

```json
{
  "servers": {
    "sprites": {
      "type": "http",
      "url": "https://mcp.sprites.ai/mcp"
    }
  }
}
```


Merge the `sprites` entry into an existing file rather than overwriting other servers.

The URL must be exactly `https://mcp.sprites.ai/mcp`. Every sign-in is bound to that address, so a variant of it is refused.

Next: [pick a workflow](../README.md). Config source: [sprites-ai/ads-mcp-servers](https://github.com/sprites-ai/ads-mcp-servers/tree/main/configs/vscode).
