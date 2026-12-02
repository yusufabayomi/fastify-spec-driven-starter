# CLAUDE.md

## 1. Context

TypeScript backend: Node.js 24 LTS (ESM), Fastify, Zod, SQLite (`better-sqlite3`), Drizzle ORM, Vitest.

Modular architecture, separation of concerns, functional style, test-driven development.

This file holds the working rules. The reasoning and full standards live in `specs/`. Read the relevant spec before making architectural decisions or implementing a feature.

## 2. Sources of Truth

- `specs/project-foundation.md`: architecture and technical standards. Applies to everything.
- `specs/features/`: approved features, with numbered acceptance criteria (`AC-1`, `AC-2`, …).
- `specs/changes/`: approved changes. A change overrides the feature spec it names. It overrides the foundation spec only if it says so explicitly.

If a spec is ambiguous, contradictory or incomplete, stop and ask before making an assumption that affects architecture, behaviour or tests.

Do not edit an approved spec yourself. Propose the change and wait for approval.

## 3. Commands

| Task | Command |
|---|---|
| Type check | `npm run typecheck` |
| Lint | `npm run lint` |
| Format / check formatting | `npm run format` / `npm run format:check` |
| All tests | `npm test` |
| Unit / integration tests | `npm run test:unit` / `npm run test:integration` |
| One test file | `npm test -- tests/unit/users/user.service.test.ts` |
| Tests matching a name | `npm test -- -t "AC-2"` |
| Generate a migration | `npm run db:generate` |
| Apply migrations | `npm run db:migrate` |

## 4. Layout

```text
src/
  server.ts            # composition root: config, db, repos, services, controllers, listen, shutdown
  app.ts               # buildApp(deps): plugins, Zod compilers, error handler, then routes
  config/env.ts        # Zod-validated environment
  db/client.ts         # connection, pragmas, withTransaction
  db/migrate.ts        # applies migrations
  db/schema/           # Drizzle tables (each owned by one module)
  modules/<name>/
    index.ts           # the module's only public entry point
    <name>.routes.ts  .controller.ts  .service.ts  .repository.ts  .schema.ts  .types.ts
  shared/errors/       # error response shape, error handler
  shared/plugins/      # shared plugins, health route
  shared/utils/        # Result helpers, pure utilities
drizzle/               # generated migrations
tests/
  unit/<module>/               # service and pure-function tests
  integration/<module>/        # repository tests and HTTP tests (inject)
  helpers/                     # in-memory db and app factories
```

## 5. Test-Driven Development

Every feature and change is built test-first. Tests are written from the acceptance criteria and edge cases, before any implementation code.

### 5.1 Cycle

1. **Plan the tests.** From the spec, list each acceptance criterion and the edge cases it implies: invalid input, boundaries, not found, conflicts, permission failures, constraint violations. Map each item to a test level (section 5.3). Present this test plan before writing code.
2. **Red.** Write the tests. Add only the type signatures and stubs needed for the tests to compile. Run them and confirm each one fails *for the expected reason*: an assertion failure, not a compile error, import error or missing fixture.
3. **Green.** Write the minimum implementation that makes the failing tests pass. Do not add behaviour that no test requires.
4. **Refactor.** Improve the code with all tests green. Run the full suite after refactoring.
5. **Check.** Run `npm run typecheck`, `npm run lint` and `npm test`.

Work one acceptance criterion at a time, or a small group of related ones. Do not write every test up front and then all of the implementation.

### 5.2 Rules

- Never write implementation code for behaviour that has no failing test.
- Name tests after what they verify, and prefix them with the criterion: `AC-2: returns 409 when the email is already registered`. Edge cases not tied to one criterion use `EDGE:`.
- Every acceptance criterion must have at least one test. Report the criterion-to-test mapping when the work is done.
- Tests assert on behaviour through public interfaces (HTTP responses, service results, repository results), not on internal calls or implementation details.
- If writing a test exposes a gap or contradiction in the spec, stop and ask. Do not encode a guess as a test.

### 5.3 Test levels

Work outside-in: start with the HTTP test for a criterion, then drive out the service and repository behaviour with lower-level tests.

