# Fifth Room in Cursor

The server URL is `https://fifthroom.ai/mcp`. No account and no API key.

## One click

Use the Cursor button at the top of the [README](../README.md). Cursor shows the server and asks you to confirm.

## By hand

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "fifthroom": {
      "url": "https://fifthroom.ai/mcp"
    }
  }
}
```

Open Cursor Settings, then MCP, and check that fifthroom shows 9 tools.

## Writes

Only `send_enquiry` writes anything. It sends a real message to the Fifth Room team, so check the text and confirm before it is sent.
