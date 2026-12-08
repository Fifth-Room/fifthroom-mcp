# Fifth Room in Claude

The server URL is `https://fifthroom.ai/mcp`. No account and no API key.

## Claude on the web and in the desktop app

1. Open Settings, then Connectors.
2. Choose Add custom connector.
3. Name it Fifth Room and paste `https://fifthroom.ai/mcp`.
4. Save. In a new chat, turn the connector on from the tools menu.

Then try: "Which Fifth Room service fits a team that retypes supplier invoices by hand?"

On Team and Enterprise plans an owner adds the connector once for the whole workspace.

## Claude Code

Plugin with the server and two skills:

```bash
/plugin marketplace add Fifth-Room/fifthroom-mcp#release
```

```bash
/plugin install fifthroom@fifthroom
```

Server only:

```bash
claude mcp add --transport http fifthroom https://fifthroom.ai/mcp
```

Check it with `claude mcp list`. Inside Claude Code, `/mcp` shows the tools.

## Writes

Only `send_enquiry` writes anything. It sends a real message to the Fifth Room team, so check the text and confirm before it is sent.
