# Open Questions

Only unresolved decisions belong here. A coding agent must not invent answers. Status values: `OPEN`, `BLOCKED`, `DECIDED`, `DEFERRED`.

| ID | Area | Question still requiring a decision | Status | Impact |
|---|---|---|---|---|
| Q-001 | Payment | Which Mobile Money provider(s) are contractually available for the MVP? | OPEN | Provider adapter implementation |
| Q-002 | Payment / Escrow | What exact escrow/fund-holding mechanism is legally and contractually supported by the selected provider(s)? | OPEN | Live money movement and escrow activation |
| Q-003 | Compliance | What KYC/KYB level is required for each provider category and which party performs verification? | OPEN | Identity / Providers / Trust |
| Q-004 | Compliance | Which Burkina Faso regulatory and privacy obligations apply to NAFA's operating entity and data flows? | OPEN | Data governance / production launch |
| Q-005 | Trust | The Trust Score V1 approach has been accepted; what operational thresholds, review cadence and policy actions require final product approval? | OPEN | Trust configuration and moderation policy; must not block core module scaffolding |
| Q-006 | Disputes | The V1 workflow uses AI-assisted case processing with human validation for unclear/complex cases. What evidence-retention policy, reviewer authority matrix and escalation SLA will apply? | OPEN | Dispute operations and production policy |
| Q-007 | Commission | What is the initial NAFA commission model and when is it calculated/collected? | OPEN (representation decided 2026-11-12: booking snapshot + ledger, see Q-013 §9.5; the rate source, collection moment and refund treatment remain open) | Payment / business model |
| Q-008 | Infrastructure | Which production hosting provider and data region will be selected? | OPEN | Production deployment |
| Q-009 | Availability | What production RTO/RPO and availability targets are required? | OPEN | Backup / disaster recovery |
| Q-010 | Messaging | Is in-app realtime messaging included in MVP or deferred? | OPEN | Messaging implementation scope |
| Q-011 | Search | Is PostgreSQL/PostGIS sufficient for MVP search, or is a dedicated search engine required? | OPEN | Search implementation; start with PostgreSQL unless evidence requires otherwise |
| Q-012 | Administration | What exact admin roles and approval permissions are required at launch? | OPEN | Administration / authorization matrix |
| Q-013 | Data model | **DECIDED 2026-11-12.** `nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql` is the governing Data Model V1 / PostgreSQL Schema V1, APPROVED v1.0 (36 tables, 13 enums, 17 triggers, 102 indexes, amendments A1–A8 applied), recorded in ADR-015. Original question:  **Decision requested:** which artifact governs module tables — (A) an owner-supplied external Data Model V1 / PostgreSQL Schema V1, (B) a Data Model V1 authored in this pack and approved slice by slice, (C) per-story tables with no global model, or (D) defer until Q-001…Q-012 close? Recommendation and acceptance criteria: `docs/04-data/q-013-data-model-v1-decision.md`. A concrete proposal (**D-013**, adopting `nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql` with amendments A1–A8) is ready for approval in §9 of that brief. | OPEN | All module table migrations; TASK-BE-004 deliberately created no domain table. Seven modules could be modeled now without inventing rules (see §6 of the brief) |
| Q-014 | Data model / Identity | Which identity attributes are authoritative in PostgreSQL versus Keycloak (credentials, sessions, MFA), and is a local `Session` table needed at all? Recommended: Keycloak owns authentication state, PostgreSQL owns business identity, no local session/role tables, Keycloak-first account creation with compensation (`docs/04-data/q-013-data-model-v1-decision.md` §10). | DECIDED (2026-11-12) | Decision: Keycloak owns authentication state (credentials, sessions, MFA, realm roles); PostgreSQL owns business identity (`users.id`, `idp_subject`, `status`, contact copies, KYC evidence). No local `Session`/`Role`/`UserIdentity` tables; contact copies are write-through from validated claims and not editable through the API; `users.status` is enforced on every protected use case; unknown `sub` fails closed. Account creation is Keycloak-first with compensation. Recorded in Q-013 §10. **Unblocks:** the `users` table (`idp_subject`, `status`) as the first migratable slice, plus JWT-to-row resolution and suspension enforcement for AUTH-001/002. **Still blocked by other questions:** KYC level (Q-003), admin role matrix (Q-012), MFA policy (AUTH-005) |

## Q-013 — how the decision is taken

Status values stay `OPEN` until the owner answers; the brief is the decision instrument, not a decision.

1. **Verify whether option A exists.** If the external Data Model V1 / PostgreSQL Schema V1 already exists, supplying it settles Q-013 outright; no in-pack authoring is needed.
2. **Otherwise approve option B**, whose first slice is Identity + Users + Audit: the only slice the current baseline constrains and no payment/regulatory question gates.
3. **Answer Q-014** before the Identity slice can be approved, because it decides what PostgreSQL stores at all.
4. **Record the outcome.** The governing artifact is committed under `docs/04-data/`, marked `APPROVED` with a version and date, referenced from `docs/00-project/source-of-truth.md`, and this row moves to `DECIDED`.

Nothing in the brief authorizes writing a migration: `hibernate.ddl-auto: validate` stays, and a table is only created once its slice is approved.

## Resolved constraints carried into v1.1

- Backend stack Kotlin + Spring Boot is approved.
- Modular Monolith, PostgreSQL, JPA/Hibernate, Flyway, Redis, Spring Security, JUnit 5, Testcontainers, Docker and Dev Container are the implementation baseline.
- Smoke and Integrity checks already completed are accepted. Do not create a standalone PostgreSQL Test Suite V1 now; integrate focused tests progressively with backend development.
- Dispute Engine V1 is AI-assisted; human validation remains for unclear/complex cases. Do not implement autonomous final adjudication without an explicit approved policy.
- NO_SHOW evidence handling follows the previously validated option B. Consult the approved dispute requirements before changing it.
