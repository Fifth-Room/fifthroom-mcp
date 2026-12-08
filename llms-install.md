# Fifth Room MCP: install for Cline and other agents

Fifth Room is a remote MCP server. There is nothing to clone, build or install, and no API key.

Add this to the Cline MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "fifthroom": {
      "url": "https://fifthroom.ai/mcp",
      "type": "streamableHttp"
    }
  }
}
```

Tools: `list_services`, `get_service`, `list_projects`, `get_project`, `list_insights`, `get_insight`, `search_insights`, `get_contact_info`, `send_enquiry`. All read-only except `send_enquiry`, which sends a message to the Fifth Room team and is called only after the user confirms.

Check it works: ask "Which Fifth Room service fits a team that retypes supplier invoices by hand?"
