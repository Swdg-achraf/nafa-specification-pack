# State Machines

**Reference:** the enum vocabularies of the Data Model V1 artifact
(`nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql`) are authoritative, per decision
**D-013 / A4** (2026-11-12). These are the only strings the database accepts; application code
must not introduce synonyms (`SUCCESS` vs `SUCCEEDED`, `CANCELLED` vs `CLIENT_CANCELLED`).

Guards (who may trigger a transition, under which conditions) are implemented and tested server
side; the enum records the state space, not the permission model.

## Service request — `request_status`

```text
DRAFT → SUBMITTED → MATCHING → PROVIDER_OFFERED → ACCEPTED
          └────────────┴──────────→ CANCELLED
          └────────────┴──────────→ EXPIRED
```

`expires_at` is fixed at submission: `submitted_at + 14 days` (confirmed product rule,
2026-11-12). A request cannot be accepted after `expires_at`.

## Provider offer — `offer_status`

```text
PENDING → ACCEPTED | REJECTED | WITHDRAWN | INVALIDATED | EXPIRED
```

At most one `PENDING` or `ACCEPTED` offer per (request, provider); earlier versions stay as
history and are never deleted.

## Booking — `booking_status`

```text
PENDING_PAYMENT → CONFIRMED → SCHEDULED → IN_PROGRESS
                    │              │            ├→ PROVIDER_COMPLETED → AWAITING_CLIENT_CONFIRMATION
                    │              │            │                          ├→ COMPLETED
                    │              │            │                          └→ AUTO_COMPLETED
                    │              │            └→ DISPUTED
                    │              └→ CANCELLED | CLIENT_CANCELLED | PROVIDER_CANCELLED
                    └→ CANCELLED | PROVIDER_NO_SHOW
```

- `COMPLETED` requires client confirmation; `AUTO_COMPLETED` is set by the system when the client
  confirmation window elapses (window value is still open — do not invent it in code).
- `PROVIDER_NO_SHOW` requires at least 60 minutes of waiting (`no_show_wait_minutes >= 60`,
  confirmed product rule, 2026-11-12) and follows the approved NO_SHOW evidence option B.
- `DISPUTED` blocks completion and freezes escrow.

## Payment — `payment_status`

```text
INITIATED → PROCESSING → SUCCEEDED
     │            └────→ FAILED
     └──────────────────→ EXPIRED
```

Escrow and release are **not** payment states: they live in `escrow_status`. At most one
`SUCCEEDED` payment per booking (`uq_one_successful_payment_per_booking`); each retry is a new row
with its own `attempt_no` and `idempotency_key`. Clients can never set `SUCCEEDED`: only a verified
provider callback or server-side verification may.

## Escrow — `escrow_status`

```text
PENDING → HELD → RELEASE_PENDING → RELEASED
            │            └────────→ REFUND_PENDING → REFUNDED
            └→ FROZEN (dispute) → RELEASE_PENDING | REFUND_PENDING
```

`HELD` means the funds are **confirmed held by the holder** (Q-002, decided 2026-12-26: one
dedicated NAFA escrow account per payment operator, held by a licensed actor under a written
convention); a mere payment success does not set `HELD`.

`FROZEN` is mandatory when a dispute opens on the booking. Every transition writes a
`financial_operations` row, balanced `financial_ledger_entries`, a `domain_events` row and an
`outbox_events` row inside one transaction.

## Dispute — `dispute_status`

```text
OPENED → EVIDENCE_COLLECTION → ANALYSIS → DECISION_PENDING
                                              ├→ AUTO_RESOLVED
                                              ├→ DECIDED
                                              └→ HUMAN_REVIEW → ESCALATED → DECIDED
DECIDED | AUTO_RESOLVED → CLOSED
```

Outcome is a separate vocabulary: `dispute_outcome` = `CLIENT_FAVORED | PROVIDER_FAVORED | PARTIAL`.
An AI-assisted analysis may only *propose*; a `dispute_decisions` row records the actor
(`actor_type` includes `AI_AGENT`, `SYSTEM`, `ADMIN`) so autonomous adjudication is always visible
and auditable. Human validation for unclear/complex cases remains required (Q-006).

## Provider verification — `verification_status`

```text
UNVERIFIED → PENDING → VERIFIED | REJECTED
```

No `UNVERIFIED → VERIFIED` jump without evidence (P3-07). Q-003 (decided 2026-12-26): one
`provider_verifications` row per level asked — **L1 identity** for every provider before the first
booking, **L2 licence/diploma** only for regulated categories, **L3 KYB** for registered
businesses; a provider is bookable only when `VERIFIED` at the level the category requires. The
reviewer is a NAFA admin for L2, L3 and exceptions; the eKYC vendor result feeds L1.

## Financial operation — `financial_operation_status`

```text
PENDING → PROCESSING → SUCCEEDED | FAILED
```

`financial_operations.operation_type` (`ESCROW_HOLD`, `ESCROW_RELEASE`, `REFUND`, `PROVIDER_PAYOUT`,
`ADJUSTMENT`) is orthogonal to status: the type says what the operation is, the status says where it
stands.
