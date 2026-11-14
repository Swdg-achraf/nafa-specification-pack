# Q-013 — Decision brief: which artifact governs module tables?

**Status:** DECISION REQUESTED — 2026-11-11. Owner decision required; nothing in here is approved.
**Blocks:** TASK-BE-004 domain tables (everything after `V001`), and every module migration that follows.
**Decision owner:** product owner (with the technical lead for the schema-shape checklist).
**Related:** `OPEN_QUESTIONS.md` Q-013/Q-014, `docs/00-project/source-of-truth.md`, `docs/04-data/*`, TASK-BE-004.

## 1. Why this is a blocker, not a technical detail

TASK-BE-004 shipped the PostgreSQL/Flyway foundation and deliberately created **no domain table**.
Three approved rules make that the only compliant outcome until an artifact is named:

1. `docs/00-project/source-of-truth.md` ranks "approved data model/schema artifacts and invariants
   for data structure" at precedence 2 — above ADRs, contracts and code — and its *Agent rule*
   states this pack "does not authorize inventing a replacement schema".
2. `docs/04-data/migrations.md` says schema names and entities "must follow the approved Data Model
   V1 artifacts when supplied", and that its `V00x__…` examples illustrate "naming only".
3. `docs/03-domain/domain-model.md` closes with "Exact attributes and cardinalities are to be
   finalized in the data specification before implementation of dependent features."

So the open point is not "what should a user table look like" — it is **which document is
authoritative** for that answer, and whether it exists at all.

## 2. What the repository actually contains today

| Artifact | What it gives | What it does not give |
|---|---|---|
| `docs/04-data/entities.md` | entity names per module (UserIdentity, Booking, Escrow, TrustScore, …) | no attributes, no types, no keys |
| `docs/04-data/relationships.md` | conceptual links ("a ServiceRequest may become a Booking") | no cardinalities, no nullability, no FK/delete behavior |
| `docs/03-domain/domain-model.md` | the same concept list, explicitly incomplete | attributes and cardinalities deferred |
| `docs/04-data/database.md` | modeling rules (explicit PK/FK, no float for money, currency alongside amounts, UTC instants, explicit status columns, optimistic locking, index from query patterns) | any table, column or constraint |
| `docs/03-domain/state-machines.md` | Payment and Dispute state baselines | final state names ("may require final approval"), guards, per-state columns |
| `docs/04-data/migrations.md` | Flyway naming/location rules, single schema for MVP | the schema itself |
| `docs/01-product/business-rules.md` | invariants to protect (server-side validation, idempotency, auditability) | fields that carry them |
| `requirements/stories/*.md` | all stories are `DRAFT` with generic criteria ("invalid input is rejected") | field-level acceptance criteria |

**Conclusion:** no artifact in this pack lists tables, columns, types, constraints or indexes. The
external "Data Model V1 / PostgreSQL Schema V1" the task file assumed is absent from the repository,
and nothing here is approved to take its place.

## 3. What "Data Model V1" must contain to be governing

An artifact only unblocks migrations when, for every table, it states:

- table name and owning module (single `public` schema unless stated otherwise);
- columns with SQL type, nullability and default;
- primary key, foreign keys with delete behavior, and unique constraints;
- check constraints for invariants that must survive concurrency;
- controlled status columns **and** the allowed values with their source (state machine reference);
- monetary columns as exact numerics with explicit scale **plus** the currency column;
- instants as `timestamptz` (UTC at rest);
- indexes justified by a documented query pattern;
- migration ordering and the module prefix used in migration descriptions;
- a version, a date, and the `APPROVED` status from `source-of-truth.md`;
- **explicit `TBD` markers** wherever the pack does not yet constrain the answer, instead of guesses.

The last point is what makes an in-pack artifact safe: an unresolved business detail stays `TBD`
and blocks only its own column, rather than silently becoming a product decision.

## 4. Options

