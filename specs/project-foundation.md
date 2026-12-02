# Project Foundation Specification

## 1. Objective

Establish a TypeScript backend application using Fastify, Zod, SQLite and Drizzle ORM.

The application must follow modular architecture, separation of concerns and functional programming principles.

The architecture should be simple, testable, maintainable and easy to extend as new business modules are introduced.

This specification defines the initial project structure, architectural conventions, dependencies, development tooling and engineering standards.

---

## 2. Technology Stack

| Concern | Technology |
|---|---|
| Language | TypeScript (strict mode) |
| Runtime | Node.js, current Active LTS (24.x), pinned via `.nvmrc` and `engines` |
| Module system | ES modules (`"type": "module"`, `NodeNext` module resolution) |
| HTTP framework | Fastify |
| Validation | Zod (version 4) |
| Fastify–Zod integration | `fastify-type-provider-zod`, pinned to a version that supports the chosen Zod major version |
| Database | SQLite |
| SQLite driver | `better-sqlite3` |
| ORM | Drizzle ORM |
| Migration generation | Drizzle Kit |
| Logging | Pino, through Fastify's built-in logger |
| Development runner | `tsx` (watch mode) |
| Build | `tsc` |
| Testing | Vitest |
| HTTP testing | Fastify `inject()` |
| Code quality | ESLint (flat config) with `typescript-eslint` |
| Formatting | Prettier, with `eslint-config-prettier` |
| Package manager | npm, with a committed lockfile |

Use compatible, stable package versions.

Avoid introducing additional dependencies without a clear justification.

Load environment files with Node's built-in `--env-file` support rather than `dotenv`.

---

## 3. Architectural Principles

### 3.1 Modular Architecture

Organise the application by business domain rather than technical layer.

Each module should encapsulate its own:
- Routes
- Controllers
- Services
- Repositories
- Validation schemas
- Module-specific types

Example modules:

- users
- products
- orders

Modules should not directly access another module's internal implementation.

Each module exposes its public API through a single `index.ts` entry point. Other modules may import only from that entry point. Enforce this with ESLint's built-in `no-restricted-imports` rule.

Where modules need to interact, expose explicit service interfaces or application-level functions through the module's entry point. Wire these dependencies in the composition root.

Database tables are defined centrally in `src/db/schema`, but each table is owned by one module. A repository may only write to tables its module owns. Reading another module's data must go through that module's service.

### 3.2 Separation of Concerns

Each architectural layer must have a clearly defined responsibility.

#### Routes
- Register Fastify HTTP endpoints.
- Define HTTP methods and URL paths.
- Reference the request and response Zod schemas defined in the module's schema file.
- Configure request validation and response serialization.
- Adapt Fastify's request and reply objects to the controller contract.
- Apply route-specific authentication or authorization hooks when required.

Routes must not contain business logic or database queries.

#### Controllers
- Receive validated parameters, query strings and request bodies as plain typed inputs.
- Invoke the appropriate service functions.
- Map service results to HTTP responses.
- Return a plain `{ statusCode, body }` object to the route.

Controllers must not depend on Fastify types. This keeps them testable without Fastify and keeps request typing inferred from the Zod schemas at the route.

Controllers must not contain business rules or database queries.

Controllers must not pass Fastify request or reply objects into services.

#### Services
- Contain application and business logic.
- Implement business rules and validation beyond structural request validation.
- Coordinate repository operations.
- Return `Result` values for expected business outcomes (see section 5).
- Orchestrate interactions between application components.
- Request atomic operations through an injected `withTransaction` function (see section 7).

Services must not depend on Fastify, HTTP-specific concepts or the database client.

Services should be independently testable.

#### Repositories
- Encapsulate all database access.
- Implement database queries using Drizzle ORM.
- Handle persistence and retrieval.
- Return typed domain or persistence results.
- Keep SQL and ORM-specific implementation details inside the repository layer.
- Translate database constraint violations (for example `SQLITE_CONSTRAINT_UNIQUE`) into domain outcomes such as `email_taken`.
- Accept a database executor (the database client or an active transaction) so they can take part in a transaction.

Repositories must not contain business logic or HTTP concerns.

---

## 4. Functional Programming Conventions

Prefer functional programming over object-oriented programming.

The following conventions apply:

