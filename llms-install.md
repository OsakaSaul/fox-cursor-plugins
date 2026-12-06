# Install the Fox family MCP servers (for Cline and other agents)

These are remote servers. Nothing is built or run locally. Add them to the MCP settings file:

```json
{
  "mcpServers": {
    "foxapis-free": { "url": "https://foxapis.com/mcp/free", "type": "streamableHttp" },
    "foxapis": {
      "url": "https://foxapis.com/mcp/data",
      "type": "streamableHttp",
      "headers": { "Authorization": "Bearer YOUR_FOXAPIS_API_KEY" }
    },
    "mentionfox": { "url": "https://mentionfox.com/mcp", "type": "streamableHttp" }
  }
}
```

- foxapis-free needs no key (four lookups, a small daily limit from one connection).
- foxapis needs the user's own key. Ask the user for it; never invent one. A free key with no card is at https://foxapis.com/trial/
- mentionfox asks the user to sign in the first time a tool runs.
- Rules for answers: cite each record's link; say "not checked" when a search did not run; give no verdict. Full text: plugins/fox-family/rules/fox-family.mdc
