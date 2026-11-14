# Changelog — v1.0 to v1.1

**Date:** 2026-11-09

## Preserved
- Existing product vision and Modular Monolith decision.
- Existing domain areas, feature specifications, stories, backlog and API/event contract baseline.
- PostgreSQL as source of truth; Redis as cache/asynchronous support only.
- Flutter/Riverpod mobile baseline and Keycloak/OIDC identity direction.
- Existing ADRs remain in force unless superseded by an approved new ADR.

## Added or strengthened
- Concrete Kotlin/Spring Boot backend directory and package conventions.
- Module responsibility map and allowed dependency rules.
- JPA/Hibernate and Flyway implementation conventions.
- Transaction boundaries, idempotency, optimistic concurrency and transactional outbox guidance.
- API DTO, validation, error, pagination and authorization conventions.
- Docker Compose and Dev Container requirements.
- Incremental test strategy: JUnit 5 + Testcontainers, integrated with implementation.
- Backend initialization task plan and acceptance criteria.

## Corrected
- Clarified that the pack is an implementation specification, not a generated backend codebase.
- Removed ambiguity around a separate PostgreSQL Test Suite V1: it is explicitly out of scope for now because Smoke/Integrity checks already passed.
- Updated OPEN_QUESTIONS to distinguish accepted product directions from genuinely unresolved operational decisions.

## No product-rule change
This version does not intentionally modify NAFA's approved business rules for requests, bookings, mobile-money payments, escrow, Trust, disputes, reviews, cancellation, reimbursement or expiration. Any discrepancy discovered between this pack and a more recent approved artifact must be reported, not silently resolved by the coding agent.
