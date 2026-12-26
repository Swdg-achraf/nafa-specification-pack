# ADR-017 — Realtime messaging: transport, authority and delivery

## Status
**ACCEPTED — 2026-12-26, by owner acceptance.** Proposed 2026-11-16, revised the same day after
Q-015 and Q-018, and accepted on 2026-12-26 with decision 8 rewritten to the decided retention rule.
Q-010 took the **scope** decision on 2026-11-16: messaging is in the MVP, with a realtime
transport. This ADR decides the **transport and the authority model**, which Q-010 deliberately
left open.

The digest retention left open at acceptance was answered on 2026-12-26 (**Q-022**): the digest is
kept **12 months after the payload purge**, suspended while a dispute is open until it is resolved,
and stays until that deadline when an account is deleted; the 12 months is a configured value
(`docs/06-features/messaging/q-022-digest-retention-decision.md`).

The text-only scope of decision 6 was confirmed on 2026-12-26 (**Q-017**): **no attachments in the
MVP**; reopening conditions and the ready-made images-only rule set are in
`docs/06-features/messaging/q-017-attachments-decision.md`.

The conversation lifecycle was filled on 2026-12-26 (**Q-016**): one thread per booking, created
at the first message; both parties write from `PENDING_PAYMENT`; no decline and no manual close;
read-only at the booking's terminal states and writable while a dispute is open
(`docs/06-features/messaging/q-016-conversation-lifecycle-decision.md`). No decision of this ADR
is reopened.

### Revision after Q-015 / Q-018 (2026-11-16) — read this before the decisions

Q-015 was decided on 2026-11-16 and **revised the same day**: conversations are stored **on the
client and on the server**; the client decides whether to keep its own copy; the **server deletes its
copy 60 days after the end of the iteration** (the booking reaching a terminal state). Q-018 decided
that messages are visible to support and administrators **only when a dispute is opened**.

| Decision | Status after the revised Q-015 |
|---|---|
| **1** — PostgreSQL is the only source of truth, a message is a row | **RESTORED**, with a lifetime: the server row is the record until `booking_terminal_at + 60 days`, then it is deleted |
| **5** — server-assigned sequence inside the insert transaction | **RESTORED** — ordering comes from the server insert while the server copy exists |
| **8** — retention not decided, no purge job | **REPLACED** — a purge at `booking_terminal_at + 60 days`, **suspended while a dispute is open until it is resolved** (Q-021, decided 2026-11-16), plus a client-side retention the user controls |

Decisions 2 (WebSocket handshake auth), 3 (Redis carries signals, not content), 4 (membership
derived from the booking), 6 (text only) and 7 (report/block with the channel) are unchanged.

### Decision 9 — the digest outlives the payload (added 2026-11-16)

Q-015 was extended on 2026-11-16: when the server purges a message body, it **keeps a digest of that
message**, so that a copy produced later by a party can still be checked against what the server
actually received. This is the only thing that makes a client-side copy verifiable after J+60.

What the digest is:

1. **Canonical input, versioned.** The digest covers a versioned canonical string — `v1`, thread id,
   message id, author id, sequence, `created_at` in ISO-8601 UTC, then the body encoded as UTF-8 with
   NFC normalisation and LF line endings. Without a documented canonical form, two correct
   implementations produce different digests and every verification fails.
2. **HMAC-SHA-256 with a server key, not a bare hash.** A plain SHA-256 of a short message
   ("ok", "merci") is reversible by guessing: anyone who obtains the digest table could recover the
   text. A keyed digest removes that offline attack.
3. **The key version is stored alongside.** `digest_key_version` on each row, or rotating the key
   silently invalidates the verification of every older message.
4. **The row survives, the payload does not.** The purge sets `body` to NULL and `purged_at` to the
   purge time, and keeps id, author, sequence, timestamps and digest. Deleting the whole row would
   delete the very thing that makes verification possible.
5. **Verification is per message, never a verdict.** The endpoint answers `match`, `mismatch` or
   `unknown` for each submitted message. It never answers "this party is lying": an altered copy and
   a copy the server never received are different facts.

What it does **not** prove, and must not be described as proving:

- **Authorship.** Without a client-side signature, the digest proves the copy equals what the
  server ingested — not that the author typed it, and not that the server ingested it honestly.
- **Content the server never saw.** A message sent while the client was offline, or delivered
  peer-to-peer, has no digest at all (`unknown`).
- **Anything after a key rotation done without keeping the old key.**

Consequences: the digest store grows without the payload shrinking the row count; its own retention
is **Q-022** (decided 2026-12-26: 12 months after the purge, held by an open dispute, kept on
account deletion until the deadline; a configured value, not a constant); and a digest of a short
message is arguably personal data, which is **Q-004**.
The practical effect on disputes is large and belongs in Q-018's record: after the purge the server
can no longer *produce* a conversation, but it can still *validate* the copy a party brings.

