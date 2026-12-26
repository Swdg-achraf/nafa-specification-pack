# Disputes

Dispute workflow: open → evidence → mediation/decision → release/refund. Exact authority/evidence policy is open.

Messages are visible to support and administrators **only while a dispute is open** (Q-018, decided
2026-11-16). The server keeps its copy for **60 days after the booking reaches a terminal state**
(Q-015, revised 2026-11-16), so a case opened later than that has no server copy. An **open case
suspends the purge until it is resolved** (Q-021, decided 2026-11-16); what happens after resolution
is Q-006.

After the purge the server cannot produce a conversation, but it keeps a **per-message digest**, so a
thread exported by a party can be verified message by message (`match` / `mismatch` / `unknown`).
That verifies **integrity, not authorship** (ADR-017 decision 9).
Record: `../messaging/q-015-q-018-retention-and-disclosure-decision.md`.
