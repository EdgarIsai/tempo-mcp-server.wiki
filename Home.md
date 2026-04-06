# Tempo MCP Server
test

A [Model Context Protocol](https://modelcontextprotocol.io/) server that connects AI clients (Claude, Cursor, Windsurf) to your Tempo time-tracking instance in Jira. Use natural language to log, review, edit, and delete worklogs without leaving your editor.

## Quick Navigation

| Section | Description |
|---|---|
| [Getting Started](Prerequisites-and-API-Tokens) | Prerequisites, API tokens, and setup guides |
| [Using the Server](Logging-Time) | How to log time, review worklogs, and more |
| [Configuration](Environment-Variables-Reference) | All environment variables and advanced config |
| [Troubleshooting](Invalid-API-Tokens) | Common errors and debugging tools |
| [Contributing](Local-Dev-Setup-and-PR-Guide) | Local dev setup and PR process |

## Available Tools

| Tool | Description |
|---|---|
| `retrieveWorklogs` | Fetch worklogs for a date range |
| `createWorklog` | Log time to a Jira issue |
| `bulkCreateWorklogs` | Create multiple worklogs at once *(currently disabled)* |
| `editWorklog` | Update an existing worklog |
| `deleteWorklog` | Remove a worklog |
