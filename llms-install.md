# Installing the Education Outcomes MCP server

It's a remote server, so there's nothing to install. Add it to Cline's MCP settings:

```json
{"mcpServers": {"education-outcomes": {"type": "streamableHttp", "url": "https://api.fromhereanywhere.com/learn/mcp"}}}
```

No API key is needed. To test it, call the `search` tool with the query "nursing Ohio State". All tools are
read-only. Free within the call limits; terms: https://learn.fromhereanywhere.com/terms/
