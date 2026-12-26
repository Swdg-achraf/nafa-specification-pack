# ADR-018 - Client order and first admin screen

## Status
ACCEPTED - 2026-12-26, by owner decision (P0-04; satisfies P10-01). The owner answered on
2026-12-26: admin web minimal first, then mobile; first screen scope and folder treatment
fixed in decisions 2 and 4 below.

## Context
- `nafa/apps/backend` is the only application with code. `apps/admin` and `apps/mobile` are
  empty placeholders (`.gitkeep` only, ADR-014).
- ADR-004 fixes Flutter as the mobile baseline. No admin client stack is fixed by the pack.
- The beta needs operations before a mobile client can be useful: providers are verified by
  NAFA administrators (Q-003, decided 2026-12-26: L2 licences, L3 business files, exceptions
  and manual fallback) and a `PENDING` provider is not bookable until `VERIFIED`; categories
  (CAT-001) are the root of the catalogue. The mobile MVP (P10-02) consumes APIs that do not
  exist yet (prerequisites P6-01 and the frozen P3-08 contract).
- The backend already knows the `NAFA_ADMIN` realm role (AUTH-003 baseline, `NafaRealmRoles`);
  the detailed admin role and permission matrix is Q-012 (open) and gates the full console
  P10-03.
- The pack keeps a single REST contract in `nafa/contracts/openapi.yaml` (ADR-014): admin
  clients consume it like any other client, under `/api/v1`, never the database directly.

## Decision
1. **Order: admin web minimal first, then mobile.**
   - First client: a **minimal web admin** in `apps/admin`, consuming the backend REST API
     under `/api/v1` through the OpenAPI contract. It is built once the endpoints it calls
     exist (see Consequences), not as a standalone mock-up.
   - Second client: the **Flutter mobile MVP** (P10-02, ADR-004), after P6-01 and the frozen
     P3-08 contract.
   - No parallel maintenance of two client skeletons; no mobile client work before its APIs
     exist.
2. **First admin screen - scope fixed:**
   - **Provider verification**: list providers awaiting verification (`PENDING`), review and
     approve or refuse (`VERIFIED` / `REJECTED`) with the audit trail (AUDIT-001), following
     Q-003 (L2 licences, L3 business files, exceptions and manual fallback). This is
     ADMIN-002.
   - **Categories**: list categories and create a category (CAT-001).
   - **Explicitly out of scope for this first screen**: disputes (Q-006, P8-03), payments,
     escrow and payment/audit inspection, user/provider moderation (ADMIN-001), configuration
     screens and the full console (Q-012, P10-03).
3. **Authorization:** every action goes through an admin-authorized backend endpoint
   (`NAFA_ADMIN` at minimum), enforced server-side; the client never decides an authorization
   and never connects to the database. The detailed admin roles and approval permissions stay
   **Q-012**; if Q-012 later splits `NAFA_ADMIN`, the backend endpoints are the single
   enforcement point and the screen follows without redesign. The first screen does not
   require the full Q-012 matrix to be written first, only the admin role the backend already
   enforces.
4. **Empty app folders stay as they are:** `apps/admin` and `apps/mobile` keep their
   `.gitkeep` until their slice fills them; this ADR creates no scaffolding, no framework
   bootstrapping and no new folder.
5. **Admin client stack:** not fixed here. The admin is a web client (browser, REST contract,
   OIDC/PKCE like the other clients); the concrete web framework is a technical choice to
   record before the admin client slice is implemented. It changes neither the order nor the
   scope above.

## Consequences
- P0-04 is closed. P10-01 (stack and order of clients) is satisfied: admin web first, Flutter
  mobile next (ADR-004).
- The first admin screen needs backend endpoints that do not exist yet: provider verification
  management (ADMIN-002, with the PROV-004 slice, P3-07) and category management (CAT-001,
  P3-01). Their absence delays the screen, not the order decision.
- P10-02 (mobile) still waits for P6-01 and the P3-08 contract; P10-03 (full admin console)
  still waits for Q-012 and P8-03.
- No schema change, no new table, no new service: the admin is a REST client like the mobile
  application.
- Two empty folders remain in the repository until their slices start.

## Reversal
A later ADR may change the order (for example mobile first) or the first screen scope.
Recording the admin web framework before the slice is implemented needs no revision of this
ADR.
