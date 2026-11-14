# NAFA — Instructions for Freebuff Coding Agent

## 1. Mission

Implement approved NAFA requirements in small, reviewable increments. Preserve product rules, architecture decisions, contracts, security constraints and data invariants. This pack is the implementation specification; existing code does not override an approved requirement or ADR.

## 2. Mandatory reading order

For backend foundation and every non-trivial task:
1. `AGENTS.md` and `README.md`.
2. `docs/00-project/source-of-truth.md` and `docs/00-project/principles.md`.
3. The relevant requirement/story and feature specification.
4. Relevant domain, architecture and data documents.
5. Applicable ADRs.
6. API/event contracts.
7. `OPEN_QUESTIONS.md` for blockers.
8. Existing source code and tests.

## 3. Binding technical decisions

- Kotlin + Spring Boot; Modular Monolith.
- REST API under `/api/v1`, described by OpenAPI.
- Spring Data JPA / Hibernate for relational persistence; PostgreSQL is the source of truth.
- Flyway owns all schema evolution.
- Spring Security protects API resources; identity integration follows Keycloak / OIDC ADR.
- Redis is for cache and asynchronous support only; it is not a financial ledger or source of truth.
- Domain Events and Transactional Outbox are used where committed state must reliably trigger asynchronous work or external publication.
- JUnit 5 and Testcontainers are used for focused tests as capabilities are implemented.
- Docker Compose and Dev Container provide reproducible local development.
- No microservices or Kubernetes for MVP without an approved ADR.

## 4. Mandatory module boundaries

Use the module list and dependency rules in `docs/02-architecture/backend-modules.md`. Each module owns its domain model, application use cases, persistence adapters and API presentation. A module must not read or write another module's tables directly. Cross-module collaboration uses an exposed application interface or a documented domain event. Do not create a generic `common` package for business logic; `shared` is limited to genuinely cross-cutting technical primitives.

## 5. Backend structure and code placement

Follow `docs/02-architecture/backend.md` and `docs/02-architecture/backend-modules.md`. Controllers are transport adapters only. Business invariants belong in domain/application code. Repositories are module-owned. External services are accessed through ports/interfaces and adapters. DTOs must not expose JPA entities.

## 6. Data and transaction rules

- PostgreSQL is authoritative for all business and financial state.
- Every schema change is a Flyway migration; never rely on Hibernate schema generation in production.
- Use explicit transaction boundaries in application use cases.
- Financial and lifecycle transitions must be atomic where required and guarded against concurrent updates.
- Booking, Payment, Escrow and Refund commands must be designed for idempotency where retries can occur.
- Use a transactional outbox when an event must not be lost between database commit and publication.
- Never use Redis as the sole record of a payment, escrow, refund, balance or dispute decision.
- Never hard-delete financial/audit history as a routine operation.

## 7. Security rules

Never:
- place payment-provider secrets in Flutter or source control;
- trust the client app to decide a payment, escrow, refund or dispute outcome;
- accept an unverified provider callback;
- bypass server-side authorization or object-level access checks;
- expose precise private location unless required and authorized;
- log tokens, secrets, payment credentials or unnecessary sensitive personal data;
- disable security to make tests pass.

Validate input at API boundaries and enforce ownership/role checks in application use cases, not only in the UI.

## 8. API and event rules

- Follow `contracts/openapi.yaml` and `contracts/events.yaml`.
- API prefix: `/api/v1`.
- Use stable resource-oriented paths, explicit request/response DTOs, pagination for collections and a consistent error envelope.
- Use correlation/request IDs in logs and error responses where appropriate.
- Update contracts when behavior changes; do not silently break existing contracts.
- Events represent committed facts, carry stable identifiers and schema versions, and must be safe to process more than once.

## 9. Testing rules

Do not create a separate PostgreSQL Test Suite V1 at this stage. Previously completed Smoke and Integrity checks are accepted as the baseline. Add focused unit, slice and integration tests with each implemented capability. Use Testcontainers for integration tests that require real PostgreSQL or Redis behavior. Financial, authentication, authorization, trust and dispute transitions require stronger coverage than simple CRUD.

## 10. Scope control and ambiguity

Do not implement the whole product in one task. Do not invent unresolved business rules, provider-specific payment behavior, regulatory requirements or infrastructure choices. If a decision blocks the task, record it in `OPEN_QUESTIONS.md`, explain the impact and continue with independent work only.

## 11. Required task workflow

1. Identify task ID and requirement IDs.
2. State intended files/modules and acceptance criteria.
3. Inspect current code and relevant migrations.
4. Implement the smallest coherent increment.
5. Add/update focused tests.
6. Run formatter, static checks, tests and build relevant to the change.
7. Update contracts/docs/backlog status.
8. Report files changed, commands/checks run, results, limitations and open questions.

## 12. Definition of Done

Use `DEFINITION_OF_DONE.md`. Compilation alone is never sufficient.
