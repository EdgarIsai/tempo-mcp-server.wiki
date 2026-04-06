# Setup: Local Clone

Clone the repo if you want to customize the server or contribute to development.

## Installation

```bash
git clone https://github.com/fluentdata-co/tempo-mcp-server.git
cd tempo-mcp-server
npm install
npm run build
```

## Connecting to an AI Client

In your MCP client config, point to the built file:

```json
{
  "mcpServers": {
    "Jira_Tempo": {
      "command": "node",
      "args": ["/ABSOLUTE/PATH/TO/tempo-mcp-server/build/index.js"],
      "env": {
        "TEMPO_API_TOKEN": "your_tempo_api_token",
        "JIRA_API_TOKEN": "your_jira_api_token",
        "JIRA_EMAIL": "your_email@example.com",
        "JIRA_BASE_URL": "https://your-org.atlassian.net"
      }
    }
  }
}
```

Replace `/ABSOLUTE/PATH/TO/` with the actual path on your machine.

## Development Mode

Use `npm run dev` to run the server directly in-process via `tsx` (no build step required). This is useful for rapid iteration, but note that it does **not** update `build/index.js` — your MCP client config still points to the built file.

### Local Environment Variables

When running in local development mode, the server uses a `.env` file to load environment variables. You can copy `.env.example` to `.env` and fill in your tokens.

```bash
cp .env.example .env
```

### Debugging and Testing

For testing tools interactively without an AI client, you can use the **MCP Inspector**. This provides a browser-based UI to test your MCP server.

```bash
npm run inspect
```

Alternatively, see [Debugging with the Inspector](Debugging-with-the-Inspector) for more details.

```bash
npm run dev
```
