# Definition of Done

A task is complete only when all applicable checks are satisfied.

## Functional and traceability
- [ ] Task ID and requirement IDs are identified.
- [ ] Acceptance criteria are observable and implemented.
- [ ] Error, boundary and retry cases are considered.
- [ ] Existing approved behavior is not unintentionally changed.

## Architecture
- [ ] Code is placed in the correct module and layer.
- [ ] No forbidden module-to-module dependency or direct cross-module table access is introduced.
- [ ] External systems are behind ports/adapters.
- [ ] No unapproved architecture decision is introduced.

## Data and transactions
- [ ] Schema changes are versioned Flyway migrations.
- [ ] Constraints and indexes reflect the access pattern and invariants.
- [ ] Transaction boundaries and concurrency behavior are explicit.
- [ ] Retryable commands are idempotent where required.
- [ ] Outbox is used for events that must reliably follow a committed transaction.

## Security
- [ ] Authentication and authorization are enforced server-side.
- [ ] Object ownership and role checks prevent BOLA/IDOR.
- [ ] Input is validated and output does not leak internal details.
- [ ] No secrets or sensitive data are committed/logged.

## API and events
- [ ] OpenAPI/event contracts are updated where needed.
- [ ] Error format, pagination and API versioning conventions are respected.
- [ ] Event consumers tolerate duplicate delivery where applicable.

## Tests and quality
- [ ] Focused unit tests pass.
- [ ] Relevant integration tests pass.
- [ ] Critical transitions have regression tests.
- [ ] Formatting, static checks and build pass.
- [ ] No separate PostgreSQL Test Suite V1 is created as part of this baseline task.

## Documentation and delivery
- [ ] Relevant docs, requirement status and task status are updated.
- [ ] New architectural decisions are recorded as ADRs.
- [ ] Delivery report lists changed files, checks and results, known limitations and open questions.
