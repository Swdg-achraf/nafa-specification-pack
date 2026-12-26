# AUTH-001 — Registration: decision brief

**Status:** DECIDED — 2026-11-12. **R1 = phone mandatory**, **R2 = hard rejection with a unique index
on `lower(email)`**, **R3 = activation gated on email verification**, **R4 = number reserved,
reactivation through support**, **R5 = email mandatory at registration**. The story is `APPROVED` and
the schema consequence is artifact **v1.1**.
**Story:** `requirements/stories/AUTH-001.md` (account registration).
**Blocks:** the registration endpoint of the identity slice (`V003`), and every later flow that
depends on a user row existing (`PROV-001`, `BOOK-001`, reviews, disputes).
**Already decided, not open here:** the schema is APPROVED v1.0 (D-013/ADR-015); identity split is
Q-014 (Keycloak owns credentials and sessions, PostgreSQL owns the business identity); account
creation is Keycloak-first with compensation.

## What the approved schema already imposes

| Constraint | Consequence for this story |
|---|---|
| `users.idp_subject varchar(64) NOT NULL UNIQUE` | a local row cannot exist without an IdP subject; registration must create the Keycloak user first |
| `users.phone_e164 varchar(20) NOT NULL UNIQUE` | a phone number is mandatory today, and two accounts cannot share one |
| `users.email varchar(254) UNIQUE` (nullable) | email is optional; uniqueness is **case-sensitive** in PostgreSQL by default |
| `users.status user_status` = `ACTIVE`, `SUSPENDED`, `BANNED` | there is **no** `PENDING_VERIFICATION` state |
| `phone_verified_at`, `email_verified_at` | verification is recorded as an instant, independent of `status` |
| `users.deleted_at` (soft delete) | a deleted row still occupies its phone and email |

Because the artifact is now `APPROVED v1.0`, any of the answers below that requires a schema change
implies **v1.1 with a new decision**, not a silent edit.

## R1 — Is a phone number mandatory at registration?

| Option | Cost | Consequence |
|---|---|---|
| **A. Phone required, email optional** (recommended) | none — matches the approved schema | every account has a reachable identity anchor; mobile-money payer identification and SMS recovery stay possible |
| B. Phone or email, at least one | schema v1.1 (`phone_e164` nullable + `CHECK` at least one contact) | two shapes of account, two recovery paths, and no reliable anchor for a payment payer |
| C. Email only | schema v1.1 | wrong for a phone-first market and for mobile money, where the payer is an MSISDN |

**DECIDED 2026-11-12: option A — a phone number is mandatory at registration.** No schema change is
needed: `users.phone_e164` is already `NOT NULL UNIQUE`. Email was declared optional at this point;
that part is now in conflict with R3, see R5 below.

## R2 — What counts as a duplicate identity?

Options:

| Option | Behaviour |
|---|---|
| **A. Hard rejection on phone collision, rejection on email collision** (recommended) | `409 CONFLICT` with a field error naming `phone` or `email`; no account is created, no auto-linking, no merging |
| B. Rejection on phone, ignore email collision | two accounts may share an email; recovery by email becomes ambiguous |
| C. Merge or claim the existing account | a takeover risk unless the claimant proves ownership of the existing identity; needs its own workflow and is not MVP |

**DECIDED 2026-11-12: option A, including the database-side unique index on `lower(email)`.**
The uniqueness constraints enforce it, so the API only has to translate the violation into the
standard error envelope: `409`, `fieldErrors` on `phone` or `email`, and the correlation ID. Two rules
make it safe:

1. **Normalise before insert.** The phone must be stored in E.164 exactly as validated; the email must
   be lower-cased by the application before insert.
2. **Do not leak more than necessary.** The response names the field, never the existing account, its
   status or its creation date. That is the minimum needed for the user to fix the input.

**A real gap this exposes:** `email varchar(254) UNIQUE` is case-sensitive, so `Jean@exemple.bf` and
`jean@exemple.bf` are two different rows today. Two ways to close it:

- (a) application-side lower-casing only — works until something writes directly to the table;
- (b) `CREATE UNIQUE INDEX uq_users_email_lower ON users (lower(email))` — enforced by the database.

**I recommend (b), which requires artifact v1.1.** It is one index and it removes a whole class of
duplicate accounts. Choosing (a) is acceptable only if you accept that the rule lives in one place of
the application.

## R3 — Must the email be verified before the account becomes active?

| Option | Cost | Consequence |
|---|---|---|
| **A. Account `ACTIVE` at creation; email verification recorded in `email_verified_at`** (recommended) | none | no new state, no blocked users, and the column already exists for later gating |
| B. Activation gated on email verification | schema v1.1 (a new `user_status` value, e.g. `PENDING_VERIFICATION`) | every user sits in a non-active state until an email round-trip completes; providers cannot start selling until then |
| C. Verification mandatory only for providers | v1.1 + provider flow | mixes authentication and business onboarding; belongs to PROV-004, not AUTH-001 |

**DECIDED 2026-11-12: option B — activation is gated on email verification.**

How it is represented (engineering choice, two viable shapes):

| Shape | Schema impact | Why / why not |
|---|---|---|
| **(b) Gate on `email_verified_at IS NULL`** (recommended) | **none** — the column already exists | the status enum keeps its lifecycle meaning (ACTIVE / SUSPENDED / BANNED) and verification stays a separate, dated signal. Every protected use case refuses an unverified account exactly as it refuses a non-ACTIVE one |
| (a) New `user_status` value `PENDING_VERIFICATION` | artifact **v1.1** | one field to read, but the enum then mixes lifecycle and verification: a SUSPENDED user who never verified has two competing states |

Recommended (b), for the same reason as Q-014: one concern per field. A boolean or a second status
column would duplicate `email_verified_at`, and duplicated state drifts.

Consequences to implement with the slice:

1. Keycloak carries the verification round-trip (email action); the backend never mints tokens itself.
2. The backend sets `email_verified_at` when the verification completes, and refuses business APIs
   while it is null — with a distinct error (`403` and a stable code) so the client can prompt, not a
   generic access denial.
3. Login still succeeds; the account is simply not usable for business actions. That keeps the mental
   model equal to SUSPENDED: authentication says who you are, `users` says what you may do.
4. What a user can still reach while unverified must be listed explicitly (read own profile, request
   a resend) — everything else refuses.

No schema change is required for the decision itself; the required v1.1 (if any) comes from R5.

## R4 — Re-registration after an account is deleted

`users.deleted_at` is a soft delete, and both unique constraints ignore it: as things stand, a
deleted account keeps its phone number reserved and the same person cannot register again.

| Option | Behaviour | Trade-off |
|---|---|---|
| **A. Keep the number reserved; reactivation through support** (recommended for v1) | re-registration fails with `409`; support restores the existing row (`deleted_at = NULL`) after identity checks | strongest anti-abuse stance for an escrow product: a phone number cannot be recycled to farm trust, reviews or escrow history. Costs support time |
| B. Free the number on deletion (partial unique index `WHERE deleted_at IS NULL`) | new registration with the same number succeeds and creates a second row | cheapest technically, weakest commercially: the same number can return with a clean history after a dispute |
| C. Anonymise on deletion, keep a salted `phone_hash` for dedupe | personal data is erased, yet the number cannot be reused to create a fresh account | best long-term answer, but needs schema v1.1 (`phone_hash`) and lands with Q-004 (retention policy) |

**DECIDED 2026-11-12: option A for v1, C as the target once Q-004 is decided.** Recycling a phone
number is the cheapest way to launder trust in a marketplace that holds money in escrow: the same
number comes back with no dispute history while the old row keeps the financial trail. Support-led
reactivation is affordable at MVP volumes and needs no schema change. Option B is rejected for that
reason, not for effort. Option C is where this must land once the regulatory answer (Q-004) exists.
**Q-004 was decided on 2026-12-26**: option A stays for v1, and option C (anonymisation with a
salted `phone_hash`) is the target once the Burkina Faso legal note confirms it
(`docs/04-data/q-004-regulatory-privacy-decision.md`).

