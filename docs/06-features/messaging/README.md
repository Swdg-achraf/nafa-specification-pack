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
- **Q-016** — who may open a conversation and whether the other party can refuse it.
  Decision brief: `q-016-conversation-lifecycle-decision.md`.

Decision records: `q-010-messaging-scope-decision.md`,
`q-015-q-018-retention-and-disclosure-decision.md`, `q-022-digest-retention-decision.md`,
`q-016-conversation-lifecycle-decision.md` and `q-017-attachments-decision.md` in this directory.
