# Tempo Account Custom Field

If your Tempo instance requires worklogs to be linked to an **account**, you need to tell the server which Jira custom field stores that account data.

## Do You Need This?

You likely need this if:
- Your team tracks time against client accounts or billing categories in Tempo
- Creating a worklog without it results in an error about a missing account
- Your Jira tickets have an "Account" field in the sidebar

## How to Find the Custom Field ID

1. Open any Jira ticket in your browser that has an **Account** field visible
2. Open **DevTools** (`F12` on Windows/Linux, `Cmd+Option+I` on Mac)
3. Go to the **Elements** (or **Inspector**) tab
4. Use the element picker to click on the Account field in the Jira UI
5. Look at the surrounding HTML — you're looking for an attribute or element name like `customfield_10234`
6. The number after `customfield_` is your field ID

## Setting the Variable

Once you have the ID, add it to your environment:

```bash
JIRA_TEMPO_ACCOUNT_CUSTOM_FIELD_ID=10234
```

Or in your MCP client config:

```json
{
  "env": {
    "JIRA_TEMPO_ACCOUNT_CUSTOM_FIELD_ID": "10234"
  }
}
```