| # | Option | Cost | Consequence |
|---|---|---|---|
| **A** | Owner supplies the existing external Data Model V1 / PostgreSQL Schema V1; it is committed under `docs/04-data/` and referenced from `source-of-truth.md`. | Lowest engineering cost; needs the artifact to exist. | Migrations become a transcription exercise. Fidelity to approved product intent is highest. |
| **B** | The pack authors a **Data Model V1 v1.0** from the approved rules above, module by module, and the owner approves it (whole or per slice) before its tables are migrated. | Authoring + review effort; requires an approval round per slice. | Unblocks delivery incrementally; every field traces to an approved rule or is marked `TBD`; needs one ADR recording that this pack's artifact is the governing schema. |
| **C** | No global model: each story creates its tables as it is implemented. | Cheapest start. | Contradicts precedence 2 and `migrations.md`; produces cross-module drift, duplicated money/status conventions and unpickable FKs; would require amending an approved rule instead of satisfying it. |
| **D** | Freeze all schema work until Q-001…Q-012 are decided. | None now. | Blocks 13 of 15 modules on questions that are mostly *provider/regulatory*, not schema-shape. Rejected. |

## 5. Recommendation

**A if the external artifact exists — otherwise B**, and in both cases the first approval slice is
**Identity + Users + Audit**, because:

- it is the only slice the current baseline already constrains (AUTH-001/002 are the first stories,
  PROV-001 follows, and auditability is required by `business-rules.md` and the security rules);
- no payment, escrow, trust-formula or regulatory question gates it;
- everything after it (catalog, booking, payment, escrow, trust, disputes, messaging) depends on
  decisions listed in §6, but none of them depends on Identity being finished first.

Option B is what keeps the pipeline honest: the migration for a slice is written **after** that
slice's model is approved, never while it is still a proposal.

### Sub-decision attached to Q-013 (recorded as Q-014)

A Data Model V1 cannot be approved for Identity without settling **where identity data lives**:
credentials, sessions and MFA are owned by Keycloak (ADR-005), while business identity (display
name, contact, verification state, roles reference) is PostgreSQL. Which attributes are duplicated
locally, and whether a local `Session` table is needed at all, is a real decision, not a formatting
choice. It is listed in `OPEN_QUESTIONS.md` as **Q-014** rather than guessed here.

## 6. Gating matrix — what can be specified now

| Module | Entities (`entities.md`) | Gated by | Specifiable today? |
|---|---|---|---|
| Identity | UserIdentity, Session, Role | Q-013 (+ Q-014) | yes, once Q-014 is answered |
| Users | User, Address, Preference | — | yes (field list mostly `TBD`) |
| Providers | Provider, Skill, Certification, Availability | Q-003 (KYC level), Q-012 (admin permissions) | yes, verification fields `TBD` |
| Catalog | Category, Service, PricingRule | Q-007 (commission model) | yes, pricing/commission `TBD` |
| Search & Geo | — (queries only) | Q-011 (PostGIS adequacy) | yes; no new tables until proven |
| Requests / Booking | ServiceRequest, Booking, StatusHistory | `state-machines.md` names not final | yes, states as `TBD` |
| Payment | Payment, Transaction, ProviderCallback | Q-001, Q-002, Q-007 | shape yes, money/provider fields `TBD` |
| Escrow | Escrow, EscrowEvent, Release, Refund | Q-002 (legal escrow mechanism) | event log yes, settlement fields `TBD` |
| Trust | TrustScore, TrustEvent, TrustRule, Badge | Q-005 (thresholds/formula) | events yes, scoring `TBD` |
| Reviews | Review, ReviewModeration | — | yes |
| Disputes | Dispute, Evidence, Decision | Q-006 (retention, authority matrix, SLA) | case table yes, evidence retention `TBD` |
| Messaging | Conversation, Message, Attachment | Q-010 (MVP scope) | no — defer until scope is decided |
| Notifications | — (not yet specified) | not specified at all | no |
| Administration | — (roles/permissions only) | Q-012 | no |
| Audit | AuditLog, SecurityEvent | — | yes |

