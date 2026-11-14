# Backend Architecture — Kotlin / Spring Boot

## 1. Architectural style

The backend is a **Modular Monolith** deployed as one application. It is not a microservice system. Modules are separated in code and own their domain behavior, application use cases, persistence adapters and presentation adapters. A single PostgreSQL deployment may host the module-owned schemas/tables during MVP.

## 2. Technology baseline

- Kotlin on the JVM.
- Spring Boot application runtime.
- Spring Web MVC for REST endpoints.
- Spring Security for request authentication and authorization.
- Spring Data JPA / Hibernate for persistence.
- PostgreSQL for durable state.
- Flyway for schema migrations.
- Redis for cache and asynchronous support.
- Spring Boot Actuator for health/readiness/metrics endpoints.
- OpenAPI contract maintained in `contracts/openapi.yaml`.
- JUnit 5, Spring test support and Testcontainers for focused integration tests.

Dependency versions must be pinned in one Gradle version catalog and compatible with the selected Java toolchain. No dynamic dependency or container versions.

## 3. Application structure

The application root package is `bf.nafa` (unless the repository already contains an approved package namespace; do not rename an established namespace without an ADR). Target layout:

```text
apps/backend/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
├── gradle/libs.versions.toml
├── gradlew
├── gradlew.bat
├── Dockerfile
├── compose.yaml
├── .env.example
├── .devcontainer/
│   ├── devcontainer.json
│   └── Dockerfile
└── src/
    ├── main/
    │   ├── kotlin/bf/nafa/
    │   │   ├── NafaApplication.kt
    │   │   ├── shared/
    │   │   ├── identity/
    │   │   ├── users/
    │   │   ├── providers/
    │   │   ├── catalog/
    │   │   ├── search/
    │   │   ├── requests/
    │   │   ├── bookings/
    │   │   ├── payments/
    │   │   ├── escrow/
    │   │   ├── trust/
    │   │   ├── reviews/
    │   │   ├── disputes/
    │   │   ├── messaging/
    │   │   ├── notifications/
    │   │   ├── administration/
    │   │   └── audit/
    │   └── resources/
    │       ├── application.yml
    │       └── db/migration/
    └── test/
        ├── kotlin/bf/nafa/
        └── resources/
```

Each business module uses this internal structure where applicable:

```text
<module>/
├── domain/          # entities/aggregates, value objects, domain rules, domain events
├── application/     # use cases, command/query handlers, ports, transaction orchestration
├── infrastructure/  # JPA mappings/repositories, external adapters, Redis adapters
└── presentation/    # REST controllers, request/response DTOs, API mappers
```

Do not create empty layers mechanically. A simple module may initially have fewer packages, but its ownership boundary must remain clear.

## 4. Layer responsibilities

- `presentation`: HTTP mapping, DTO validation, authentication principal extraction, status codes. No business decisions or direct repository calls.
- `application`: orchestrates use cases, transaction boundaries, authorization policy checks and ports. This is the entry point for module behavior.
- `domain`: business invariants and state transitions. Must not depend on Spring MVC, Redis, HTTP clients or JPA repositories.
- `infrastructure`: persistence and external-system implementations. Framework-specific code stays here.
- `shared`: only cross-cutting primitives such as clock abstraction, ID types, pagination abstraction, correlation context and common error primitives. Never place business-specific rules here.

## 5. Persistence model

Use Spring Data JPA/Hibernate with explicit entity mappings. Prefer module-owned persistence entities and repositories. Do not serialize JPA entities directly. Avoid lazy-loading behavior leaking beyond transaction boundaries. Define fetch plans deliberately. Use database constraints as a final line of defense for uniqueness and referential integrity.

PostgreSQL remains the source of truth. Redis cache entries are disposable and must be rebuildable from PostgreSQL. Financial balances, payment state, escrow state and dispute outcomes must never exist only in Redis.

## 6. Transactions and concurrency

Application use cases define transaction boundaries. A transaction should cover one atomic business operation, not an entire HTTP conversation or external network call. Never hold a database transaction open while waiting on a mobile-money provider or other remote service.

For state transitions:
- validate the current state and actor permissions;
- enforce transition guards in domain/application code;
- use optimistic locking (`@Version`) or an equivalent conditional update where concurrent writes are possible;
- persist the state change and required outbox event in the same database transaction;
- make retry behavior explicit and idempotent.

External calls use a request/response workflow: persist an initiated/pending operation and idempotency key, call the provider outside the DB transaction, then persist the verified result in a new transaction.

## 7. Domain Events and Outbox

Use in-process domain events for module coordination where synchronous consistency is required and safe. Use a transactional outbox when a committed state change must trigger asynchronous work or external publication. The outbox record is written in the same transaction as the business state. A dispatcher publishes pending records and marks them delivered/retryable. Consumers must tolerate duplicate delivery. Redis may be used as transport/queue support, but PostgreSQL outbox remains the durable source.

## 8. API presentation

REST controllers expose `/api/v1`. Controllers call application use cases and return DTOs. Use Bean Validation at request boundaries and repeat critical business validation in the domain/application layer. Use a shared exception handler and a stable error envelope. Collections are paginated. See `docs/05-api/api-guidelines.md`.

## 9. Configuration and profiles

Use environment-based configuration with profiles such as `local`, `test`, `staging` and `production`. Commit safe defaults only. Secrets and production credentials come from environment/secret management. `application.yml` must not contain real credentials. `.env.example` documents variable names and non-secret placeholders.

## 10. Module boundary enforcement

Add architecture tests (for example ArchUnit or equivalent package-level tests) to prevent forbidden dependencies and controller-to-repository shortcuts. These tests are part of normal backend tests, not a separate PostgreSQL test suite.
