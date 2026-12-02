---
description: Write the test plan and implementation plan for an approved feature, then wait for approval
argument-hint: <feature id or path, optional if already explored in this session>
---

Write the plan for the approved feature spec: $ARGUMENTS

If no argument is given, use the feature explored earlier in this session. Do not write code yet.

The plan must contain:

1. **Test plan.** A table with one row per test:

   | Test name | Level | File | Covers |
   |---|---|---|---|

   - Name tests `AC-n: <behaviour>` or `EDGE: <behaviour>`.
   - Level is HTTP integration, service unit, repository integration or pure function (see `CLAUDE.md` section 5.3).
   - Every acceptance criterion must appear at least once. Every edge case in the spec must be covered or explicitly marked as covered by a named test.

2. **Implementation order.** The red-green cycles in sequence, each naming the criteria it delivers. Work outside-in.

3. **Files.** Files to create and change, and any schema change or migration.

4. **Decisions needing approval.** Each trade-off or "Stop and Ask Before" trigger, with your recommendation and the alternative.

Then stop and wait for my approval.
