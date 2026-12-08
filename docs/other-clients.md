# Fifth Room in other MCP apps

Fifth Room is a remote server over Streamable HTTP. No account and no API key.

- URL: `https://fifthroom.ai/mcp`
- Transport: Streamable HTTP (stateless, JSON responses)

## VS Code

Use the VS Code button in the [README](../README.md), or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "fifthroom": {
      "type": "http",
      "url": "https://fifthroom.ai/mcp"
    }
  }
}
```

## Cline

In `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "fifthroom": {
      "type": "streamableHttp",
      "url": "https://fifthroom.ai/mcp"
    }
  }
}
```

More in [llms-install.md](../llms-install.md).

## Apps that only speak stdio

Bridge with `mcp-remote`:

```json
{
  "mcpServers": {
    "fifthroom": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://fifthroom.ai/mcp"]
    }
  }
}
```

## Check the server by hand

```bash
curl -s https://fifthroom.ai/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

The answer lists these tools: `list_services`, `get_service`, `list_projects`, `get_project`, `list_insights`, `get_insight`, `search_insights`, `get_contact_info`, `send_enquiry`.
