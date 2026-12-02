---
description: Run all checks, propose a commit message, and commit after approval
argument-hint: <optional note about what this commit covers>
---

Prepare a commit for the current changes. $ARGUMENTS

1. Run `npm test`, `npm run typecheck`, `npm run lint` and `npm run format:check`. If any fail, stop and report. Do not commit.
2. Show me:
   - `git status` and a short summary of the diff
   - any file that looks unrelated to the current criteria, or that should not be committed (`.env`, database files, build output)
   - a proposed commit message following the Git rules in `CLAUDE.md`
3. Wait for my approval, then stage the relevant files explicitly by path and commit.

Do not push. Do not amend or rewrite existing commits.
