# Invalid API Tokens

The most common errors when first setting up the server are authentication failures.

## Invalid Tempo Token

**Error message:**
```
Invalid API token. Please check your Tempo API token and try again.
```

**Cause:** `TEMPO_API_TOKEN` is missing, wrong, or expired.

**Fix:**
1. Go to **Tempo → Settings → API Integration**
2. Delete the old token and create a new one
3. Update `TEMPO_API_TOKEN` in your config and restart the client

## Invalid Jira Token

**Symptom:** A 401 error when the server tries to look up an issue or the current user.

**Cause:** `JIRA_API_TOKEN` is missing, wrong, or expired.

**Fix:**
1. Go to [Atlassian API tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Delete the old token and create a new one
3. Update `JIRA_API_TOKEN` in your config and restart the client

## Auth Type Mismatch

**Symptom:** 401 errors even though your token looks correct.

**Cause:** You're using an OAuth 2.0 Bearer token but `JIRA_AUTH_TYPE` is set to `basic` (or not set at all), or vice versa.

**Fix:** Make sure `JIRA_AUTH_TYPE` matches the token you're using:

- API token from Atlassian account settings → use `JIRA_AUTH_TYPE=basic` (or omit it)
- OAuth 2.0 access token → use `JIRA_AUTH_TYPE=bearer` and remove `JIRA_EMAIL`
