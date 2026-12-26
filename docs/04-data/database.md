# Database Architecture — PostgreSQL

## Source of truth

PostgreSQL is authoritative for user/provider business records, requests, bookings, payment attempts, escrow state, refunds, disputes, trust history, reviews and audit records. Redis is never authoritative for these records.

## Modeling rules

- Use explicit primary keys and foreign keys.
- Use database uniqueness/check constraints for invariants that must survive concurrent requests.
- Use appropriate numeric precision for money; never use floating-point types for monetary amounts.
- Store currency explicitly with every monetary amount.
- Store timestamps as timezone-aware instants (UTC at rest); convert to local display time at the presentation boundary.
- Use explicit status columns/enums with controlled transitions; do not treat arbitrary strings as valid states.
- Use optimistic locking or conditional updates for concurrently modified aggregates.
- Prefer soft deactivation for user/provider profiles where history must remain; financial and audit records are not routinely hard-deleted.
- Add indexes from documented query patterns, not speculatively on every column.

## Module ownership

Each module owns its tables and repository access. A shared PostgreSQL database is acceptable for MVP, but ownership is logical and enforced in code. Cross-module direct SQL/JPA access is prohibited. Cross-module IDs may be stored as references; use application interfaces/events for behavior.

## Money and financial integrity

Payment and escrow records must preserve provider reference, idempotency key, amount, currency, state, timestamps and reconciliation/audit metadata as applicable. Any ledger-like representation must be append-oriented and balanced by explicit business operations. Never calculate financial truth from cache values.

## Data lifecycle

Define retention/deletion/anonymization rules before production launch, especially for identity, location, message attachments, dispute evidence and audit data. Relevant compliance decisions remain in OPEN_QUESTIONS.

Messages are stored on **both** sides (Q-015, revised 2026-11-16): `conversation` and `message` tables
in the server schema, plus an encrypted copy on the device whose key is issued by the application
server. The server deletes its copy **60 days after the booking reaches a terminal state**
(`purge_after`), which is therefore the longest a late dispute can rely on it; an **open dispute
suspends the purge until it is resolved** (Q-021). The purge does **not** delete the row: it sets
`body` to NULL and `purged_at`, and keeps `body_digest` and `digest_key_version`, so a copy a party
holds can still be verified. Those rows are kept 12 months after the purge, suspended while a
dispute is open, and stay until that deadline when an account is deleted (Q-022, decided
2026-12-26); the message row carries `digest_purge_after`. Dispute access is limited to an
open case (Q-018). Details:
`../06-features/messaging/q-015-q-018-retention-and-disclosure-decision.md`. The legal floors and periods stay with Q-004 (decision brief: `q-004-regulatory-privacy-decision.md`).

### Retention defaults (Q-004, decided 2026-12-26)

Confirmed as **configured defaults pending the Burkina Faso legal note**; every value is
configuration, not a migration constant, so the legal note can change it without a schema change.

| Data | Default | Rule |
|---|---|---|
| Message body | Purged `booking_terminal_at + 60 days` after the booking reaches a terminal state | Held while a dispute is open (Q-021); row and digest kept (Q-015) |
| Message digest | Purged 12 months after the body purge | Held while a dispute is open (Q-022); a missing digest answers `unknown`, never `mismatch` |
| Active thread | 24 months after the last message | Proposal of the Q-015/Q-018 brief, confirmed as a default |
| Access audit | At least 12 months | Must exceed the dispute window |
| Account deletion | AUTH-001 option A for v1; anonymisation with salted `phone_hash` (option C) as the target once counsel confirms | No routine hard delete of financial records |
| Financial and accounting records | Per the accounting rule counsel confirms | Never routinely deleted |
| Attachments | None in the MVP | Q-017 decided |
| Dispute evidence | Per Q-006 (open) | Evidence policy still open |
