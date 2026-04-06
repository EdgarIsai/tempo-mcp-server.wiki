# Environment Variables Reference

Set these in your MCP client config under `"env"`, or in a `.env` file when running locally.

## Variables

| Variable | Required | Description | Example |
|---|---|---|---|
| `TEMPO_API_TOKEN` | Yes | Your Tempo API token | `abc123...` |
| `JIRA_API_TOKEN` | Yes | Jira API token or OAuth 2.0 access token | `abc123...` |
| `JIRA_EMAIL` | Yes (Basic auth only) | Your Jira account email address | `you@example.com` |
| `JIRA_BASE_URL` | Yes | Your Jira instance URL | `https://your-org.atlassian.net` |
| `JIRA_AUTH_TYPE` | No | Auth method: `basic` (default) or `bearer` | `bearer` |
| `JIRA_TEMPO_ACCOUNT_CUSTOM_FIELD_ID` | No | Custom field ID for Tempo account linking | `10234` |

## Notes

- When using `JIRA_AUTH_TYPE=bearer`, `JIRA_EMAIL` is not required — the user is identified from the token.
- `JIRA_TEMPO_ACCOUNT_CUSTOM_FIELD_ID` is only needed if your Tempo instance requires worklogs to be linked to an account. See [Tempo Account Custom Field](Tempo-Account-Custom-Field) for how to find the value.
