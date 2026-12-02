---
description: Implement one or more acceptance criteria with a strict red-green-refactor cycle
argument-hint: <criteria, e.g. AC-1 or AC-2 AC-3>
---

Implement: $ARGUMENTS

Follow the approved plan from this session. If there is no approved plan, stop and tell me.

Work one criterion at a time, following the TDD cycle and rules in `CLAUDE.md` section 5. Show me the failing test output before you write the implementation.

After each criterion, stop and report:

- tests written (names), with the red and green results
- files changed
- check results, exactly as they ran
- anything flagged under `CLAUDE.md` section 9, and any deviation from the plan

Do not commit. If I listed several criteria, continue to the next one after reporting. Otherwise wait for me.
