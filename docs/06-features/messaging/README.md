# Messaging

Conversation, messages and attachments between the client and the provider of a booking.

**Status: in the MVP.** Q-010 decided on 2026-11-16 that messaging is in scope with a realtime
transport. Q-015 and Q-018 were decided the same day; Q-015 was revised later that day.

## Storage and retention (Q-015, revised 2026-11-16)
- messages are stored **both on the client and on the server**;
- the **client** keeps its own copy, **encrypted at rest**, with a key issued by the application
  server, and **decides whether to keep it** (Q-020, decided 2026-11-16: no expiry by default,
  "never" available, clock from the last message; picker 1 day / 2 weeks / 3 months / 1 year /
  never);
- the **server deletes its copy 60 days after the end of the iteration** — that is, 60 days after
  the booking reaches a terminal state (`COMPLETED`, `AUTO_COMPLETED`, `CANCELLED`);
- an **open dispute suspends that purge until the dispute is resolved** (Q-021, decided 2026-11-16);
- nothing is recoverable after that purge, **but the server keeps a per-message digest** so a copy
  held by a party can still be verified later (ADR-017 decision 9); the digest is kept **12 months
  after the purge**, suspended while a dispute is open, and stays until that deadline when an
  account is deleted (Q-022, decided 2026-12-26); after that, verification answers `unknown`;
- this is **encryption at rest, not end-to-end**; the UI and the privacy policy (Q-004) must not
  claim otherwise.

## Visibility (Q-018, decided 2026-11-16)
- a user always sees the messages they exchanged;
- support and administrators see them **only when a dispute is opened** on that booking;
- case-scoping, audit of each access and notification of both parties are implementation
  requirements of that decision, not decisions of their own.

## Conversation lifecycle (Q-016, decided 2026-12-26)
- **one conversation per booking**, created lazily at the first message; no conversation without a
  booking; membership is derived from the booking (ADR-017 decision 4);
- **both parties** may write first, from `PENDING_PAYMENT`;
- **no decline mechanism** — ignoring or **block** (ADR-017 decision 7) is the only refusal;
- **no manual close** — writes are allowed while the booking is not terminal; at `COMPLETED`,
  `AUTO_COMPLETED` or `CANCELLED` the thread is **read-only** for both parties until the purge, and
  a write is refused (for example `409`, not `403`); a party who wants the thread off their device
  uses the client retention of Q-020;
- `DISPUTED` is **not** a terminal state: the thread stays writable while a dispute is open,
  visible to support under Q-018 and protected from the purge by Q-021;
- the read-only rule is derived from `bookings.status` at send time in the transaction that checks
  membership; no stored flag and no extra column in schema v1.2.

## Attachments (Q-017, decided 2026-12-26)
- **no attachments in the MVP**: a message carries no file, the thread stays text-only (ADR-017
  decision 6);
- reopening conditions are recorded in `q-017-attachments-decision.md` §0: moderation answered
  (Q-005, Q-012), legal answer (Q-004), object storage provisioned — ideally shared with dispute
  evidence (`DISP-001/002`);
- the brief keeps the ready-made images-only rule set for that later slice; no `attachment` table
  and no upload endpoint are part of schema v1.2.

## Transport
`adr/ADR-017-realtime-messaging.md` — **ACCEPTED** 2026-12-26 (proposed and revised after Q-015 on
2026-11-16). The WebSocket channel, handshake authentication, Redis-as-signals-only,
booking-derived membership, text-only scope, server-side sequencing (decisions 1 to 7) and the
digest (decision 9, retention by Q-022) hold; decision 8 now carries the 60-day purge, the dispute
hold and the client retention.

## Still open
No messaging question remains open. Questions decided elsewhere still bound the module: the legal
floor and periods (**Q-004**, decision brief `docs/04-data/q-004-regulatory-privacy-decision.md`),
the moderation policy (**Q-005**, **Q-012**) and the dispute evidence policy (**Q-006**).

Decision records: `q-010-messaging-scope-decision.md`,
`q-015-q-018-retention-and-disclosure-decision.md`, `q-022-digest-retention-decision.md`,
`q-016-conversation-lifecycle-decision.md` and `q-017-attachments-decision.md` in this directory.
