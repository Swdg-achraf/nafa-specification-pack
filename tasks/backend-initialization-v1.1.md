# Backend Initialization Plan — v1.1

## Goal
Create a buildable, testable Kotlin/Spring Boot Modular Monolith foundation. This task sequence creates architecture and infrastructure scaffolding only; it does not implement all NAFA business workflows.

## TASK-BE-001 — Repository and Gradle foundation
**References:** ADR-002, ADR-011, ADR-013.  
**Status:** DONE — 2026-11-10 (report: `apps/backend/README.md`).  
**Expected:** `apps/backend/settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, `gradle/libs.versions.toml`, Gradle wrapper, `.gitignore`.  
**Constraints:** pin compatible versions centrally; use the approved Java toolchain; do not use dynamic versions.  
**Acceptance:** `./gradlew tasks` and `./gradlew build` succeed from `apps/backend`; dependency versions are centrally managed and documented.

## TASK-BE-002 — Spring Boot application skeleton
**References:** ADR-001, ADR-002, ADR-011, ADR-013.  
**Status:** DONE — 2026-11-10 (report: `apps/backend/README.md`).  
**Expected:** `NafaApplication.kt`, package root `bf.nafa`, configuration classes only where needed, basic application configuration.  
**Acceptance:** application starts; no business feature is implemented; package structure matches backend architecture.

## TASK-BE-003 — Modular package boundaries
**References:** `backend-modules.md`, ADR-001.  
**Status:** DONE — 2026-11-10 (report: `apps/backend/README.md`).  
**Expected:** module package roots and architecture tests enforcing allowed dependencies.  
**Constraints:** do not add business placeholder classes merely to populate folders; do not allow infrastructure-to-infrastructure imports across modules.  
**Acceptance:** architecture test passes and a short module boundary report is provided.

## TASK-BE-004 — PostgreSQL and Flyway foundation
**References:** ADR-003, ADR-011; Data Model V1 artifacts when present.  
**Status:** DONE — 2026-11-10, with domain tables blocked by Q-013; decision requested 2026-11-11 with options and acceptance criteria (`docs/04-data/q-013-data-model-v1-decision.md`, report: `apps/backend/README.md`).  
**Expected:** datasource configuration, Flyway configuration, initial platform migration only if required, Hibernate validation mode, focused migration integration test.  
**Constraints:** do not recreate or contradict the approved PostgreSQL Schema V1; inspect the repository/project source of truth before writing domain tables. Do not generate a standalone PostgreSQL Test Suite V1.  
**Acceptance:** fresh local PostgreSQL starts, Flyway applies migrations, application readiness succeeds, migration test passes.

## TASK-BE-005 — Redis integration boundary
**References:** ADR-007, ADR-011.  
**Status:** DONE — 2026-11-10 (report: `apps/backend/README.md`).  
**Expected:** Redis configuration and a health/connection integration only if required; adapter boundary for future cache/async use.  
**Constraints:** no financial/business source-of-truth data in Redis. Avoid making Redis availability a prerequisite for unrelated API startup unless explicitly required.  
**Acceptance:** connection configuration is environment-driven; Redis can be tested independently; no business module depends directly on Redis APIs.

## TASK-BE-006 — Security foundation
**References:** ADR-005, `docs/02-architecture/security.md`.  
**Status:** DONE — 2026-11-10; a valid token from the local Keycloak profile is accepted and `NAFA_USER`/`NAFA_ADMIN` rules return 200/403 end to end (report: `apps/backend/README.md`).  
**Expected:** Spring Security baseline, OIDC resource-server configuration, public health endpoint policy and secured API default.  
**Constraints:** do not invent production Keycloak realm/client secrets; use placeholders and documented local setup.  
**Acceptance:** unauthenticated protected request is rejected; health endpoint behavior is explicit; invalid token is rejected.

## TASK-BE-007 — API foundation
**References:** `contracts/openapi.yaml`, `docs/05-api/api-guidelines.md`.  
**Status:** DONE — 2026-11-10 (report: `apps/backend/README.md`).  
**Expected:** `/api/v1` routing convention, global exception mapping, validation, correlation ID handling and OpenAPI generation/validation approach.  
**Acceptance:** sample health or diagnostic endpoint follows conventions; error response is deterministic and documented.

## TASK-BE-008 — Docker Compose and Dev Container
**References:** ADR-009, `docs/09-devops/dev-container.md`.  
**Status:** DONE — 2026-11-10; image, Compose dependencies and Dev Container image verified, the Dev Container launch itself is not exercisable on this machine (report: `apps/backend/README.md`).  
**Expected:** backend Dockerfile, Compose for PostgreSQL/Redis and optional Keycloak profile, `.devcontainer/`.  
**Constraints:** pin image tags; health checks; no committed secrets.  
**Acceptance:** documented one-command local dependency startup; backend can connect from the documented execution mode.

## TASK-BE-009 — CI baseline and delivery report
**References:** `DEFINITION_OF_DONE.md`, `docs/09-devops/ci-cd.md`.  
**Expected:** GitHub Actions workflow for formatting/static checks, unit/integration tests and build.  
**Acceptance:** workflow runs on pull request; report includes commands, results, versions and unresolved setup dependencies.  
**Status:** DONE (local validation only) — 2026-11-10; workflow authored and its commands verified locally, but no git repository exists so it has never run on GitHub; dependency scanning remains an unresolved setup dependency (report: `apps/backend/README.md`).

## Exit criteria
- Backend builds and starts.
- PostgreSQL/Flyway integration works.
- Module boundary checks are in place.
- Security baseline rejects unauthenticated access to protected routes.
- Docker/Dev Container instructions are reproducible.
- Focused tests pass; no standalone PostgreSQL Test Suite V1 has been created.
- No approved business rule or existing Data Model V1 artifact has been silently changed.
