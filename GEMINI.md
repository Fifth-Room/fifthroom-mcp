# Fifth Room for Gemini CLI

This extension connects Gemini CLI to Fifth Room, which does AI automation, cybersecurity and commerce growth for businesses in Singapore and Southeast Asia. The MCP server is at https://fifthroom.ai/mcp and needs no account.

## Tools

- `list_services`: lists Fifth Room's services across Build, Protect and Grow.
- `get_service`: returns one service: what it covers, common questions and its page.
- `list_projects`: lists the published project stories.
- `get_project`: returns one project story.
- `list_insights`: lists the articles on fifthroom.ai.
- `get_insight`: returns one article.
- `search_insights`: searches the articles by topic.
- `get_contact_info`: returns how to reach the team and where Fifth Room works.
- `send_enquiry`: sends your message to the Fifth Room team, only after you confirm.

## How to use them

- Answer about services, projects and articles from what the tools return, and link the pages.
- Do not invent prices, timelines or results.
- `send_enquiry` sends a real message to the Fifth Room team. Show the user what will be sent and call it only after they confirm. Never call it as a test.

## Skills

The `skills/` folder holds two `SKILL.md` guides: `fifthroom-service-guide` and `fifthroom-enquiry-brief`. Read the one that fits the request before calling the tools.

More: https://fifthroom.ai/llms.txt