Publishing this matrix is the point of the brief: **seven modules can be modeled now** without
inventing a single product rule, and the remaining ones stay blocked on named questions rather than
on an unnamed document.

## 7. What "decided" looks like

Q-013 moves from `OPEN` to `DECIDED` only when all of the following hold:

1. One artifact is named, committed in the repository and marked `APPROVED` with a version and a
   date (option A: the supplied model; option B: the authored `docs/04-data/data-model-v1*.md`).
2. It satisfies the checklist of §3 for at least one slice, or states `TBD` per unresolved item.
3. `docs/00-project/source-of-truth.md` (or the artifact itself) states explicitly that it is the
   governing schema, so precedence 2 has a referent.
4. If the artifact originates in this pack, an ADR records that fact — the schema is then a
   recorded decision, not an implementation habit.
5. Q-014 is answered for the Identity slice.

Then TASK-BE-004's remaining scope becomes a normal implementation task: versioned migrations
(`V002__identity_…`) written from the approved lists, `hibernate.ddl-auto: validate` kept,
`MigrationIntegrationTest` extended, and no table created ahead of its approved slice.

## 8. Consequences of staying undecided

- Backend delivery stops at the platform baseline: no module can persist anything, so API work
  degenerates into in-memory placeholders or documented `501`s.
- The `V001` baseline stays the only migration, and the Flyway stream starts to age — a later
  decision has to rebuild ordering anyway.
- Related work that *is* unblocked (CI, observability, deployment scaffolding, contract refinement
  in `contracts/openapi.yaml`) remains available and should not wait on Q-013.

## 9. Decision D-013 — ACCEPTED 2026-11-12

> **D-013.** The artifact `nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql` — as committed,
> **36 tables, 13 enum types, 17 triggers and 102 indexes**, with amendments **A1–A8 already
> applied** — is adopted as the governing **Data Model V1 / PostgreSQL Schema V1** for NAFA, and
> becomes `APPROVED` v1.0 on the date the owner accepts this text. It is the artifact that
> precedence 2 of `docs/00-project/source-of-truth.md` refers to; module migrations are derived
> from it, and no table outside it may be created without a new recorded decision. Changes to it
> after acceptance require a new decision and a version bump, never a silent edit.

What acceptance does and does not mean:

- It commits the schema **shape**: tables, columns, keys, constraints, state vocabularies, triggers
  and indexes. It does **not** decide any still-open product question: the commission rate and
  collection moment (Q-007), trust weights and thresholds (Q-005), KYC level (Q-003), dispute
  retention and authority matrix (Q-006), messaging scope (Q-010), admin role matrix (Q-012).
  Those columns exist and stay `TBD` or nullable until their decision lands.
- It does **not** authorise a big-bang migration: the artifact is migrated one approved slice at a
  time (`V003` identity first), never as one migration containing 36 tables.
- It does **not** replace story approval: acceptance criteria still gate behaviour (see AUTH-001).

### 9.1 What the artifact already settles

Recorded here because it is easy to lose in the gap list: exact money columns (`numeric(14,2)` with
an explicit currency per row), `timestamptz` everywhere, idempotency keys unique on `payments` and
`financial_operations`, one successful payment per booking, one active dispute per booking, one
active offer per provider/request, an append-only financial ledger with `D`/`C` direction, an
outbox table with a pending-only index, `FOR UPDATE` guidance in the trailing notes, denial-of-
row-update triggers on ledger/audit/criteria/evidence/analysis/decision/domain events, and
consistency triggers that pin a booking to an accepted offer version, a payment to the booking's
client and amount, an escrow to the booking's currency and ceiling, and a review to a completed
booking.

### 9.2 Amendments required before migration

