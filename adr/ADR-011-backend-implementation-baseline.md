# ADR-011 — Backend Implementation Baseline

## Status
APPROVED — implementation baseline, 2026-11-09

## Context
The v1.0 pack selected Kotlin + Spring Boot and PostgreSQL but did not define enough implementation conventions for a coding agent to initialize the backend consistently. The project needs a reproducible Modular Monolith foundation without changing product rules.

## Decision
The backend implementation baseline is:
- Kotlin + Spring Boot;
- REST API documented with OpenAPI under `/api/v1`;
- Spring Data JPA / Hibernate for persistence;
- PostgreSQL as durable source of truth;
- Flyway for all schema evolution;
- Spring Security and the approved Keycloak / OIDC identity direction;
- Redis for cache/asynchronous support only;
- JUnit 5 + Testcontainers for focused tests added incrementally;
- Docker Compose + Dev Container for local reproducibility.

Module boundaries and package responsibilities are defined in `docs/02-architecture/backend-modules.md`. Dependency versions must be pinned centrally and must not use dynamic versions. The coding agent must document selected compatible versions rather than silently changing the technology baseline.

## Consequences
A single deployable backend is built first. Business modules remain isolated in code. PostgreSQL owns business/financial state. Flyway migrations and focused tests accompany implementation. No microservices, Kubernetes or standalone PostgreSQL Test Suite V1 are introduced by this decision.

## Reversal
A replacement requires a new approved ADR.
