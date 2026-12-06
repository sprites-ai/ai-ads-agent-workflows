# How do I connect Windsurf to the Sprites ads MCP server?

Server URL: `https://mcp.sprites.ai/mcp`. Sign-in is OAuth, and your client stores the token, never the file.

## Where it goes

`~/.codeium/windsurf/mcp_config.json`. Uses `serverUrl`.

## Config

```json
{
  "mcpServers": {
    "sprites": {
      "serverUrl": "https://mcp.sprites.ai/mcp"
    }
  }
}
```


Merge the `sprites` entry into an existing file rather than overwriting other servers.

The URL must be exactly `https://mcp.sprites.ai/mcp`. Every sign-in is bound to that address, so a variant of it is refused.

Next: [pick a workflow](../README.md). Config source: [sprites-ai/ads-mcp-servers](https://github.com/sprites-ai/ads-mcp-servers/tree/main/configs/windsurf).
