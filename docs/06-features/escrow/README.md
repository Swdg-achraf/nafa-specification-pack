# Escrow

Escrow represents the controlled state of funds after successful payment and before release/refund. Disputes can freeze release. Exact provider/legal mechanism is open.

## Mechanism (Q-002, decided 2026-12-26)

- **holder:** one dedicated **NAFA account per payment operator** (Orange Money, Moov Money, Wave
  where available) holds the funds between payment and release;
- **legal condition:** under BCEAO Instruction n° 001-01-2024 (arts. 9, 48), that account must be a
  **dedicated escrow/cantonnement account held by a licensed actor** (bank or licensed payment
  institution) that actually receives, keeps and releases the funds under a written convention; an
  ordinary NAFA merchant account operated by NAFA itself is not an escrow; counsel validates before
  launch;
- **`HELD`:** the escrow row moves to `HELD` only when the holder confirms that the funds are held
  for that booking — never on a mere payment success;
- **freeze:** an open dispute blocks the release instruction; the funds stay with the holder until
  the dispute is resolved (Q-021 rule for funds, Q-006 for the decision);
- **fallback:** if no written mechanism is confirmed before launch — no live payment (test adapter)
  or direct payment without an escrow promise; a merchant balance is never presented as an escrow.

The provider chosen by Q-001 (decided 2026-12-26: one aggregator covering Orange Money and Moov
Money, Wave where available) supplies its written custody and settlement terms as input. Decision
brief: `q-002-escrow-mechanism-decision.md` (2026-12-26).

## Commission and refunds (Q-007, decided 2026-12-26)

- **release:** the holder pays the provider the net `provider_payout_amount` and NAFA the
  commission (`NAFA_COMMISSION_REVENUE`), in the same transaction as the release; amounts come
  from the booking snapshot (`commission_rate` 10 % global default with an optional per-category
  override, `commission_amount`, `provider_payout_amount = agreed_amount − commission_amount`;
  rounded to the nearest franc, half up, no minimum);
- **full refund ⇒ 0 commission** (cancellation before any service, provider cancel, provider
  no-show, dispute `CLIENT_FAVORED`): refund `agreed_amount`, no commission kept;
- **`PROVIDER_FAVORED`:** no refund; provider gets `provider_payout_amount`, NAFA keeps the
  commission;
- **non-zero partial payment (dispute `PARTIAL`):** the commission is kept **in full** as
  snapshotted — no prorating;
- refunds are **reverse ledger entries** derived from the dispute decision (ESC-004), never an
  edit of the booking snapshot; a partial refund larger than the provider's payout and the
  operator/holder fees on refunds stay to settle in ESC-004 / the contract terms;
- **without escrow (Q-002 fallback):** the collection route is not settled by Q-007.

Decision brief: `../payment/q-007-commission-model-decision.md`.
