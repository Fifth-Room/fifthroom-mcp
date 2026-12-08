# AGENTS.md

Instructions for AI coding agents working in this repository or using Fifth Room from a project of their own.

## What this repository is

Client configuration for the Fifth Room MCP server, two skills and plugin manifests. There is no code to build. The server is run by Fifth Room at `https://fifthroom.ai/mcp` (no sign-in) as part of fifthroom.ai.

Layout:

- `plugin.json`, `mcp.json`, `skills/`: an Agent Plugins package (https://agent-plugins.org). `mcp.json` names the server; each `skills/*/SKILL.md` is a skill.
- `.mcp.json`, `.vscode/mcp.json`: the same server for Claude Code, Cursor and VS Code.
- `.claude-plugin/`, `.cursor-plugin/`, `gemini-extension.json`: app specific manifests.
- `server.json`: the entry for the official MCP Registry, name `ai.fifthroom/mcp`.
- `chatgpt-plugin/`: the package for the ChatGPT app directory.
- `glama.json`, `skills.sh.json`, `llms-install.md`: directory and installer files.
- `assets/`: README art and the logo.

## Rules for changes here

- The server's tools are the source of truth. Before editing a manifest, call `tools/list` on `https://fifthroom.ai/mcp` (9 tools). Never list a tool the server does not have.
- Keep `plugin.json` within the Agent Plugins 1.0.0 schema: anything outside it goes under `extensions`.
- Bump `version` in `plugin.json`, `gemini-extension.json`, `server.json`, the Claude and Cursor manifests and `chatgpt-plugin/plugin.json` together.
- No em dashes or en dashes in any file. Only facts that are on fifthroom.ai or returned by the server's tools.
- Do not add secrets, tokens or personal details. The server needs none.
- `main` is the working branch. `release` holds the latest tagged release, which the Claude Code marketplace and the Gemini CLI extension install from.

## Checking a change

From the repo root:

```bash
for f in $(git ls-files '*.json'); do python3 -m json.tool "$f" >/dev/null || echo "BAD JSON: $f"; done
grep -rnP '\x{2014}|\x{2013}' --exclude-dir=.git . && echo "dash found" || echo "no dashes"
curl -s https://fifthroom.ai/mcp -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Compare the live tool list with `README.md`, `GEMINI.md`, `llms-install.md`, `docs/` and the skills.

## Using Fifth Room from your own code

- Start with https://fifthroom.ai/llms.txt.
- Fifth Room is based in Singapore, with offices in Singapore and the Philippines, and serves Southeast Asia.
- `send_enquiry` sends a real message to the team. Call it only after the user confirms, and never to test the connection.
- Do not state prices or results that the tools do not return.