## Context
- Q-010 decision (2026-11-16): in-app free-text messaging is in the MVP; "realtime" is the
  expected delivery behaviour, not an optional extra.
- `ADR-007` makes Redis a disposable cache and explicitly **not** a source of truth.
- `ADR-010` forbids Kubernetes at MVP: no StatefulSet, no sticky-session-by-infrastructure, no
  managed WebSocket gateway.
- `ADR-012` already establishes an outbox: message creation is a domain event like any other.
- `ADR-001` keeps a modular monolith: messaging is a module, not a service.
- `ADR-008` governs object storage; attachments are therefore a *separate* slice, not part of this
  one.
- Dispute evidence (Q-006) will want messages as evidence, so their retention is a governance
  matter, not a cache policy.

## Decision

1. **PostgreSQL is the only source of truth.** A message is a row. Nothing is delivered, acked or
   considered "sent" before the row is committed, and the row commits in the same transaction that
   verifies the sender belongs to the conversation's booking.

2. **Realtime delivery uses one WebSocket endpoint**, authenticated at handshake with the same
   bearer token policy as the REST API (the `sub` claim resolves the user; no token in the query
   string, which would land in logs and proxies).

3. **Redis pub/sub carries *signals*, never content.** It exists so that an instance holding a
   recipient's socket is woken when another instance commits a message. If Redis is lost, the
   consequence is a delayed refresh, never a lost message — this is what keeps ADR-007 true.

4. **Authorization is derived, never supplied.** Conversation membership comes from the booking
   (`client_id`, `provider_id` → `provider_profiles.user_id`). A subscription to a conversation the
   user is not party to is refused at handshake, and a REST read is refused with `403` — the
   existence of the conversation must not leak either. No client-provided conversation or user id
   is trusted anywhere.

5. **Ordering and duplicates are explicit.** Each conversation carries a monotonically increasing
   sequence assigned inside the insert transaction; clients reconnect by asking for everything
   after their last known sequence. `send` accepts a client idempotency key so a retry after a
   dropped connection cannot double-post.

6. **The first slice is text only.** No attachments, no read receipts, no typing indicators, no
   presence. Attachments would require the ADR-008 path and a moderation answer; they are a later
   slice, not a hidden part of this one.

7. **The channel does not open without a report path.** A report action and a block action ship in
   the same slice: an open free-text channel between strangers with no recourse is not shippable.

8. **Retention is the 60-day rule (Q-015, revised 2026-11-16).** The server deletes the body of a
   message **60 days after the booking reaches a terminal state** (`COMPLETED`, `AUTO_COMPLETED`,
   `CANCELLED`) — `booking_terminal_at + 60 days`, because the pack defines no "iteration". The
   purge sets `body` to NULL and `purged_at` to the purge time, and keeps the row and the digest
   (decision 9). An **open dispute suspends the purge until the dispute is resolved** (Q-021);
   what happens after resolution is evidence policy and stays with Q-006. The client keeps its own
   copy, encrypted at rest with a key issued by the application server, and chooses its lifetime:
   no expiry by default, "never" available, clock from the last message, picker 1 day / 2 weeks /
   3 months / 1 year / never (Q-020). Records:
   `docs/06-features/messaging/q-015-q-018-retention-and-disclosure-decision.md` and
   `q-020-client-retention-decision.md`.

## Consequences

- New dependency: `spring-boot-starter-websocket` (or the equivalent); no new infrastructure beyond
  the Redis already in the stack.
- The messaging module owns: conversation lifecycle (opened by the booking), send/list, sequence,
  authorization, and the delivery channel. Bookings publishes the event that opens a conversation;
  it does not depend on messaging.
- The domain logic (send, list, authorization) must be testable **without** a WebSocket client; the
  channel is a delivery adapter over the same use case, or the module will be untestable in CI.
- Contract impact: REST endpoints go into the code repository's `nafa/contracts/openapi.yaml`; the WebSocket frame protocol is
  documented separately and versioned, since OpenAPI cannot describe it.
- Operational: a persistent connection per active user means memory and connection-count limits at
  the reverse proxy; this must be measured during the beta (P11-01), not assumed.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| **Polling only** (option B of the Q-010 brief) | Cheaper, but contradicts the owner's decision for realtime; kept as the fallback if the WS slice overruns |
| **SSE** | One-way only; replies would need REST anyway, so it buys half a channel for most of the complexity |
| **Third-party messaging vendor** | Moves personal data (Q-004) and dispute evidence out of the platform, and adds a vendor decision Q-010 did not make |
| **Redis Streams as the source** | Would make Redis authoritative, contradicting ADR-007 |
