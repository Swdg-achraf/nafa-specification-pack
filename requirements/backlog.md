# NAFA MVP Backlog

## EPIC-AUTH — Identity
- AUTH-001 Account registration
- AUTH-002 Login/session
- AUTH-003 Role/authorization integration
- AUTH-004 Secure token handling
- AUTH-005 Sensitive-account MFA capability

## EPIC-USER — Users
- USER-001 User profile
- USER-002 Preferences
- USER-003 Address/location handling

## EPIC-PROV — Providers
- PROV-001 Provider profile
- PROV-002 Skills/categories
- PROV-003 Availability
- PROV-004 Verification state — level ladder per category (Q-003, decided 2026-12-26): L1 identity (document + liveness/screening) required for every provider before the first booking, L2 licence/diploma only for regulated categories, L3 KYB (RCCM, IFU, legal representative, address) for registered businesses, clients at phone + email only; a provider may edit a profile while `PENDING` but is not bookable until `VERIFIED` at the level the category requires; a category carries its required verification level and a regulated category cannot go live without its document type defined with counsel; verifier: eKYC vendor for L1 (covers CNIB and the new AES card) + NAFA admin for licences, business files and exceptions, manual NAFA review as fallback, vendor contract/processor terms/ARCOD transfer authorisation as launch gates; public badge + verification date, never a document or ID number; raw evidence image deleted after the decision (configured delay), result and audit trail kept in private object storage shared with dispute evidence

## EPIC-CAT — Catalog
- CAT-001 Categories
- CAT-002 Services
- CAT-003 Pricing rules baseline — commission is not stored on price rules; a per-category override (Q-007, decided 2026-12-26) needs a schema decision when CAT-001 lands

## EPIC-SEARCH — Search
Search engine: PostgreSQL + PostGIS, no dedicated engine (Q-011, decided 2026-12-26); PostGIS enabled by migration in the search slice; no new table.
- SEARCH-001 Category search — SQL filter over `provider_services` / `service_categories`
- SEARCH-002 Proximity filtering — PostGIS `ST_DWithin` on an indexed geography point; radius is a query parameter, `provider_service_areas.radius_km` is the declared area (Q-011)
- SEARCH-003 Availability filtering — SQL over `provider_availability`
- SEARCH-004 Trust/reputation filtering — SQL over `provider_profiles.trust_score`; thresholds stay Q-005

## EPIC-BOOK — Booking
- BOOK-001 Service request
- BOOK-002 Provider acceptance
- BOOK-003 Booking lifecycle
- BOOK-004 Completion validation

## EPIC-PAY — Payment
- PAY-001 Payment entity/state machine
- PAY-002 Payment initiation — through the PAY-006 adapter, amount re-read from the booking, idempotency key, tested in sandbox (Q-001, decided 2026-12-26: Orange Money + Moov Money, Wave if an aggregator offers it for Burkina; shortlist pawaPay / CinetPay or PayDunya / InTouch (direct or Hub2))
- PAY-003 Provider callback — signature verified, duplicate-safe, reconciled with server state; provider-specific criteria set by the signed contract (Q-001)
- PAY-004 Server-side verification — server queries the provider before any state transition; amount and currency compared; never a success inferred from the client or a bare HTTP 200 (Q-001)
- PAY-005 Idempotency
- PAY-006 Provider adapter boundary

## EPIC-ESC — Escrow
- ESC-001 Create escrow — `HELD` only when the holder confirms the funds are held for that booking (one dedicated NAFA escrow account per payment operator, held by a licensed actor under a written convention); one escrow per booking, duplicate creation prevented, audit event (Q-002, decided 2026-12-26)
- ESC-002 Release escrow — release on NAFA's authenticated instruction through the holder; amount from the booking snapshot; commission + payout ledger entries; idempotent (Q-002; commission Q-007, decided 2026-12-26: provider pays, 10 % global default with an optional per-category override, snapshotted at booking creation, collected at release — holder pays provider the net `provider_payout_amount` and NAFA the commission; rounded to the nearest franc, half up, no minimum; without escrow the collection route stays to settle)
- ESC-003 Freeze on dispute — `HELD` → `FROZEN` when a dispute opens; the release instruction is blocked while frozen; no `FROZEN → RELEASED` without a recorded decision (Q-002, Q-006)
- ESC-004 Refund path — refund follows the holder's rules (a new payout where the original Mobile Money payment is irrevocable); ledger entries from the dispute decision; commission refund policy Q-007 (decided 2026-12-26): full refund ⇒ 0 commission, `PROVIDER_FAVORED` keeps it, any non-zero partial payment (PARTIAL) keeps the commission in full as snapshotted — no prorating; reverse ledger entries only, never an edit of the snapshot; a partial refund larger than the payout and operator/holder fees on refunds stay to settle (Q-002, Q-006, Q-007)

