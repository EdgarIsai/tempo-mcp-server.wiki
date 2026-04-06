# Prerequisites & API Tokens

Before installing the server, you need the following:

## System Requirements

- **Node.js 18+** — [Download here](https://nodejs.org/)
- A **Jira Cloud** instance
- A **Tempo** subscription connected to your Jira instance

## Getting a Tempo API Token

1. In Jira, go to **Tempo → Settings → API Integration**
2. Click **New Token**
3. Give it a name and copy the token value — you won't see it again

## Getting a Jira API Token

1. Go to [Atlassian API tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Click **Create API token**
3. Give it a label and copy the value

## Authentication Types

The server supports two ways to authenticate with the Jira API:

### Basic Authentication (default)

Uses your Jira email and the API token above. Set `JIRA_AUTH_TYPE=basic` (or omit it — this is the default).

### Bearer Token / OAuth 2.0

If you have an OAuth 2.0 access token (e.g. from an Atlassian OAuth app), use it as `JIRA_API_TOKEN` and set `JIRA_AUTH_TYPE=bearer`. You do **not** need to set `JIRA_EMAIL` in this mode.

## Next Steps

- [Setup via NPX](Setup-NPX) — recommended for most users
- [Setup via Local Clone](Setup-Local-Clone) — for development or customization
