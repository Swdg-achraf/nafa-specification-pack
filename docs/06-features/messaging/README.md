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
  held by a party can still be verified later (ADR-017 decision 9);
- this is **encryption at rest, not end-to-end**; the UI and the privacy policy (Q-004) must not
  claim otherwise.

## Visibility (Q-018, decided 2026-11-16)
- a user always sees the messages they exchanged;
- support and administrators see them **only when a dispute is opened** on that booking;
- case-scoping, audit of each access and notification of both parties are implementation
  requirements of that decision, not decisions of their own.

## Transport
`adr/ADR-017-realtime-messaging.md` — PROPOSED, revised after Q-015. The WebSocket channel,
handshake authentication, Redis-as-signals-only, booking-derived membership, text-only scope and
server-side sequencing all hold; only the retention decision (8) is replaced by the 60-day purge.

## Still open
- **Q-022** — how long the digests are kept, and what happens to them on account deletion.
- **Q-016** — who may open a conversation and whether the other party can refuse it.
- **Q-017** — whether attachments are allowed, and their limits.

Decision records: `q-010-messaging-scope-decision.md` and
`q-015-q-018-retention-and-disclosure-decision.md` in this directory.