- Prefer pure functions wherever practical.
- Prefer function composition and small, focused functions.
- Use immutable data structures and readonly types where appropriate.
- Prefer `const` over `let`.
- Avoid unnecessary mutable shared state.
- Use dependency injection through function parameters or factory functions.
- Prefer explicit return types for public module interfaces.
- Avoid classes unless there is a compelling technical reason.
- Avoid static methods and global mutable singletons.
- Keep side effects at application boundaries, such as database access and HTTP handling.

Enforce what can be enforced with lint rules: `prefer-const`, `@typescript-eslint/no-explicit-any`, and `no-restricted-syntax` on class declarations.

Use factory functions to construct components that require dependencies.

Example:

```typescript
export type UserService = {
  readonly getUserById: (id: string) => Promise<Result<User, UserNotFound>>;
};

export const createUserService = (
  userRepository: UserRepository
): UserService => ({
  getUserById: async (id) => {
    const user = await userRepository.findById(id);
    return user
      ? { ok: true, value: user }
      : { ok: false, error: { type: 'user_not_found', id } };
  },
});
```

Dependencies should be injected rather than imported directly into business logic.

---

## 5. TypeScript Standards

- Enable strict TypeScript mode.
- Avoid `any`.
- Prefer `unknown` for values that require runtime validation.
- Use Zod schemas as the source of truth for external input types.
- Infer types from schemas using `z.infer`.
- Avoid unnecessary duplication between validation schemas and TypeScript interfaces.
- Use explicit types for public function contracts.
- Use discriminated unions for results and application errors.

### 5.1 Type sources

Each kind of type has one source of truth:

| Type | Source |
|---|---|
| API request and response shapes | Zod schemas in `<module>.schema.ts`, inferred with `z.infer` |
| Database row shapes | Drizzle table definitions, inferred with `$inferSelect` and `$inferInsert` |
| Domain types and error unions | `<module>.types.ts`, only where neither of the above covers them |

API types and row types are kept separate deliberately, so the API contract does not change when the table does. Repositories map rows to domain types.

### 5.2 Results and errors

- Services return a `Result<T, E>` discriminated union for expected business outcomes, such as not found, conflict or not permitted.
- Controllers map each error variant to an HTTP status code.
- Only unexpected failures are thrown. These reach the centralised error handler (section 9).

---

## 6. Validation Strategy

Zod is the standard validation library.

Validation should happen at the HTTP boundary.

Each module should define its request and response schemas in its own schema file.

Validate:
- Request bodies.
- Route parameters.
- Query parameters.
- Environment variables.
- External data entering the application.

Use the Fastify Zod type-provider integration.

Configure Fastify's validator and serializer compilers to work with Zod. Set them before any routes are registered.

Do not duplicate structural request validation inside controllers or services.

Services must still enforce business invariants, such as checking whether a user exists or whether an operation is permitted.

Every route must define a response schema for each status code it returns. Response schemas are the API contract and prevent accidental exposure of internal fields.

---

## 7. Database Strategy

Use SQLite as the initial database, through the `better-sqlite3` driver.

Use Drizzle ORM for schema definition, queries and persistence.

Requirements:

- Define database tables using Drizzle schema definitions.
- Keep database schema definitions inside `src/db/schema`.
- Use Drizzle Kit to generate migrations into `drizzle/` at the project root.
- Apply migrations with a small script (`src/db/migrate.ts`) that uses Drizzle ORM's migrator. The same script runs in development, tests and production, so Drizzle Kit is never needed at runtime.
- Run migrations as an explicit step (`npm run db:migrate`), not automatically at server startup.
- Never modify production database schemas manually.
- Use parameterised queries through Drizzle.
- Keep database access inside repositories.
- Support database transactions where multiple operations must succeed or fail together.
- Define appropriate indexes and unique constraints.
- Use foreign keys where appropriate.
- Store timestamps as UTC epoch milliseconds in integer columns (Drizzle `mode: 'timestamp_ms'`).
- Use UUIDs generated with `crypto.randomUUID()` for primary keys, stored as text.
- Use appropriate SQLite column types and constraints.

### 7.1 Connection settings

Apply these pragmas when the connection is created:

- `foreign_keys = ON` (SQLite foreign key enforcement is off by default and is set per connection).
- `journal_mode = WAL`.
- `busy_timeout` set to a sensible value, such as 5000 ms.

### 7.2 Transactions

- `src/db/client.ts` exports a `withTransaction` function. The composition root injects it into services that need atomic operations.
- Repositories accept an executor (the database client or a transaction), so a service can run several repository calls inside one transaction.
- With `better-sqlite3`, Drizzle transactions are synchronous. Transaction callbacks must not `await` inside the transaction.

