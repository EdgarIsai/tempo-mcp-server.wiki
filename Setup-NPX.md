# Setup: NPX

The easiest way to use this server — no installation required. This setup is primarily intended for users of the **Claude CLI** (not the desktop app).

## Claude CLI

### Option 1: Edit `~/.claude.json` directly

This works on **macOS, Linux, and Windows**.

Open `~/.claude.json` in any text editor, find the `mcpServers` key, and add the entry below. If the key doesn't exist yet, create it.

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

### Option 2: Use the CLI command (macOS / Linux)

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

**Windows note:** PowerShell handles JSON quoting differently — single-quoted strings aren't supported the same way. Use Option 1 (editing `~/.claude.json` directly) instead, or escape the double quotes in PowerShell:

```powershell
claude mcp add-json --scope user Jira_Tempo '{\"command\":\"npx\",\"args\":[\"-y\",\"@fluentdata-ai/tempo-mcp-server\"],\"env\":{\"TEMPO_API_TOKEN\":\"your_tempo_api_token\",\"JIRA_API_TOKEN\":\"your_jira_api_token\",\"JIRA_EMAIL\":\"your_email@example.com\",\"JIRA_BASE_URL\":\"https://your-org.atlassian.net\"}}'
```

> [!TIP]
> If your Tempo setup uses a custom field for **Account**, you can provide its ID in `JIRA_TEMPO_ACCOUNT_CUSTOM_FIELD_ID`. See [Tempo Account Custom Field](Tempo-Account-Custom-Field) for how to find it.

## Cursor

Use the one-click install button on the [npm package page](https://www.npmjs.com/package/@fluentdata-ai/tempo-mcp-server), or manually add the same config block above to your Cursor MCP settings.

## Windsurf

Open your Windsurf MCP config file:

- **macOS / Linux:** `~/.codeium/windsurf/mcp_config.json`
- **Windows:** `%USERPROFILE%\.codeium\windsurf\mcp_config.json`

Find the `mcpServers` key and add the entry below. If the key doesn't exist yet, create it.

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

Restart Windsurf after saving.

## Verifying It Works

Once configured, ask your AI client: _"What Tempo tools do you have available?"_ It should list `retrieveWorklogs` and `createWorklog`.
