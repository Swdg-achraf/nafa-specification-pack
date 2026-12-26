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
- the signed contract is a launch gate, after the Q-004 entity decision. The commission model is
  **Q-007**: decision brief `q-007-commission-model-decision.md` (open). Record: `q-001-payment-provider-decision.md` and
  `../escrow/q-002-escrow-mechanism-decision.md`.