| # | Gap | Evidence in current pack | Blocking |
|---|---|---|---|
| **A1** | **No link between a `users` row and the OIDC subject.** The schema has no `idp_subject`/`external_identity`; grep finds zero occurrences of `subject`/`keycloak`. Yet `SessionDiagnosticsController` returns a Keycloak `sub`, which therefore matches no row. Also `users.password_hash` implies local credentials that ADR-005 gives to Keycloak. | ADR-005, Q-014, AUTH-001/002 | yes — AUTH cannot resolve a caller |
| **A2** | **No trust history.** Only `trust_profiles` (current score, `components jsonb`, `algorithm_version`). TRUST-001 requires events with a source, traceable and auditable; TRUST-003 requires a versioned score. A jsonb blob cannot be audited event by event. Add `trust_events` (append-only) and a `trust_score_history` (or make the profile a derived projection). | TRUST-001, TRUST-003, `entities.md` (TrustEvent, TrustRule, Badge) | yes (Trust slice) |
| **A3** | **No commission anywhere.** Zero occurrences of `commission`/`fee`; `financial_operation_type` has `PROVIDER_PAYOUT` and `ADJUSTMENT` but no rate, no net amount, no platform account. Either reserve ledger `account_code` values plus a rate snapshot on the accepted offer/booking, or add explicit `commission_rate`/`commission_amount` columns. | Q-007 | yes for payout; mark `TBD`, do not implement payouts |
| **A4** | **Enum vocabularies contradict the approved state machines.** Payment: `state-machines.md` says CREATED→PENDING→PROCESSING→SUCCESS→ESCROWED→RELEASED; the file says `INITIATED/PROCESSING/SUCCEEDED/FAILED/EXPIRED` and moved escrow/release into `escrow_status`. Booking: the file invents 13 states (`PENDING_PAYMENT`, `SCHEDULED`, `AWAITING_CLIENT_CONFIRMATION`, `AUTO_COMPLETED`, `PROVIDER_NO_SHOW`…) that no approved document defines. Dispute: the file adds `ANALYSIS`, `DECISION_PENDING`, `AUTO_RESOLVED`, `HUMAN_REVIEW`, `ESCALATED`, `CLOSED` beyond the documented baseline. Choose one vocabulary and amend `state-machines.md` accordingly — neither side may be silently overridden. | `docs/03-domain/state-machines.md`, PAY-001, DISP-001 | yes (approval, not engineering) |
| **A5** | **Two business constants are hardcoded as `CHECK` constraints:** `service_requests.expires_at = submitted_at + interval '14 days'`, and `service_executions.no_show_wait_minutes >= 60`. Both are product rules, not structure. Approve them, or replace them with a validated value supplied by the application. | no approved document states 14 days or 60 minutes | yes (approval) |
| **A6** | **Physical schema conflict.** The file creates `CREATE SCHEMA nafa` and sets `search_path`; V001 established the single-`public`-schema decision (`COMMENT ON SCHEMA public`). Pick one, then align Flyway `schemas`, `hibernate.default_schema` and migration naming. | `V001__…`, `docs/04-data/migrations.md` | yes |
| **A7** | **Missing tables, each traced to a document:** `booking_status_history` (`entities.md` StatusHistory), address/preference (USER-002/003), `pricing_rule` (CAT-003), `provider_certifications` (PROV-002 — currently folded into `verification_type varchar`), `security_event` (Audit), conversations/messages/attachments (Q-010: deferred by scope decision, so explicitly out). Reviews exist, but provider replies and moderation history do not; decide whether inline `moderation_reason` is enough. | `entities.md`, backlog | no for A1–A6 slices; yes for those modules |
| **A8** | **Indexes for the real access patterns.** Only `financial_ledger_entries`, `financial_operations`, `domain_events`, `outbox_events` and `audit_logs` carry plain indexes. Add at minimum `service_requests(client_id, created_at)`, `bookings(client_id, status)`, `bookings(provider_id, status)`, `provider_offers(request_id, status)`, `payments(booking_id)`, `reviews(target_provider_id, published_at)`, `dispute_evidence(dispute_id)`, `provider_availability(provider_id, starts_at)`, `audit_logs(actor_id)`. | `database.md` ("indexes from documented query patterns") | no, but same slice |

