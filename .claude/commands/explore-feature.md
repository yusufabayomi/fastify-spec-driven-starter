---
description: Explore the codebase for an approved feature spec (no code changes)
argument-hint: <feature id or path, optional if already reviewed in this session>
---

Explore the codebase for the approved feature spec: $ARGUMENTS

If no argument is given, use the feature spec reviewed earlier in this session. If the spec's status is not Approved, stop and tell me.

Do not write, change or create any files.

Report:

1. **Reuse:** existing modules, files, helpers and patterns this feature should follow or reuse, with paths.
2. **Expected changes:** files to create and files to change.
3. **Data:** any schema change or migration the feature needs.
4. **Conflicts:** anything in the current code that conflicts with the spec or the foundation spec.
5. **Approval triggers:** each item from "Stop and Ask Before" in `CLAUDE.md` that this feature will hit.

Keep it concise. Reference files by path rather than pasting their contents.
