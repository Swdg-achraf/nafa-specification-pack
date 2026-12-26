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