### 9.3 How the artifact is promoted on approval

1. `db/schema/README.md` is updated from `CANDIDATE` to `APPROVED v1.0` with the acceptance date.
2. ADR-015 records the adoption (the schema becomes a recorded decision, per §7.4).
3. Q-013 moves to `DECIDED`, Q-014 is answered for the Identity slice (A1).
4. `docs/00-project/source-of-truth.md` names the artifact path explicitly.
5. Migrations are authored slice by slice (`V002__identity_…`), starting with Identity + Users +
   Audit, and each one extends `MigrationIntegrationTest`.

Status of those five steps (2026-11-12): steps 1–4 are recorded — the artifact header and its
`README.md` carry `APPROVED v1.0`, **ADR-015** records the adoption, Q-013 is `DECIDED`, Q-014 is
answered, and `docs/00-project/source-of-truth.md` names the artifact path. Step 5 begins with
`V003__identity_create_users.sql`, once AUTH-001 is approved (see its own decision brief).

### 9.4 Resolutions — 2026-11-12 (owner decisions)

| Amendment | Outcome | Applied where |
|---|---|---|
| **A4** states | **DECIDED — SQL vocabulary is the reference.** The doc is amended, not the enums. | `docs/03-domain/state-machines.md` rewritten: request, offer, booking, payment, escrow, dispute and financial-operation vocabularies now come from the enums; escrow/release moved out of payment; `dispute_outcome` kept separate from `dispute_status`. |
| **A5** constants | **DECIDED — 14 days and 60 minutes are product rules.** | `docs/01-product/business-rules.md` § “Confirmed constants (2026-11-12)”. |
| **A1** identity link | **DECIDED + APPLIED.** `users.idp_subject varchar(64) NOT NULL UNIQUE`; `password_hash` **removed**. | Artifact (users + `COMMENT ON COLUMN`). |
| **A6** schema | **DECIDED + APPLIED.** The `nafa` schema is kept; `SET search_path` becomes `SET LOCAL`; `pgcrypto` dropped. | Artifact header + first statements. |
| **A3** commission | **RECOMMENDED — see 9.5**, applied to the artifact as nullable snapshot columns; the rate value and collection moment stay in Q-007. | Artifact (`bookings`, `financial_operations` notes, `trg_booking_terms_immutable`). |
| **A7** missing tables | **DECIDED + APPLIED.** Added `user_addresses`, `user_preferences`, `provider_certifications`, `pricing_rules`, `booking_status_history`, `security_events`, following the existing style (uuid PKs, `timestamptz`, enum reuse, partial unique index for the primary address, append-only triggers on history and security events). Messaging stays out by scope (Q-010); the `pricing_rules.unit` and `security_events.severity` vocabularies stay plain text rather than inventing enums. | Artifact: 34 tables, 14 triggers. |
| **A2** trust history | **DECIDED + APPLIED.** `trust_events` (append-only facts, one per source/type via partial unique index) and `trust_score_history` (versioned snapshots, unique per provider/version) added; `trust_profiles` becomes a projection with `current_version` + deferred composite FK to the snapshot, guarded by `trg_trust_profiles_audited`. Verified on PostgreSQL 16.15: a score change without a snapshot is rejected, an unexplained drift on the same version is rejected, duplicated events violate the unique index, and UPDATE/DELETE on both tables raise the append-only error. The rule vocabulary and weights stay plain text/numeric (`TRUST-002`, Q-005). | Artifact: 36 tables, 17 triggers. |
| **A8** indexes | **DECIDED + APPLIED.** 18 indexes, each tied to a documented read path (client/provider dashboards, matching queue, lifecycle sweeps, payment retry/expiry, escrow and financial-operation queues, provider search and availability, published reviews, dispute evidence, audit by actor). Partial indexes wherever a query only reads one slice. Verified on PostgreSQL 16.15: 102 indexes total in `nafa`, all 18 present. | Artifact: 36 tables, 17 triggers, 102 indexes. |