Operational consequence: support needs a documented reactivation procedure (identity check, then
`deleted_at = NULL`). It is administrative work, not an endpoint, until Q-012 fixes the admin matrix.

## R5 — derived from R1 + R3: email becomes mandatory

**The two accepted answers contradict each other, and this must be settled before the migration.**

R1 says the phone is the mandatory identifier and the email is optional. R3 says the account is only
activated once the email is verified. Together: a user who registers with a phone and no email can
never be activated — the account exists but no business action is ever allowed. That is not a
workable product, so one of the three answers has to move:

| Option | Change | Consequence |
|---|---|---|
| **A. Email becomes mandatory at registration** (recommended if gating stays) | schema **v1.1**: `users.email` becomes `NOT NULL` (and `lower(email)` unique) | activation always reachable; the phone remains the money anchor and the email becomes the activation channel. Users without an email cannot register |
| B. Keep email optional, gate activation on it only when provided | none | accounts without email are active immediately, so gating applies to a subset — the rule becomes hard to explain and easy to bypass by omitting the email |
| C. Revert R3: account `ACTIVE` at creation, verification recorded only | none | returns to R3 option A; no contradiction, but no activation gate either |

**DECIDED 2026-11-12: option A — email is mandatory at registration.** A gate that can be skipped by
leaving a field empty is not a gate. It costs one line in the artifact (`email NOT NULL`) plus the
unique index on `lower(email)` from R2, both landing in the same **v1.1**. Registration requires phone
**and** email, which matches how the activation flow actually works.

## Decision text to approve

> **AUTH-001/D1.** A phone number is mandatory at registration. *(ACCEPTED 2026-11-12.)*
> **AUTH-001/D2.** A duplicate phone or email is rejected with `409 CONFLICT` (field-level error, no
> account leak, no merging). Emails are case-insensitively unique, enforced in the database via a
> unique index on `lower(email)`. *(ACCEPTED 2026-11-12; artifact v1.1.)*
> **AUTH-001/D3.** Account activation is gated on email verification, represented by
> `email_verified_at` (no new status value); unverified accounts may read their own profile and
> request a resend, and are refused elsewhere with a distinct 403. *(ACCEPTED 2026-11-12.)*
> **AUTH-001/D4.** A deleted account keeps its phone number reserved; returning users are restored
> through support. Anonymisation with a retained `phone_hash` is deferred to the Q-004 decision.
> *(ACCEPTED 2026-11-12.)*
> **AUTH-001/D5.** Email is mandatory at registration (`users.email NOT NULL`). *(ACCEPTED
> 2026-11-12; artifact v1.1.)*

Once accepted, the story moves to `APPROVED`, the acceptance criteria below replace the generic ones,
and the identity slice can be implemented end to end.

## Acceptance criteria that would replace the generic ones

```text
- [ ] AUTH-001-T01  registration without a phone number is rejected with 400 VALIDATION_FAILED
- [ ] AUTH-001-T02  a phone already used is rejected with 409 and a field error, no row created
- [ ] AUTH-001-T03  an email already used (any case) is rejected with 409, no row created
- [ ] AUTH-001-T04  a successful registration creates the Keycloak user and the local row with
                    idp_subject = token sub, status ACTIVE, email_verified_at NULL, email lower-cased
- [ ] AUTH-001-T04b an unverified account is refused on business endpoints with 403 and the stable
                    verification code, while reading its own profile still works
- [ ] AUTH-001-T05  if the local insert fails, the Keycloak user is deleted (compensation), so no
                    orphan identity remains
- [ ] AUTH-001-T06  no password, token or full phone number appears in logs or error responses
```

## Not covered here (still open)

Rate limiting of the registration endpoint (no policy yet), SMS/OTP delivery (provider not chosen,
Q-001), and the exact validation rules of the phone format beyond E.164. These do not block the slice;
they refine it.
