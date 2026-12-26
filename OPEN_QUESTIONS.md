# Open Questions

Only unresolved decisions belong here. A coding agent must not invent answers. Status values: `OPEN`, `BLOCKED`, `DECIDED`, `DEFERRED`.

| ID | Area | Question still requiring a decision | Status | Impact |
|---|---|---|---|---|
| Q-001 | Payment | Which Mobile Money provider(s) are contractually available for the MVP? | DECIDED 2026-12-26 — **rails: Orange Money + Moov Money**; **Wave also accepted if an aggregator offers it contractually for Burkina Faso** (not verified on 2026-12-26; otherwise added later behind the same adapter). **Access:** one aggregator covering the rails. **Shortlist for written quotes and sandbox:** pawaPay, CinetPay or PayDunya, InTouch Burkina (direct or via Hub2); sign one, keep a second as fallback. **If no contract before launch:** no live provider, test adapter only. Custody of funds is Q-002; the signed contract is a launch gate after the Q-004 entity decision. Record: `docs/06-features/payment/q-001-payment-provider-decision.md` | PAY-002/003/004 unblocked; the signed provider contract is a launch gate; escrow custody stays Q-002 |
| Q-002 | Payment / Escrow | What exact escrow/fund-holding mechanism is legally and contractually supported by the selected provider(s)? | DECIDED 2026-12-26 — **holder:** one dedicated **NAFA account per payment operator** (Orange Money, Moov Money, Wave where available) holds the funds before release. **Legal condition:** the account must be a **dedicated escrow/cantonnement account held by a licensed actor** (bank or licensed payment institution) that actually receives, keeps and releases the funds under a written convention (BCEAO Instruction 001-01-2024 arts. 9, 48); an ordinary NAFA merchant account operated by NAFA itself is not an escrow; counsel validates under art. 9 and the banking law before launch. **`HELD`:** only when the holder confirms the funds are held for that booking. **Fallback:** if no written mechanism is confirmed before launch — no live payment (test adapter) or direct payment without an escrow promise. Record: `docs/06-features/escrow/q-002-escrow-mechanism-decision.md` | ESC-001 to ESC-004 gain their acceptance criteria; real money stays off until the holder's written terms and counsel validation |
| Q-003 | Compliance | What KYC/KYB level is required for each provider category and which party performs verification? | OPEN | Identity / Providers / Trust |
| Q-004 | Compliance | Which Burkina Faso regulatory and privacy obligations apply to NAFA's operating entity and data flows? | DECIDED 2026-12-26 — governing framework: **law 037-2026/ALP and ARCOD** (replacing law 001-2021/AN and the CIL). **Entity (C):** build entity-neutral, decide with counsel before launch. **Hosting (A):** abroad allowed, with **ARCOD prior authorisation** for the transfer as a launch gate; no sensitive or identifying health data abroad. **Retention (A):** the pack's numbers confirmed as configured defaults pending the legal note (thread 24 months after the last message; purge at `booking_terminal_at + 60 days` with dispute hold; digest 12 months after purge; access audit ≥ 12 months; account deletion AUTH-001 option A, anonymisation + `phone_hash` as target once counsel confirms). **Controls (A):** the nine controls are launch gates of the MVP. **Legal note: commissioned** (launch gate). Record: `docs/04-data/q-004-regulatory-privacy-decision.md` | Data governance / production launch; the legal note and the nine controls are launch gates |
| Q-005 | Trust | The Trust Score V1 approach has been accepted; what operational thresholds, review cadence and policy actions require final product approval? | OPEN | Trust configuration and moderation policy; must not block core module scaffolding |
| Q-006 | Disputes | The V1 workflow uses AI-assisted case processing with human validation for unclear/complex cases. What evidence-retention policy, reviewer authority matrix and escalation SLA will apply? | OPEN | Dispute operations and production policy |
| Q-007 | Commission | What is the initial NAFA commission model and when is it calculated/collected? | OPEN (representation decided 2026-11-12: booking snapshot + ledger, see Q-013 §9.5; the rate source, collection moment and refund treatment remain open) | Payment / business model |
| Q-008 | Infrastructure | Which production hosting provider and data region will be selected? | OPEN | Production deployment |
| Q-009 | Availability | What production RTO/RPO and availability targets are required? | OPEN | Backup / disaster recovery |
| Q-010 | Messaging | Is in-app realtime messaging included in MVP or deferred? | DECIDED 2026-11-16 — **in the MVP, with a realtime transport** (option C of the brief; brief: `docs/06-features/messaging/q-010-messaging-scope-decision.md`, transport: `adr/ADR-017-realtime-messaging.md`, ACCEPTED 2026-12-26). First slice is text only: no attachments, no receipts, no presence. Opens Q-015 to Q-018. | Messaging module, mobile conversation screen, schema v1.2; it no longer blocks P6-05 (notifications never depended on it) |
| Q-011 | Search | Is PostgreSQL/PostGIS sufficient for MVP search, or is a dedicated search engine required? | OPEN | Search implementation; start with PostgreSQL unless evidence requires otherwise |
| Q-012 | Administration | What exact admin roles and approval permissions are required at launch? | OPEN | Administration / authorization matrix |
| Q-013 | Data model | **DECIDED 2026-11-12.** `nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql` is the governing Data Model V1 / PostgreSQL Schema V1, APPROVED v1.0 (36 tables, 13 enums, 17 triggers, 102 indexes, amendments A1–A8 applied), recorded in ADR-015. Original question:  **Decision requested:** which artifact governs module tables — (A) an owner-supplied external Data Model V1 / PostgreSQL Schema V1, (B) a Data Model V1 authored in this pack and approved slice by slice, (C) per-story tables with no global model, or (D) defer until Q-001…Q-012 close? Recommendation and acceptance criteria: `docs/04-data/q-013-data-model-v1-decision.md`. A concrete proposal (**D-013**, adopting `nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql` with amendments A1–A8) is ready for approval in §9 of that brief. | **DECIDED** (status cell corrected 2026-11-16: it still read `OPEN` while §9.3 step 3 and ADR-015 recorded the acceptance) | All module table migrations; TASK-BE-004 deliberately created no domain table. Seven modules could be modeled now without inventing rules (see §6 of the brief) |
| Q-014 | Data model / Identity | Which identity attributes are authoritative in PostgreSQL versus Keycloak (credentials, sessions, MFA), and is a local `Session` table needed at all? Recommended: Keycloak owns authentication state, PostgreSQL owns business identity, no local session/role tables, Keycloak-first account creation with compensation (`docs/04-data/q-013-data-model-v1-decision.md` §10). | DECIDED (2026-11-12) | Decision: Keycloak owns authentication state (credentials, sessions, MFA, realm roles); PostgreSQL owns business identity (`users.id`, `idp_subject`, `status`, contact copies, KYC evidence). No local `Session`/`Role`/`UserIdentity` tables; contact copies are write-through from validated claims and not editable through the API; `users.status` is enforced on every protected use case; unknown `sub` fails closed. Account creation is Keycloak-first with compensation. Recorded in Q-013 §10. **Unblocks:** the `users` table (`idp_subject`, `status`) as the first migratable slice, plus JWT-to-row resolution and suspension enforcement for AUTH-001/002. **Still blocked by other questions:** KYC level (Q-003), admin role matrix (Q-012), MFA policy (AUTH-005) |
| Q-015 | Messaging / Legal | How long are conversations retained, and what happens on account deletion or on a dispute closure? | DECIDED 2026-11-16, **revised the same day** — messages are stored **both on the client and on the server**. The client decides whether to keep its own copy (encrypted at rest, key issued by the application server). The **server deletes its copy 60 days after the end of the iteration** — read as the booking reaching a terminal state, because the pack defines no "iteration". Nothing is recoverable after that, **but the server keeps a per-message digest** after the purge (added 2026-11-16), so a copy held by a party can still be verified later; the digest scheme is ADR-017 decision 9. | Server purge job (60 days after the booking's terminal timestamp), client retention feature, digest store and verification endpoint, dispute window capped at 60 days |
| Q-016 | Messaging | Who may open a conversation on a booking, and may the other party decline or close it? | DECIDED 2026-12-26 — **one thread per booking**, created at the first message, membership derived from the booking; **both parties write first from `PENDING_PAYMENT`**; **no decline** (ignore or block only); **no manual close**; **read-only** at `COMPLETED` / `AUTO_COMPLETED` / `CANCELLED` (write refused with `409`); `DISPUTED` is not terminal, so the thread stays writable during an open dispute. Record: `docs/06-features/messaging/q-016-conversation-lifecycle-decision.md` | Conversation lifecycle rules; `MESSAGING-001` and `MESSAGING-002` carry their acceptance criteria; no extra schema column (the rule is derived from `bookings.status`) |
| Q-017 | Messaging | Are attachments allowed, and with which size, type and storage limits (ADR-008)? | DECIDED 2026-12-26 — **no attachments in the MVP** (option A of the brief): the thread stays text-only, as ADR-017 decision 6 states. Reopening conditions recorded: moderation answered (Q-005, Q-012), legal answer on files and metadata (Q-004), object storage provisioned — ideally once, shared with dispute evidence (`DISP-001/002`). The ready-made images-only rule set stays in the brief for a later slice. Record: `docs/06-features/messaging/q-017-attachments-decision.md` | No `attachment` table, no upload endpoint, no object storage for messaging in the MVP; nothing in the MVP is blocked by Q-017 |
| Q-018 | Messaging / Disputes | Are messages disclosed in a dispute, and to whom (both parties, reviewer, both)? | DECIDED 2026-11-16 — a user always sees the messages they exchanged; they become visible to **support and administrators only when a dispute is opened**. Scope/audit/notification of that access are engineering requirements, not decisions | Dispute tooling; needs Q-019 to say where the readable copy lives |
| Q-019 | Messaging / Storage | Does the application server keep an encrypted copy of conversations (escrow of ciphertext and keys), or does only the device hold them? | DECIDED 2026-11-16 — **the server holds a copy** for 60 days after the end of the iteration, so dispute access is server-mediated and recovery is possible inside that window, and impossible after it | Schema v1.2 returns with conversation/message tables; the storage ADR can be finalised |
| Q-020 | Messaging | What is the default local retention period, which values may the user pick, and may expiry be disabled? | DECIDED 2026-11-16 — **no expiry by default**, "never" available (and the default), **clock from the last message of the thread**. Picker: 1 day, 2 weeks, 3 months, 1 year, never. Record: `docs/06-features/messaging/q-020-client-retention-decision.md` | Client retention UI (`MESSAGING-006`); no server schema or migration |
| Q-021 | Messaging / Disputes | Does opening a dispute suspend the 60-day server deletion of the disputed conversation? | DECIDED 2026-11-16 — **yes**: an open dispute suspends the server purge **until the dispute is resolved**. The period *after* resolution (deletion at once, or a fresh window) is evidence policy and stays with Q-006 | The purge job implements a hold keyed on the case state; a case can no longer lose its server copy mid-flight |
| Q-022 | Messaging / Legal | How long are message digests retained after the payload purge, and do they survive account deletion? | DECIDED 2026-12-26 — **the digest is kept 12 months after the payload purge**; an **open dispute suspends that deletion until the dispute is resolved** (same hold as Q-021); after the deadline the digest is deleted and verification answers `unknown`, never `mismatch`. **Account deletion:** the digests stay until their normal deadline; a verification result never names an author. 12 months is a configured value, not a code constant. Record: `docs/06-features/messaging/q-022-digest-retention-decision.md` | Digest store growth, account-deletion behaviour, Q-004 (a digest of a short message can be personal data) |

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

## What each question blocks, and when an answer is needed (P0-06)

Added 2026-11-16. The `Impact` column says what breaks; this table says which plan tasks stop
there and the latest point at which the answer is useful. Dates are derived from the dependency
order of `NAFA_plan_mise_en_oeuvre.xlsx`, not invented commitments.

| ID | Blocks these tasks | Answer needed before |
|---|---|---|
| Q-001 | — (decided; the signed provider contract is a launch gate) | — |
| Q-002 | — (decided; no live money until the holder's written terms and counsel validation) | — |
| Q-003 | P3-07 (evidence collection only), P9-04 | onboarding a real provider |
| Q-004 | — (decided; the legal note and the nine controls are launch gates) | — |
| Q-005 | P5-04 (threshold value), P8-01 (weights) | enabling the reputation filter |
| Q-006 | P7-09, P8-03, P8-04 | opening the first dispute |
| Q-007 | P3-03 (commission part only), P7-10 | computing a payout or a refund |
| Q-008 | P9-03, P11-03 | provisioning a production environment |
| Q-009 | P9-02, P9-06 | proving a restore, setting load budgets |
| Q-011 | P4-08, P5-02 | building the proximity search |
| Q-012 | P10-03, admin authorization matrix | opening the admin console |
| Q-013 | — (decided) | — |
| Q-014 | — (decided) | — |
| Q-015 | — (decided) | — |
| Q-016 | — (decided) | — |
| Q-017 | — (decided: no attachments in the MVP) | — |
| Q-018 | — (decided) | — |
| Q-019 | — (decided) | — |
| Q-020 | — (decided) | — |
| Q-021 | — (decided) | — |
| Q-022 | — (decided) | — |

Note on Q-014: it is the **Keycloak / PostgreSQL identity split**, not the commission. The
commission *representation* is amendment A3 of Q-013 (§9.4–§9.5): nullable snapshot columns on
`bookings` plus the financial ledger. The plan spreadsheets label Q-014 as "Commission / ledger",
which is a labelling error to correct there, not a second decision to take.
