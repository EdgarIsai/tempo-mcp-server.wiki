# Bulk Time Logging

> ⚠️ **This feature is currently disabled.** This page documents `bulkCreateWorklogs` for reference when it is re-enabled.

## Overview

`bulkCreateWorklogs` creates multiple worklogs in a single operation — useful for logging a full day or week across several issues at once.

## Example Prompt (when enabled)

_"Log my week: 3 hours to PROJECT-123 on Monday, 2 hours to PROJECT-456 on Tuesday, 4 hours to PROJECT-123 on Wednesday"_

## Input Format

The tool accepts an array of worklog entries:

| Parameter | Type | Required | Description |
|---|---|---|---|
| `issueKey` | String | Yes | Jira issue key |
| `timeSpentHours` | Number | Yes | Hours to log |
| `date` | String | Yes | Date in `YYYY-MM-DD` format |
| `description` | String | No | Notes for this entry |
| `startTime` | String | No | Start time in `HH:MM` format |

## Partial Failures

If some entries succeed and others fail, the response reports both separately:

```
Successfully created 3 worklogs:
- Issue PROJECT-123: 3 hours on 2024-03-18
- Issue PROJECT-456: 2 hours on 2024-03-19
- Issue PROJECT-123: 4 hours on 2024-03-20

Failed to create 1 worklogs:
- Issue PROJECT-999: 1 hour on 2024-03-18. Error: Issue not found
```
