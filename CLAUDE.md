# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

**agentsplace** is a Node.js project in its earliest stage — only the scaffolding exists (`.gitignore`, GitHub Actions CI). No application code, package.json, or framework has been added yet.

## CI / Workflows

The GitHub Actions workflow (`.github/workflows/actions.js.yml`) runs on every push/PR to `main` and executes three steps across Node.js 14.x, 16.x, and 18.x:

```
npm ci
npm run build --if-present
npm test
```

Any tooling added to this repo must remain compatible with all three Node versions until the matrix is intentionally narrowed.

## Development Commands

No `package.json` exists yet. Once one is added, the standard commands expected by CI are:

```bash
npm ci          # install dependencies
npm run build   # build (optional, only if build script is defined)
npm test        # run tests
```

## Branching Convention

Active development branches follow the pattern `claude/<description>-<id>` (e.g., `claude/add-claude-documentation-VBZo3`). The protected branch for CI and releases is `main`.
