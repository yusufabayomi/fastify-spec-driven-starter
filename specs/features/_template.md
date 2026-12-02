# Feature: <Name>

| | |
|---|---|
| ID | <NNN> |
| Module | <module name> |
| Status | Draft / In review / Approved / Implemented |
| Owner | <name> |
| Last updated | <YYYY-MM-DD> |

<!--
How to use this template
- Write the Purpose, Scope and Acceptance criteria yourself. Then ask Claude to review the spec for
  ambiguities, missing edge cases and criteria that can't be tested.
- A spec can be approved only when Open questions is empty.
- Once approved, never renumber acceptance criteria: test names reference them.
  Later changes go in specs/changes/ and use new numbers.
- Delete these comments when you write a real spec.
-->

## 1. Purpose

<!-- 2–3 sentences: who needs this, and what changes for them. -->

## 2. Scope

### In scope

- <behaviour this feature delivers>

### Out of scope

<!-- List what Claude might reasonably add but must not: pagination, soft delete, admin endpoints, auth, etc. -->

- <thing this feature does not do>

## 3. Acceptance Criteria

<!--
One observable behaviour per criterion, checked at the API boundary.
Use concrete values: method and path, status code, error code, field rules.
Each criterion becomes at least one test named "AC-n: ...".
-->

- **AC-1:** <When … then … (status code, response body)>
- **AC-2:** <…>

## 4. Edge Cases

<!--
List the cases you have considered and point each one at the criterion that defines its outcome.
An edge case with no defined outcome goes in Open questions.
Typical cases: empty, minimum or maximum input; duplicates; not found; belongs to someone else;
concurrent requests; boundary values; unknown or extra fields.
-->

| Case | Expected outcome |
|---|---|
| <case> | See AC-n |

## 5. Business Rules and Constraints

<!-- Feature-specific rules only. The foundation spec applies automatically, so don't repeat it. -->

- <rule>

## 6. API Contract

### Endpoints

| Method | Path | Success | Errors |
|---|---|---|---|
| <METHOD> | <path> | <status> | <status (code)> |

### Request

<!-- Fields, types and validation rules. -->

| Field | Type | Rules |
|---|---|---|
| <field> | <type> | <rules> |

### Response

| Field | Type | Notes |
|---|---|---|
| <field> | <type> | <notes> |

### Error codes

| Code | Status | When |
|---|---|---|
| <code> | <status> | <when> |

## 7. Data

<!-- New or changed tables, columns, constraints and indexes. Any schema change needs a migration and approval. -->

## 8. Open Questions

<!-- Must be empty before approval. -->

- None.