### 9.5 A3 — commission: recommendation and rationale

**Recommended representation: a nullable commission snapshot on `bookings`, with the ledger as the
accounting record.** Columns are `commission_rate` (0–1), `commission_amount`, and
`provider_payout_amount`, constrained by `commission_amount + provider_payout_amount = agreed_amount`
and by `trg_booking_terms_immutable`, which allows the NULL→value transition once (the Q-007
backfill) and rejects any later change.

Why this and not the alternatives:

1. **Ledger-only is not auditable enough for the customer relationship.** The ledger is the
   accounting truth, but the *rate agreed with the client* would exist only inside
   `financial_operations.metadata` jsonb or as derived postings. “What commission applied to this
   booking, and at which rate?” must be answerable with one `SELECT` on the commercial snapshot,
   not by reassembling postings. Disputes (Q-006) will ask exactly that question.
2. **A `commission_rules` table is premature.** Its shape depends on the answer to Q-007 (flat
   rate? per category? per provider tier?) and overlaps CAT-003 pricing rules, which do not exist
   yet. Reserving a table now would force a schema rewrite as soon as the model is real.
3. **Snapshotted on `bookings`, not on `provider_offers`.** The booking is the commercial snapshot
   the payment is checked against (the existing payment trigger already pins amount and currency to
   `bookings`). Copying the rate onto offers as well would create a second place to keep consistent
   with no owner. If the product later needs to display the provider's net *before* acceptance, that
   is a read-time projection of the current rule, not a stored column.
4. **NULL means “unknown”, not “zero”.** Defaulting to 0 would silently pay providers 100 % while
   looking configured. Payout code must fail closed on NULL, and the CHECK requires both figures or
   neither, so a half-configured booking cannot be paid.
5. **Rounding stays in the application.** XOF has no minor unit, other currencies do; the database
   only reconciles `commission_amount + provider_payout_amount = agreed_amount`, which is
   currency-agnostic. The application rounds per currency minor unit before writing.
6. **The ledger still records the money.** Reserved `account_code` values
   (`NAFA_COMMISSION_REVENUE` credit, provider payable for the payout leg) and
   `reason_code = 'COMMISSION'` keep revenue reportable without parsing metadata.

Left open by Q-007, deliberately not guessed here: the rate source (global, category or provider
specific), the collection moment (at payment vs at release), and what happens to the commission on a
partial refund. Each is a product decision; the schema can hold any of those answers without change.

### 9.6 Required configuration for A6 (not yet in `application.yml`)

Once the first slice is migrated, these must be set together or the schema is invisible to the
application: Flyway `schemas=nafa` + `default-schema=nafa` (+ `create-schemas` for the very first
run), and Hibernate `spring.jpa.properties.hibernate.default_schema=nafa`. `V001` stays untouched as
history; the schema is created by the new `V002` migration.

### 9.7 Verification performed on the amended artifact

Applied to a disposable PostgreSQL 16.15 database in the Compose instance: `psql -v ON_ERROR_STOP=1`
completed with **no error**, creating **28 tables all inside `nafa`** (none leaked to `public`),
**12 triggers**, `users.idp_subject` present and `NOT NULL`, `password_hash` gone, and
`commission_rate`, `commission_amount`, `provider_payout_amount` present on `bookings`. The scratch
database was dropped afterwards.

## 10. Q-014 — identity data split: recommendation

A1 (the `idp_subject` column) fixes the *link*; Q-014 fixes *ownership*. Recommended split, in one
sentence: **Keycloak owns authentication state; PostgreSQL owns business identity.**

