# NAFA Engineering Specification Pack

**Version:** 1.1  
**Status:** Engineering baseline — backend initialization specification  
**Purpose:** Provide Freebuff with an actionable, traceable specification for implementing NAFA without making unapproved product or architecture decisions.

## 1. Product context

NAFA is a proximity-services marketplace for Burkina Faso. Its product vision is **« système d’exploitation des services à proximité »**. The platform connects clients, service providers and administrators and includes discovery, service requests, booking, mobile-money payment integration, escrow workflow, reviews, Trust Engine, dispute handling, messaging, notifications and audit.

## 2. Approved technical baseline

- Mobile: Flutter / Dart / Riverpod.
- Backend: Kotlin + Spring Boot.
- Backend architecture: Modular Monolith.
- API: REST, OpenAPI, `/api/v1`.
- Persistence: Spring Data JPA / Hibernate.
- Database: PostgreSQL — source of truth for business and financial state.
- Schema migrations: Flyway.
- Security: Spring Security; identity integration through the approved Keycloak / OIDC baseline.
- Cache and asynchronous support: Redis; never the source of truth for financial state.
- Domain Events + Transactional Outbox for reliable publication of committed business events.
- Tests: JUnit 5 and Testcontainers, integrated incrementally as backend modules are implemented.
- Local reproducibility: Docker Compose and Dev Container.

Exact dependency versions must be pinned centrally (Gradle version catalog and Gradle wrapper). Dynamic versions such as `+`, `latest.release` or unpinned container tags are prohibited. The coding agent must select mutually compatible stable versions, document the selected versions and not silently upgrade the baseline.

## 3. What changed in v1.1

The v1.0 conceptual architecture is made implementation-ready through:
- a concrete backend directory and package structure;
- module responsibilities and dependency rules;
- persistence and Flyway conventions;
- transaction, idempotency and outbox requirements;
- API, security and error-handling conventions;
- Docker / Dev Container expectations;
- incremental testing guidance and an executable initialization task sequence.

See `CHANGELOG_v1.1.md` for the complete change record.

## 4. First implementation target

The first target is **backend foundation only**: create a buildable Kotlin/Spring Boot Modular Monolith, wire PostgreSQL and Flyway, establish module boundaries, add health checks, configure Redis integration without making it mandatory for financial correctness, and provide a minimal integration-test path.

Do not implement all business features during initialization. Do not generate a separate PostgreSQL Test Suite V1 at this stage. Smoke and integrity checks already completed are accepted as the baseline; add focused tests alongside each backend capability.

## 5. Source of truth and ambiguity

Read `AGENTS.md` and `docs/00-project/source-of-truth.md` first. Approved requirements and ADRs remain authoritative. Do not alter approved business rules as a side effect of technical implementation. Record unresolved decisions in `OPEN_QUESTIONS.md` and block only the work that depends on them.

## 6. Repository map

- `apps/backend/`: target backend application location; specification only, no generated application source in this pack. Source code lives in the separate working directory `../nafa/` (ADR-014).
- `docs/`: product, domain, architecture, data, API, feature, testing and operations specifications.
- `adr/`: architecture decisions.
- `contracts/`: API and event contracts — kept as a **single** copy in the working directory `../nafa/contracts/` (ADR-014), so the code and the contract can never drift.
- `requirements/`: epics, stories and backlog.
- `tasks/`: ordered, agent-executable work items.
- `tests/`: reserved for project-level test assets; module tests live with backend source.
