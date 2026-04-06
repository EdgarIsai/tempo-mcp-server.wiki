# Reviewing & Editing Worklogs

## Retrieving Worklogs

Use `retrieveWorklogs` to fetch your logged time for a date range.

### Example Prompts

- _"Show my worklogs for this week"_
- _"Get my time logs from 2024-03-01 to 2024-03-31"_
- _"What did I log yesterday?"_

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `startDate` | String | Yes | Start of range in `YYYY-MM-DD` format |
| `endDate` | String | Yes | End of range in `YYYY-MM-DD` format |

### Output Format

Each worklog is returned as a line like:

```
TempoWorklogId: 12345 | IssueKey: PROJECT-123 | IssueId: 67890 | Date: 2024-03-15 | StartTime: 09:00 | Hours: 2.00 | Description: Code review
```

The `TempoWorklogId` is what you need to edit or delete a worklog.

## Editing a Worklog

> ⚠️ **This feature is currently disabled.**

`editWorklog` modifies an existing worklog. Documented here for reference when re-enabled.

### Example Prompts (when enabled)

- _"Change worklog 12345 to 3 hours"_
- _"Update worklog 12345 description to 'PR review and feedback'"_
- _"Move worklog 12345 to 2024-03-16"_

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `worklogId` | String | Yes | The `TempoWorklogId` from a retrieve result |
| `timeSpentHours` | Number | Yes | New hours value |
| `description` | String | No | New description |
| `date` | String | No | New date in `YYYY-MM-DD` format |
| `startTime` | String | No | New start time in `HH:MM` format |

## Deleting a Worklog

> ⚠️ **This feature is currently disabled.**

`deleteWorklog` removes a worklog. Use the `TempoWorklogId` from a retrieve result.
