---
description: Review a feature spec for ambiguities and gaps before approval (no code changes)
argument-hint: <feature id or path, e.g. 002>
---

Review the feature spec for: $ARGUMENTS

Find it in `specs/features/` (match the number prefix if only an ID is given). Also read `specs/project-foundation.md` and any related files in `specs/changes/`.

Do not write, change or create any files.

Report, in this order:

1. **Ambiguities and contradictions** in the spec.
2. **Edge cases with no defined outcome.** Consider empty, minimum and maximum input; duplicates; not found; resources owned by someone else; concurrent requests; boundary values; unknown or extra fields.
3. **Acceptance criteria that can't be tested as written**, and why.
4. **Conflicts with the foundation spec** or with approved changes.
5. **Questions for me**, numbered, each answerable in a sentence.

Point each finding at the section or criterion it concerns. Don't propose answers to product decisions unless I ask. If you find nothing in a category, say "None".
