# Fifth Room in Codex

The server URL is `https://fifthroom.ai/mcp`. No account and no API key.

## Add the server

```bash
codex mcp add fifthroom --url https://fifthroom.ai/mcp
```

Or add it by hand to `~/.codex/config.toml`:

```toml
[mcp_servers.fifthroom]
url = "https://fifthroom.ai/mcp"
```

Restart Codex, then ask: "What does a penetration test with Fifth Room cover?"

## Skills

The guides in [skills/](../skills) are plain `SKILL.md` files. Copy the folders you want into your Codex skills location, or point your agent at the repo and let it read them.

## Writes

Only `send_enquiry` writes anything. It sends a real message to the Fifth Room team, so check the text and confirm before it is sent.