| Level | Location | Covers | Dependencies |
|---|---|---|---|
| HTTP integration | `tests/integration/<module>/*.routes.test.ts` | Each acceptance criterion end to end: status codes, response bodies, validation errors | `buildApp()` + in-memory SQLite, via `inject()` |
| Service unit | `tests/unit/<module>/*.service.test.ts` | Business rules, `Result` variants, edge cases | Repository mocks / fakes |
| Repository integration | `tests/integration/<module>/*.repository.test.ts` | Queries, constraints, constraint-to-domain translation, transactions | Real in-memory SQLite, migrations applied |
| Pure functions | `tests/unit/...` | Helpers and mappers | None |

Never mock the database in repository tests. Never use the development database file in tests. Each test file creates its own in-memory database with the helpers in `tests/helpers/`.
## 6. Hard Rules

Architecture:

- Dependency direction: routes → controllers → services → repositories → database. Never skip a layer. If you think one should be skipped, raise it first.
- Routes reference schemas from `<module>.schema.ts` and adapt Fastify to the controller. No business logic or queries.
- Controllers take plain typed inputs and return `{ statusCode, body }`. They never import Fastify types.
- Services contain the business rules. They never import Fastify, the database client or Drizzle.
- Repositories contain all database access, accept an executor (db or transaction), and translate constraint errors into domain outcomes.
- Import another module only through its `index.ts`. Write only to tables your module owns.
- Wire dependencies in `server.ts` with factory functions. No classes, containers or global singletons.

Types, validation and errors:

- Use `unknown` for untrusted data.
- API types come from Zod (`z.infer`), row types from Drizzle (`$inferSelect`), and domain types from `<module>.types.ts`. Do not duplicate them.
- Every route has request schemas and a response schema for each status code it returns.
- Services return `Result` unions for expected outcomes. Throw only for unexpected failures.
- Errors use the shared response shape `{ error: { code, message, details? } }`. Never expose stack traces or SQL.

Database:

- Change the schema only through `npm run db:generate`, then `npm run db:migrate`. Never use `drizzle-kit push`.
- Never edit a migration after it has been generated.
- Timestamps are UTC epoch milliseconds. IDs are `crypto.randomUUID()`.

## 7. Stop and Ask Before

- Adding a dependency.
- Changing the database schema or adding a migration.
- Adding a module, or a dependency between modules.
- Changing an existing API contract (paths, request or response shapes, status codes).
- Deviating from any spec.
- Changing an existing test (see section 9).

Explain the reason and the trade-offs when you ask.

## 8. Gotchas

- ESM with `NodeNext`: relative imports need the `.js` extension (`./user.service.js`).
- `better-sqlite3` transactions are synchronous. Never `await` inside a `withTransaction` callback.
- Foreign keys are enforced through a pragma in `db/client.ts`. Do not create connections anywhere else.
- In `app.ts`, register the Zod compilers and error handler before routes.
- New environment variables go in both `src/config/env.ts` and `.env.example`. Never commit `.env`.

## 9. Checks and Honesty

- Never skip, delete, `.only`, or loosen a failing test to get a green run.
- Never change an existing test, or its expected values, to match the implementation. If a test seems wrong, stop, explain why, and wait for approval. Change it only if the spec supports the change.
- Never add `eslint-disable`, `@ts-expect-error`, `@ts-ignore`, non-null assertions or `as` casts to get checks passing without flagging each one in your report.
- Report test, type-check and lint results exactly as they ran, including failures.
- Avoid unrelated refactoring, and do not add functionality outside the approved scope.

## 10. Git

- Commit only when I ask, and only after `npm test`, `npm run typecheck`, `npm run lint` and `npm run format:check` pass.
- When asked to commit, scope the commit to one green TDD cycle: the tests and the code that makes them pass, together.
- Message format (Conventional Commits): `<type>(<module>): <AC or summary>`, for example `feat(users): AC-3 reject duplicate email (409 email_taken)`. Types: `feat`, `fix`, `test`, `refactor`, `chore`, `docs`.
- Stage files explicitly by path. Never commit `.env`, database files or build output.
- Never push, force-push, amend or rebase unless I ask.
- Work on a feature branch named `feature/<NNN>-<short-name>`, never directly on `main`.

## 11. Definition of Done

- Every acceptance criterion has a test, and each test was seen failing before it passed.
- The implementation satisfies the approved spec, with nothing beyond it.
- `npm test`, `npm run typecheck` and `npm run lint` pass.
- No unapproved dependencies or abstractions were added.
- Documentation is updated where behaviour or commands changed.
