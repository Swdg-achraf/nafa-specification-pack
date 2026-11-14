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
