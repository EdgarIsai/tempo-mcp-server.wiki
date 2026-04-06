# Setup: NPX

The easiest way to use this server — no installation required.

## Claude Desktop

1. Open your MCP client config file:
   - **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

2. Add the following:

```json
{
  "mcpServers": {
    "Jira_Tempo": {
      "command": "npx",
      "args": ["-y", "@fluentdata-ai/tempo-mcp-server"],
      "env": {
        "TEMPO_API_TOKEN": "your_tempo_api_token",
        "JIRA_API_TOKEN": "your_jira_api_token",
        "JIRA_EMAIL": "your_email@example.com",
        "JIRA_BASE_URL": "https://your-org.atlassian.net",
        "JIRA_TEMPO_ACCOUNT_CUSTOM_FIELD_ID": "optional_id"
      }
    }
  }
}
```

3. Restart Claude Desktop.

### Claude CLI

Alternatively, if you have the [Claude CLI](https://modelcontextprotocol.io/docs/tools/claude-desktop-cli) installed, you can add it with:

```bash
claude mcp add-json --scope user Jira_Tempo '{
  "command": "npx",
  "args": ["-y", "@fluentdata-ai/tempo-mcp-server"],
  "env": {
    "TEMPO_API_TOKEN": "your_tempo_api_token",
    "JIRA_API_TOKEN": "your_jira_api_token",
    "JIRA_EMAIL": "your_email@example.com",
    "JIRA_BASE_URL": "https://your-org.atlassian.net",
    "JIRA_TEMPO_ACCOUNT_CUSTOM_FIELD_ID": "optional_id"
  }
}'
```

> [!TIP]
> If your Tempo setup uses a custom field for **Account**, you can provide its ID in `JIRA_TEMPO_ACCOUNT_CUSTOM_FIELD_ID`. See [Tempo Account Custom Field](Tempo-Account-Custom-Field) for how to find it.

## Cursor

Use the one-click install button on the [npm package page](https://www.npmjs.com/package/@fluentdata-ai/tempo-mcp-server), or manually add the same config block above to your Cursor MCP settings.

## Windsurf

Add the same config block to your Windsurf MCP settings file. Restart Windsurf after saving.

## Verifying It Works

Once configured, ask your AI client: _"What Tempo tools do you have available?"_ It should list `retrieveWorklogs` and `createWorklog`.