Database configuration must be centralised in `src/db/client.ts`, built from the validated settings in `src/config/env.ts`.

Do not instantiate database connections independently inside modules.

---

## 8. Dependency Injection and Composition

Use an explicit application composition root.

`src/app.ts` exports a `buildApp(deps)` function that returns a configured but un-started Fastify instance. Tests call it with their own dependencies and use `inject()`.

`src/server.ts` is the entry point. It should:

1. Initialise and validate configuration.
2. Create the database connection.
3. Initialise repositories.
4. Initialise services with their repository dependencies.
5. Initialise controllers with their service dependencies.
6. Build the app, which registers shared Fastify plugins, the Zod validator and serializer compilers, and the error handler.
7. Register application routes, after step 6.
8. Start listening.
9. Shut down gracefully on `SIGTERM` and `SIGINT`: close Fastify, then the database connection.

Dependencies should flow from the composition root into application components.

Avoid circular dependencies and hidden dependencies.

---

## 9. Error Handling

Implement a centralised error-handling strategy.

Distinguish between:

| Category | Where it is handled | HTTP status |
|---|---|---|
| Request validation errors | Error handler (Zod validation errors from the type provider) | 400 |
| Business rule violations | Service `Result`, mapped by the controller | 409 or 422 |
| Resource not found errors | Service `Result`, mapped by the controller | 404 |
| Database constraint violations | Translated by the repository into a domain outcome, then handled as a business rule violation | 409 |
| Unexpected application errors | Error handler | 500 |

All error responses use one structure:

```json
{
  "error": {
    "code": "user_not_found",
    "message": "User not found",
    "details": {}
  }
}
```

`details` is optional. For validation errors it lists the failing fields.

Do not expose stack traces, SQL queries or internal implementation details in production responses.

Log unexpected errors with sufficient context for debugging, including the request ID, using Fastify's logger.

---

## 10. Testing Strategy

Use Vitest.

Follow a testing pyramid.

### Test-driven development

Build every feature and change test-first:

1. Derive a test plan from the feature's acceptance criteria and the edge cases they imply.
2. Write the tests and confirm they fail for the expected reason.
3. Write the minimum implementation that makes them pass.
4. Refactor with the tests green.

Feature specifications in `specs/features/` must number their acceptance criteria (`AC-1`, `AC-2`, …). Test names reference those numbers so each criterion can be traced to its tests.

Work outside-in: an HTTP integration test per acceptance criterion first, then service and repository tests for the behaviour beneath it.

The initial foundation scaffold (tooling, configuration and wiring) is exempt from test-first. The demonstration module is not.

### Unit tests
- Test services independently.
- Mock repository dependencies.
- Test business rules and error scenarios.
- Test pure functions without external dependencies.

### Repository integration tests
- Test actual Drizzle queries against a real SQLite database.
- Use an in-memory SQLite database per test file, with migrations applied.
- Test constraints, transactions and persistence behaviour.

### HTTP integration tests
- Use Fastify's `inject()` API against `buildApp()`.
- Use an in-memory SQLite database per test file.
- Test request validation.
- Test HTTP status codes and response structures.
- Test error handling and route behaviour.

Every new business feature must have tests covering its acceptance criteria and important edge cases.

Tests must be deterministic and independent of execution order. Each test file gets its own database so files can run in parallel.

---

## 11. Project Structure

Use the following initial structure:

```text
src/
  app.ts                # buildApp(deps): plugins, compilers, error handler, routes
  server.ts             # composition root, listen, graceful shutdown

  config/
    env.ts              # Zod-validated environment configuration

  db/
    client.ts           # connection, pragmas, withTransaction
    migrate.ts          # applies migrations with Drizzle's migrator
    schema/
      index.ts
      users.ts

  modules/
    users/
      index.ts          # module's public entry point
      user.routes.ts
      user.controller.ts
      user.service.ts
      user.repository.ts
      user.schema.ts
      user.types.ts

  shared/
    errors/             # error response shape, error handler
    plugins/            # shared Fastify plugins, including the health route
    utils/              # Result helpers and other pure utilities

drizzle/                # generated migrations (SQL), outside src so the build need not copy them

tests/
  unit/
  integration/
  helpers/              # in-memory database and app factories

drizzle.config.ts
vitest.config.ts
eslint.config.js
.prettierrc
tsconfig.json
package.json
.nvmrc
.env.example
.gitignore
README.md
```

Add new modules using the same conventions.