| Concern | Owner | Why |
|---|---|---|
| Password hash, password policy, brute-force lockout | Keycloak | a hardened auth server already does this; duplicating it is the classic drift |
| Sessions, refresh tokens, SSO cookies | Keycloak | one revocation source. No local session table |
| MFA (TOTP, WebAuthn), account recovery | Keycloak | AUTH-005 |
| Realm roles `NAFA_*` | Keycloak | already the only role source (`NafaRealmRoles`, `NafaJwtAuthoritiesConverter`) |
| Internal user id (`uuid`) | PostgreSQL `users.id` | stable FK target for every module; must not be the IdP subject, which can change with realm or provider |
| Token subject | PostgreSQL `users.idp_subject` (unique) | the join key, taken from the validated `sub` claim only |
| Business lifecycle `status` (ACTIVE / SUSPENDED / BANNED) | PostgreSQL | must be enforceable per request even when the IdP account is healthy; BANNED retains financial history, which Keycloak cannot express |
| Phone and email | Keycloak is authoritative; PostgreSQL keeps a **copy** | needed for joins, provider search and notification routing |
| KYC / verification evidence | PostgreSQL (`provider_verifications`) | it is business evidence, not authentication |
| Addresses, preferences | PostgreSQL | product data (USER-002/003) |

### 10.1 Rules that keep the split from drifting

1. **No credential column** in PostgreSQL — enforced by A1 (`password_hash` removed), not by
   convention.
2. **No local session table.** `entities.md` lists `Session` and `Role`; both are deliberately not
   migrated, and that deviation is recorded here rather than discovered later. If an
   active-devices screen is ever needed, it is a projection of Keycloak's admin API, not a table.
3. **Single role source.** Authorization reads `realm_access.roles`; no local roles or permission
   list until Q-012 decides otherwise.
4. **Contact copies are write-through.** `email`/`phone` are refreshed from validated claims when
   they differ, and are **not editable through our API** — editing them is a Keycloak flow. This is
   what prevents two divergent addresses for the same person.
5. **`users.status` is checked on every protected use case**, not only at login: a SUSPENDED user
   holding a still-valid token must be refused server-side (403), because the IdP knows nothing of
   suspensions.
6. **Fail closed on an unknown subject.** A valid token whose `sub` has no local row yields 401/403.
   It must never silently create a user — otherwise any token issued for any client becomes an
   account.

### 10.2 Account creation order (the half A1 does not answer)

**Keycloak first, then the local row, in one request, with compensation**: create the IdP user, insert
`users` with `idp_subject`, and delete the IdP user if the insert fails. `idp_subject NOT NULL` forces
this order; the reverse leaves orphan rows with no subject. Just-in-time provisioning on first token
is rejected because registration is an explicit product action with validation and duplicate checks
(AUTH-001), not a side effect of any successful authentication.

### 10.3 What this recommendation does *not* decide

Still product decisions, not to be invented: whether a phone number is mandatory at registration,
whether email verification is required before ACTIVE, what SUSPENDED does to in-flight bookings, and
which KYC level applies (Q-003).

### 10.4 Artifact impact

None beyond A1. The recommendation explicitly **rejects** migrating three entities listed in
`entities.md` — `UserIdentity`, `Session`, `Role` — because Keycloak already owns them; the
`users` table plus `idp_subject` is the whole local identity surface.

### 10.5 Decision taken — 2026-11-12

Q-014 is **DECIDED**: the split in §10 is approved as written. What that unlocks, concretely:

