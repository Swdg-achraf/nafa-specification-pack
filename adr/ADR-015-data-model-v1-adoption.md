# ADR-015 — Data Model V1 adoption (PostgreSQL Schema V1)

## Status
APPROVED — 2026-11-12, by owner acceptance of decision **D-013**.

## Context
TASK-BE-004 shipped the PostgreSQL/Flyway foundation and deliberately created no domain table,
because `docs/00-project/source-of-truth.md` ranks an approved data model at precedence 2 and forbids
inventing a replacement schema. The pack contained only conceptual material (entity names,
conceptual relationships, modelling rules), while every module needs concrete tables. The resulting
blocker was tracked as **Q-013**, then turned into a decision brief with four options and eight
required amendments (`docs/04-data/q-013-data-model-v1-decision.md`).

## Decision
`nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql` — **36 tables, 13 enum types, 17 triggers,
102 indexes**, amendments A1–A8 applied — is the governing **Data Model V1 / PostgreSQL Schema V1**
for NAFA, version **1.0**, dated 2026-11-12. It is the artifact precedence 2 refers to.

Rules attached:

1. **One slice at a time.** Migrations derive from the artifact but are written per approved slice,
   starting with `V003` (identity). No migration contains the whole schema.
2. **Immutable once applied.** Migrations already applied in a shared environment are never edited;
   the schema evolves by new migrations.
3. **Change needs a decision.** Modifying the artifact requires a new recorded decision and a version
   bump (`v1.1`), recorded in a new ADR or an addendum here.
4. **No table outside it.** A module may not create a table the artifact does not describe.
5. **Physical schema is `nafa`.** This supersedes the single-`public`-schema baseline recorded by
   `V001` (amendment A6). Flyway (`schemas`, `default-schema`, `create-schemas`) and Hibernate
   (`default_schema`) point at the same schema so bookkeeping and objects stay together.
6. **The database does not hold authentication state.** Identity split per Q-014: Keycloak owns
   credentials, sessions, MFA and realm roles; PostgreSQL owns `users.id`, `idp_subject`, `status`,
   contact copies and KYC evidence. `entities.md` entries `UserIdentity`, `Session` and `Role` are
   out of scope by decision.
7. **State vocabularies live in the enums.** `docs/03-domain/state-machines.md` mirrors them
   (amendment A4); the document may not introduce a state the enums do not accept.

## Consequences
- The identity slice is migratable; the other slices follow their own approvals.
- Product questions that the schema deliberately leaves open stay open and are visible in the types:
  commission (Q-007, nullable snapshot columns), trust weights (Q-005, plain text/numeric fields),
  KYC level (Q-003), dispute retention (Q-006), messaging (Q-010, no tables yet), admin roles (Q-012).
- The schema is a document first: it is verified by applying it to a disposable database, not by
  running it as a migration.
- Any future divergence between artifact and migrations is a recorded defect, not an accepted state.

## Addendum — v1.1 (2026-11-12)

AUTH-001 decided that activation is gated on a verified email, and that email uniqueness must be
case-insensitive. Consequences, recorded here per rule 3:

| Change | Reason |
|---|---|
| `users.email` becomes `NOT NULL` | a gate that can be bypassed by omitting the field is not a gate (AUTH-001 D5) |
| `CREATE UNIQUE INDEX uq_users_email_lower ON users (lower(email))` replaces the case-sensitive column uniqueness | `Jean@x.bf` and `jean@x.bf` are one identity (AUTH-001 D2) |

No other table, column, constraint or state vocabulary changed. The activation rule itself needs no
schema change: it is `email_verified_at IS NULL`, which already existed.

## Reversal
Replacing the governing artifact, or moving tables back to `public`, requires a new approved ADR.
