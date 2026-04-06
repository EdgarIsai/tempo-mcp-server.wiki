# Logging Time

Use the `createWorklog` tool to log time against a Jira issue.

## Example Prompts

Try these with Claude, Cursor, or Windsurf:

- _"Log 2 hours to PROJECT-123 today for code review"_
- _"Log 30 minutes to PROJECT-456 on 2024-03-15 for standup"_
- _"Log 1.5 hours to PROJECT-789 starting at 09:00 for feature work"_

## Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `issueKey` | String | Yes | Jira issue key, e.g. `PROJECT-123` |
| `timeSpentHours` | Number | Yes | Hours to log (positive number) |
| `date` | String | Yes | Date in `YYYY-MM-DD` format |
| `description` | String | No | Notes for the worklog |
| `startTime` | String | No | Start time in `HH:MM` format |

## Notes

- `billableSeconds` is automatically set to match `timeSpentSeconds` — no need to specify it separately.
- If you provide a `startTime`, the response will show both the start and calculated end time.
- The issue key must exist in your Jira instance and be accessible with your credentials.
