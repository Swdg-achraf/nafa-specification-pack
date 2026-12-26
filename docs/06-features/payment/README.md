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
- the signed contract is a launch gate, after the Q-004 entity decision. Custody of funds is
  **Q-002** (open); the commission model is **Q-007** (open). Record:
  `q-001-payment-provider-decision.md`.
