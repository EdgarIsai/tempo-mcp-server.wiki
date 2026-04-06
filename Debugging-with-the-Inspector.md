# Debugging with the Inspector

The MCP Inspector is the fastest way to test and debug the server — no AI client needed.

## Starting the Inspector

```bash
npm run inspect
```

This opens a browser-based UI where you can call any tool directly and see the raw response.

## Setup

You need a `.env` file in the project root with your credentials:

```
TEMPO_API_TOKEN=your_tempo_token
JIRA_API_TOKEN=your_jira_token
JIRA_EMAIL=your_email@example.com
JIRA_BASE_URL=https://your-org.atlassian.net
```

The server loads this file automatically on startup.

## Dev Tip: Zod Parameter Defaults

When iterating quickly, it's tedious to re-enter parameter values in the Inspector UI every time you restart. You can temporarily set defaults directly in the Zod schemas in `src/types.ts`:

```ts
// Example: pre-fill issueKey so you don't have to type it each time
issueKey: z.string().default('PROJECT-123')
```

> ⚠️ **Always remove these defaults before committing.** Default values don't belong in the published package — they could expose internal issue keys or other values unintentionally. This is a local development convenience only.
