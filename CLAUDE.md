# CLAUDE.md

This file provides context for AI assistants (Claude Code and others) working in this repository.

## Project Overview

**agentsplace** is a Node.js project currently in initial setup. There is no application code yet — the repository contains scaffolding only. When contributing, establish patterns consistent with the conventions below.

## Repository Structure

```
agentsplace/
├── .github/
│   └── workflows/
│       └── actions.js.yml   # CI pipeline (Node.js 14/16/18)
├── .gitignore               # Node.js standard ignores
├── README.md
└── CLAUDE.md                # This file
```

As the project grows, expect directories like:
- `src/` — application source code
- `tests/` or `__tests__/` — test files
- `dist/` or `build/` — compiled output (gitignored)

## Package Manager

Use **npm**. The CI workflow uses `npm ci` for installs. Do not use yarn or pnpm unless explicitly decided.

- Install deps: `npm install`
- Clean install (CI): `npm ci`
- Run tests: `npm test`
- Build: `npm run build`

## CI/CD

GitHub Actions workflow at `.github/workflows/actions.js.yml`:

- **Triggers:** push or PR targeting `main`
- **Node versions tested:** 14.x, 16.x, 18.x (matrix)
- **Steps:** `npm ci` → `npm run build --if-present` → `npm test`

All PRs must pass CI before merging. When adding a `package.json`, ensure `npm test` and `npm run build` are defined.

## Development Workflow

1. Branch off `main` for all changes
2. Open a pull request targeting `main`
3. CI must pass before merging
4. Use descriptive branch names: `feature/`, `fix/`, `chore/` prefixes

## Commit Messages

Use short imperative sentences in the present tense:
- `Add user authentication module`
- `Fix null check in token validation`
- `Update CI to Node 20`

## Environment Variables

`.env` files are gitignored. Use `.env.example` to document required variables without values. Never commit secrets.

## Adding package.json

When initializing `package.json`, include at minimum:

```json
{
  "scripts": {
    "test": "...",
    "build": "..."
  }
}
```

Both scripts are referenced by CI. The build step is optional (`--if-present`), but `npm test` must not exit non-zero unless tests genuinely fail.

## Testing

No test framework is chosen yet. When adding one, prefer **Jest** for Node.js projects. Place tests alongside source files or in a `tests/` directory. Aim for meaningful coverage on business logic.

## Code Style

No linter is configured yet. When adding one, use **ESLint** with a standard config. Formatting via **Prettier** is recommended. Add both to the CI workflow once configured.

## Notes for AI Assistants

- This repo is nascent — avoid assuming files exist before checking
- Prefer `npm` for all package operations
- Do not push directly to `main`; always use a feature branch and PR
- Keep commits focused; one logical change per commit
- If `package.json` does not exist, do not run `npm` commands that require it
