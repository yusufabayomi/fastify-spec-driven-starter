# Feature: User Registration and Lookup

| | |
|---|---|
| ID | 001 |
| Module | users |
| Status | Approved |
| Owner | Yomi |
| Last updated | 2026-12-02 |

## 1. Purpose

Clients need to register a user and fetch that user by ID. This is the demonstration module for the project foundation, so it deliberately covers validation, a business rule, a database constraint and the not-found path.

## 2. Scope

### In scope

- Registering a user with an email and a name.
- Fetching a single user by ID.

### Out of scope

- Authentication, passwords and sessions.
- Listing, searching or paginating users.
- Updating or deleting users.
- Email verification.
- Rate limiting.

## 3. Acceptance Criteria

- **AC-1:** `POST /users` with a valid `email` and `name` returns `201` with the created user's `id`, `email`, `name` and `createdAt`, and no other fields.
- **AC-2:** The stored and returned `email` is trimmed and lower-cased. `name` is trimmed.
- **AC-3:** `POST /users` with an email that already exists, compared case-insensitively, returns `409` with error code `email_taken`. No second user is created.
- **AC-4:** `POST /users` with a missing, empty or invalid field returns `400` with error code `validation_error`, and `details` names each invalid field.
- **AC-5:** `POST /users` with any field other than `email` and `name` returns `400` with error code `validation_error`.
- **AC-6:** `GET /users/:id` for an existing user returns `200` with the same fields as AC-1.
- **AC-7:** `GET /users/:id` with a well-formed UUID that matches no user returns `404` with error code `user_not_found`.
- **AC-8:** `GET /users/:id` with an `id` that is not a UUID returns `400` with error code `validation_error`.

## 4. Edge Cases

| Case | Expected outcome |
|---|---|
| Email differs from an existing one only by case (`Ada@Example.com` vs `ada@example.com`) | Rejected as a duplicate (AC-3) |
| Email with surrounding whitespace | Accepted and trimmed (AC-2) |
| Name that is empty or only whitespace after trimming | Rejected (AC-4) |
| Name of exactly 100 characters after trimming | Accepted (AC-1) |
| Name of 101 characters after trimming | Rejected (AC-4) |
| Email longer than 254 characters | Rejected (AC-4) |
| Body is not valid JSON, or is missing | Rejected (AC-4) |
| Extra field such as `id` or `createdAt` in the body | Rejected (AC-5) |
| Two concurrent registrations with the same email | Exactly one succeeds. The other returns `409 email_taken`, enforced by the unique constraint (AC-3) |
| `id` in a different UUID case (upper-case) | Treated as the same ID (AC-6) |

## 5. Business Rules and Constraints

- Email is unique across all users, compared after trimming and lower-casing.
- The database unique constraint is the final guard against duplicates. The repository translates its violation into the `email_taken` outcome.
- The server generates `id` and `createdAt`. Clients cannot set them.

## 6. API Contract

### Endpoints

| Method | Path | Success | Errors |
|---|---|---|---|
| POST | `/users` | 201 | 400 (`validation_error`), 409 (`email_taken`) |
| GET | `/users/:id` | 200 | 400 (`validation_error`), 404 (`user_not_found`) |

### Request: `POST /users`

| Field | Type | Rules |
|---|---|---|
| `email` | string | Required. Valid email format. Max 254 characters. Trimmed and lower-cased |
| `name` | string | Required. 1–100 characters after trimming |

No other fields are allowed.

### Response: user

| Field | Type | Notes |
|---|---|---|
| `id` | string | UUID, lower-case |
| `email` | string | Normalised |
| `name` | string | Trimmed |
| `createdAt` | string | ISO 8601 UTC, for example `2026-12-02T16:59:00.000Z` |

### Error codes

| Code | Status | When |
|---|---|---|
| `validation_error` | 400 | Body, params or query fail validation. `details` lists the failing fields |
| `email_taken` | 409 | The email is already registered |
| `user_not_found` | 404 | No user has the given ID |

## 7. Data

New table `users`:

| Column | Type | Constraints |
|---|---|---|
| `id` | text | Primary key |
| `email` | text | Not null, unique |
| `name` | text | Not null |
| `created_at` | integer (epoch ms, UTC) | Not null |

Requires one new migration.

## 8. Open Questions

- None.
