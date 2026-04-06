# Local Dev Setup & PR Guide

## Setup

```bash
git clone https://github.com/fluentdata-co/tempo-mcp-server.git
cd tempo-mcp-server
npm install
```

Build once:
```bash
npm run build
```

Or run the server in-process via `tsx` (no build output):
```bash
npm run dev
```

Use the Inspector to test tools interactively without an AI client:
```bash
npm run inspect
```

See [Debugging with the Inspector](Debugging-with-the-Inspector) for details.

## Code Quality

Run linting:
```bash
npm run lint
```

Run formatting:
```bash
npm run format
```

**Note on pre-commit hooks:** This project uses Husky + lint-staged. When you commit, ESLint and Prettier run automatically on staged files. Expect your files to be auto-formatted — this is intentional.

## Submitting a PR

1. Branch off `main`
2. Keep the PR focused — one change per PR
3. Include a clear description of what changed and why
4. Make sure `npm run lint` passes before opening the PR