| Unblocked now | Still blocked |
|---|---|
| `users` as the first migratable table (`id`, `idp_subject`, `status`, contact copies) | registration validation rules — AUTH-001 is still `DRAFT` (duplicate policy, phone mandatory, email verification) |
| JWT → local row resolution: a port `findBySubject(sub)` in the Identity module, and the fail-closed 401/403 for an unknown `sub` | KYC level and verification evidence flow (Q-003) |
| Suspension enforcement: `status <> ACTIVE` refused on every protected use case, independent of token validity | admin role matrix and approval permissions (Q-012) |
| Keycloak-first account creation with compensation, as the shape of the registration use case | MFA policy and enrolment (AUTH-005) |

Sequence for the slice: `V002__platform_create_nafa_schema.sql` (schema only, plus the
`application.yml` switch of §11.1), then `V003__identity_create_users.sql` with the two Testcontainers
tests moved in the same commit. Nothing else from the artifact is migrated in that slice.

Three entities of `entities.md` are now formally out of scope by decision, not by omission:
`UserIdentity`, `Session` and `Role` — Keycloak owns them (§10.4).

## 11. Drift check — amended schema vs current backend, Flyway and Hibernate

Measured on the running local database and read from the committed configuration
(`apps/backend/src/main/resources/application.yml`, `V001`, the two Testcontainers tests).

| Area | Today | Once `V002` lands | Verdict |
|---|---|---|---|
| Flyway bookkeeping | `public.flyway_schema_history`, `current_schema() = public`, `search_path = "$user", public`; `public` is the only application schema | history stays in `public` while tables land in `nafa` — bookkeeping detached from the objects it describes | **drift** |
| Hibernate validation | `ddl-auto: validate`, no `@Entity` yet, so validation trivially passes | first entity would be checked against `public` and fail with `missing table [users]` | **latent drift** |
| `MigrationIntegrationTest` | configures Flyway with datasource and locations only, so the default schema is the connection's (`public`) | migrations create objects in `nafa` while history stays in `public`; `migrationsExecuted == 1` still holds, so the test would pass *while* the split happens | **silent gap** |
| `NafaApplicationTests` | queries unqualified `flyway_schema_history`, resolved in `public` | with the recommended config the table moves to `nafa` and the query fails | **will break** |
| `V001` comment | declares the single-`public`-schema MVP layout | contradicts the `nafa` decision | stale but immutable (applied migration) |
| Artifact envelope | file wraps itself in `BEGIN; … COMMIT;` | Flyway already opens a transaction: PostgreSQL emits `WARNING: there is already a transaction in progress`, and the file's `COMMIT` commits Flyway's transaction early | **must be stripped** when generating `V002+` |
| `pgcrypto` | not installed and not needed (`gen_random_uuid()` is built in since PostgreSQL 13) | nothing | clean |

### 11.1 Exact configuration required with the first slice

`apps/backend/src/main/resources/application.yml`:

```yaml
spring:
  flyway:
    schemas: nafa
    default-schema: nafa
    create-schemas: true
  jpa:
    properties:
      hibernate:
        default_schema: nafa
```

Both tests then need to follow: `MigrationIntegrationTest` gains
`.schemas("nafa").defaultSchema("nafa").createSchemas(true)` on its Flyway builder, and
`NafaApplicationTests` qualifies `nafa.flyway_schema_history`. Object and bookkeeping schemas must
match, otherwise `flyway clean` and per-migration locking stop being scoped to the objects they
govern.

`V001` is left untouched: editing an applied migration is forbidden. The switch is documented by
`V002` itself, which creates the `nafa` schema and records why. No `BEGIN`/`COMMIT` in migration
files, ever: Flyway owns the transaction.

### 11.2 Why nothing needs changing right now

The backend has no entity and no domain migration, so no table exists to disagree with the artifact.
Changing `application.yml` today would create the `nafa` schema and move the history table without a
single table to justify it, and would turn both tests red for nothing. The configuration lands
together with the first approved slice, in the same change as its migration.

One real inconsistency is already resolved in the reverse direction: the artifact no longer creates
`nafa` implicitly through a session-level `search_path` (A6), which is what would have made this
drift invisible until the first entity failed validation.