## EPIC-TRUST — Trust
- TRUST-001 Trust event model
- TRUST-002 Trust rule model
- TRUST-003 Trust score versioning
- TRUST-004 Trust update workflow

## EPIC-REV — Reviews
- REV-001 Eligible review
- REV-002 Review creation
- REV-003 Moderation/anti-abuse

## EPIC-DISP — Disputes
- DISP-001 Open dispute
- DISP-002 Evidence (message threads as evidence: Q-018, snapshot rule in the Q-015/Q-018 brief)
- DISP-003 Decision workflow
- DISP-004 Financial outcome

## EPIC-NOTIF — Notifications
- NOTIF-001 Push notifications
- NOTIF-002 Notification preferences

## EPIC-MESSAGING — Messaging (in MVP by Q-010; storage by Q-015, both 2026-11-16)
- MESSAGING-001 Conversation per booking — one thread per booking, created lazily at the first message, membership derived from the booking (ADR-017 decision 4; Q-016, decided 2026-12-26)
- MESSAGING-002 Send and list messages — both parties may write first from `PENDING_PAYMENT`; no decline (ignore or block); no manual close; read-only at `COMPLETED`, `AUTO_COMPLETED`, `CANCELLED`, write refused with `409`; `DISPUTED` is not terminal (Q-016, decided 2026-12-26)
- MESSAGING-003 Realtime delivery channel (ADR-017)
- MESSAGING-004 Report and block
- MESSAGING-005 Server copy purged 60 days after the booking's terminal state, suspended while a dispute is open; payload nulled, row and digest kept (Q-015, Q-021)
- MESSAGING-006 Client copy: encrypted at rest, server-issued key, user-chosen retention — default no expiry, "never" available, clock from the last message (Q-015, Q-020)
- MESSAGING-007 Dispute-only access for support and administrators (Q-018)
- MESSAGING-009 Per-message digest and verification endpoint, integrity only; digest kept 12 months after the purge, suspended while a dispute is open, kept until that deadline on account deletion; `unknown`, never `mismatch`, for a deleted digest (ADR-017 decision 9; Q-022)
- MESSAGING-008 Recovery while the server copy lives, nothing after the purge (Q-019 closed)
- Attachments: **out of the MVP** — text only, no file in a thread (Q-017, decided 2026-12-26; ADR-017 decision 6). No story until the reopening conditions are met (`docs/06-features/messaging/q-017-attachments-decision.md` §0)

## Compliance gates — Q-004 (decided 2026-12-26)
Governing framework: Burkina Faso law 037-2026/ALP and ARCOD. The nine controls of the Q-004 brief
(`docs/04-data/q-004-regulatory-privacy-decision.md` §0) are launch gates of the MVP:
- Processing register — one entry per purpose, with basis, retention and recipients
- ARCOD formalities before go-live — declarations, transfer authorisation, profiling/AI authorisation or opinion (Trust Score V1, AI-assisted dispute processing)
- Impact assessment before enabling the Trust Score V1 and the AI-assisted dispute processing
- DPO designation decision — designated or not, and why
- Breach notification runbook and register — ARCOD within 48 hours; users when the risk is high
- Data-subject rights path — 2 months at most, including contestation of automated reasoning
- Processor contracts — confidentiality, security, reversibility, sub-processor list
- Human validation of automated outcomes; Trust Score reasoning explicable and contestable
- Consent and legal-basis wording per purpose
- Legal note (Burkina Faso counsel) — commissioned, production-launch gate

## EPIC-ADMIN — Administration
First admin client (ADR-018, 2026-12-26): minimal web admin first, then mobile; first screen = provider verification queue (ADMIN-002) + categories (CAT-001); disputes, payments and the full console (P10-03) stay out of scope until Q-006 / Q-012 / P8-03.
- ADMIN-001 Provider/user moderation
- ADMIN-002 Verification management — first admin screen: list providers awaiting verification, approve/refuse with audit trail (Q-003, ADR-018)
- ADMIN-003 Dispute management
- ADMIN-004 Payment/audit inspection

## EPIC-AUDIT — Audit
- AUDIT-001 Critical operation audit
- AUDIT-002 Security events