Do not create empty abstraction layers or files without a clear purpose.

---

## 12. Non-functional Requirements

### Maintainability
- Consistent naming conventions.
- Small and focused functions.
- Clear module boundaries, enforced by lint rules.
- Minimal unnecessary abstraction.

### Reliability
- Predictable error handling.
- Database transactions for atomic operations.
- Automated regression testing.

### Security
- Validate all external input.
- Never expose sensitive internal data.
- Keep secrets in environment variables.
- Use safe database queries.
- Apply Fastify's request body size limit.

The foundation does not include authentication, CORS, security headers or rate limiting. Add each one, with its dependency, when the first endpoint that needs it is introduced.

### Performance
- Avoid unnecessary database queries.
- Use indexes for frequently queried fields.
- Avoid unnecessary abstraction overhead.

### Deployment

SQLite in production means a single database file and a single writing process. Hosting, file location and backups are out of scope for the foundation and must be decided before the first production deployment.

---

## 13. Development and Delivery Requirements

The initial setup must provide these npm scripts:

| Script | Purpose |
|---|---|
| `dev` | Development server with hot reload |
| `build` | TypeScript compilation to `dist/` |
| `start` | Run the production build |
| `typecheck` | Type checking without emitting files |
| `lint` | ESLint |
| `format` / `format:check` | Prettier |
| `test` | All tests |
| `test:unit` | Unit tests |
| `test:integration` | Repository and HTTP integration tests |
| `db:generate` | Generate migrations with Drizzle Kit |
| `db:migrate` | Apply migrations |

The project must start successfully using documented commands.

---

## 14. Definition of Done

The initial project foundation is complete when:

1. The application starts successfully and `GET /health` returns 200.
2. Fastify is configured and operational.
3. TypeScript strict mode is enabled.
4. Zod validation works with Fastify, for both requests and responses.
5. SQLite connection is established with foreign key enforcement on.
6. Drizzle ORM can create and query database tables.
7. Database migrations can be generated and executed.
8. A sample module demonstrates the complete architectural flow, including a transaction and a translated constraint violation.
9. Unit and integration tests execute successfully.
10. Linting, including module boundary rules, and type checking pass.
11. Environment configuration is validated at startup, and the application refuses to start with invalid configuration.
12. README documents installation, development and testing.

---

## 15. Implementation Constraints

Before implementing:

1. Inspect this specification.
2. Identify ambiguities and technical decisions.
3. Propose the final project structure.
4. Present the required dependencies and their purpose.
5. Explain the application composition and dependency injection strategy.
6. Wait for approval before scaffolding.

Implement the foundation incrementally.

Do not implement unnecessary business features.

Use a small demonstration module to validate the architecture end to end.

After implementation, report:
- Files created.
- Dependencies installed.
- Architectural decisions made.
- Commands available.
- Tests executed and results.
- Any deviations from this specification.

---

## 16. Revision Notes

Changes made in this revision, following a review of the original specification:

| Area | Change |
|---|---|
| Runtime | Pinned Node.js Active LTS (24.x), ES modules, `.nvmrc` and `engines` |
| Tooling | Named the SQLite driver, dev runner, build tool, logger, Fastify–Zod integration and env loading |
| Module boundaries | Added an `index.ts` entry point per module, lint enforcement and table ownership rules |
| Routes and controllers | Schemas live only in the schema file. Controllers take plain inputs and return `{ statusCode, body }` |
| Results vs errors | Expected outcomes are `Result` values. Only unexpected failures are thrown |
| Type sources | One source of truth each for API, row and domain types |
| Response schemas | Required on every route, not "where appropriate" |
| Transactions | Added the `withTransaction` and executor pattern, and the synchronous-transaction constraint |
| Database conventions | Defined timestamp format, ID format, connection pragmas and migration timing |
| Migrations | Moved to `drizzle/` at the project root. Applied with Drizzle's migrator, not Drizzle Kit, at runtime |
| Composition order | Plugins, compilers and error handler are registered before routes. Added graceful shutdown and the `app.ts` / `server.ts` split |
| Error handling | Defined the error response shape and which layer handles each category |
| Testing | Adopted test-driven development with numbered acceptance criteria. In-memory database per test file. Removed the undefined `tests/e2e/` folder |
| Structure | Removed `config/database.ts`, which overlapped with `db/client.ts` |
| Security | Stated which HTTP security controls are in and out of scope for the foundation |
| Definition of done | Added a health check, foreign key enforcement, lint-enforced boundaries and a sample transaction |
