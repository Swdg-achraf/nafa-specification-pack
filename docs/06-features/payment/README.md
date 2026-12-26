# Payment

Payment provider integration must use adapters (ADR-006). Payment state is server-controlled,
idempotent and auditable. Provider callbacks require verification.

## Provider choice (Q-001, decided 2026-12-26)
- **rails:** **Orange Money and Moov Money**; **Wave** too if an aggregator offers it contractually
  for Burkina Faso (not verified on 2026-12-26; otherwise added later behind the same adapter);
- **access:** **one aggregator** covering the rails, behind the ADR-006 adapter;
- **shortlist for written quotes and sandbox:** **pawaPay**, **CinetPay or PayDunya**, **InTouch
  Burkina (direct or via Hub2)**; one signed for the MVP, a second kept as fallback;
- **no contract before launch:** no live provider, test adapter only;
- **custody (Q-002, decided 2026-12-26):** one dedicated NAFA escrow account per payment operator
  (Orange Money, Moov Money, Wave where available), held by a licensed actor (bank or licensed
  payment institution) under a written convention; `HELD` only on the holder's confirmation; no
  escrow claim if no written mechanism is confirmed before launch;
- the signed contract is a launch gate, after the Q-004 entity decision. Record: `q-001-payment-provider-decision.md` and
  `../escrow/q-002-escrow-mechanism-decision.md`.

## Commission (Q-007, decided 2026-12-26)

Record: `q-007-commission-model-decision.md`.

- **payer:** the **provider** — the client pays the displayed price (`agreed_amount`); the
  commission is deducted from the provider's payout
  (`provider_payout_amount = agreed_amount − commission_amount`);
- **rate:** one **global default of 10 %** (`0.1000`), with an **optional per-category
  override**; no provider-specific rate and no volume tiers in the MVP; a new rate applies only
  to bookings created after its effective date, with 30 days' written notice;
- **calculation / collection:** snapshotted at **booking creation** (offer accepted → booking),
  before payment; **collected at escrow release** — the holder pays the provider the net
  `provider_payout_amount` and NAFA the commission (`NAFA_COMMISSION_REVENUE`), ledger entries
  in the same transaction as the release; a failed payment or a cancelled booking creates no
  revenue; without escrow (the Q-002 fallback) the collection route stays to settle with the
  contract terms;
- **refunds:** a **full refund** (cancellation before any service, provider cancel, provider
  no-show, dispute `CLIENT_FAVORED`) earns **0 commission**; **`PROVIDER_FAVORED`** keeps the
  commission and the provider gets `provider_payout_amount`; a **non-zero partial payment**
  (dispute `PARTIAL`) keeps the **commission in full** as snapshotted — no prorating; refunds
  are reverse ledger entries, never an edit of the booking snapshot; a partial refund leaving
  the provider less than the full commission and the operator/holder fees on refunds stay to
  settle in ESC-004 / the contract terms;
- **housekeeping:** rounded to the nearest franc (half up), no minimum fee,
  `commission_amount` is the total kept by NAFA (taxes included if any; VAT and invoicing go
  to the Q-004 legal note);
- **schema:** no change to v1.2 — the booking snapshot stays the representation (Q-013 §9.5,
  amendment A3); the category override has no storage in the artifact yet (a v1.3 decision when
  `CAT-001` lands); payout code fails closed on NULL snapshot columns until a rate source is
  configured.
