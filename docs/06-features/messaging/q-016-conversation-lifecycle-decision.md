# Q-016 — who may open a conversation, and can the other party refuse or close it: decision brief

**Status:** DECIDED 2026-12-26 — option **A** is adopted on all four points; see §0.
**Owner:** product owner.
**Bounded by:** ADR-017 (accepted 2026-12-26: one conversation derived from the booking, report and
block in the same slice), Q-010 (messaging in the MVP, text first), Q-015 and Q-021 (the 60-day
purge and its hold), Q-020 (client retention), Q-018 (dispute visibility).

---

## 0. Outcome — DECIDED 2026-12-26

Option **A** is adopted on the four points:

- **Opening — A:** one conversation per booking, created lazily at the first message; **both
  parties** may write first, from `PENDING_PAYMENT`. No conversation without a booking.
- **Decline — A:** **no decline mechanism**. Ignoring or **block** (ADR-017 decision 7) is the only
  refusal.
- **Close — A:** **no manual close**. Writes are allowed while the booking is not terminal; at
  `COMPLETED`, `AUTO_COMPLETED` or `CANCELLED` the thread becomes **read-only** for both parties
  until the purge, and a write is refused (for example `409`, not `403`). A party who wants the
  thread off their device uses Q-020's client retention.
- **Open dispute — A:** `DISPUTED` is not a terminal state; the thread **stays writable** while a
  dispute is open, visible to support under Q-018 and protected from the purge by Q-021.
- **Engineering shapes that follow:** membership is derived from the booking (ADR-017 decision 4);
  the read-only rule is derived from `bookings.status` at send time in the same transaction that
  checks membership (ADR-017 decision 1), not a stored flag; schema v1.2 (`conversation`, `message`)
  needs **no extra column** for this rule.

The rest of this brief is kept as the record of what was weighed.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-016 | Messaging |** Who may open a conversation on a booking, and may the other party decline
> or close it?

Three decisions are hidden in that one row:

1. **when and by whom** a thread starts — at which moment of the booking, and which side may write
   first;
2. **a refusal** — whether the other party can decline the conversation;
3. **a closure** — whether either party can end it, for themselves or for both.

### 1.2 What the pack already fixes

- ADR-017 decision 4: **membership is derived, never supplied** — the conversation belongs to the
  booking (`client_id`, `provider_id` → `provider_profiles.user_id`). Nobody chooses whom they talk
  to; the booking does.
- ADR-017 decision 1: the message row commits in the same transaction that verifies the sender
  belongs to the conversation's booking. So the **booking state at send time** is already part of
  the check.
- ADR-017 decision 7: **report and block** ship in the same slice. Block is not a decline (see 1.4).
- The `booking_status` state machine (`docs/03-domain/state-machines.md`): a booking starts at
  `PENDING_PAYMENT`, then `CONFIRMED → SCHEDULED → IN_PROGRESS → … → COMPLETED / AUTO_COMPLETED`,
  with `CANCELLED`, `CLIENT_CANCELLED`, `PROVIDER_CANCELLED`, `PROVIDER_NO_SHOW`, `DISPUTED` on
  the side branches.
- **Before a booking exists**, the two sides are not connected: an offer carries one note
  (`provider_offers.message`), frozen once the offer is answered. That is where negotiation
  happens; it is not a thread (Q-010 brief, §1.2).

So a thread in this slice is **one conversation per booking**, and the question is which booking
states allow writes, and what "decline" or "close" could even mean when the thread is not a request
that someone accepts.

### 1.3 Sub-decision 1 — when the thread exists, and who writes first

| | Opening rule | Assessment |
|---|---|---|
| **A** | The conversation exists from the **booking's creation (`PENDING_PAYMENT`)**, created lazily at the first message; **both parties** may write first | An accepted offer is already a mutual commitment: the two sides have agreed on the job and the price. A payment problem ("the payment failed, I retry tonight") is exactly when they need to write. No cold contact: a provider with no booking has no thread |
| **B** | The conversation opens at **`CONFIRMED`** (payment succeeded) | Stricter: no free text before money moved. But it silences the parties during the payment window, which is where a booking is most likely to stall on a practical detail |
| **C** | Only the **client** may write first; the provider only answers | Protects the client from unsolicited messages, but a provider who needs the gate code or wants to say "I am 15 minutes late" (Q-010 brief §1.2) cannot be the first to write |
| **D** | A provider may open a thread **without a booking** | Cold outreach between strangers with no transaction. Rejected: no booking means no derived membership (ADR-017 decision 4) |

### 1.4 Sub-decision 2 — can the other party decline the thread?

A thread here is not a request with an accept button: it exists because a booking exists. The real
options are therefore:

| | Refusal rule | Assessment |
|---|---|---|
| **A** | **No decline mechanism.** The other party ignores, or uses **block** (ADR-017 decision 7) | Consistent with derived membership. A "decline" button on a paid booking would let a provider silence the client who paid, or a client silence the provider waiting at the door — the one conversation both need |
| **B** | The first message must be **accepted** by the other party before delivery | Adds a request state to a channel that has none, hides a message sent on an active booking, and turns a booking task into a social invitation |
| **C** | The other party may **decline once per booking**, permanently | Same problem as B, plus it closes the channel for the rest of the booking — including around the intervention, where it matters most |

Note what block is and is not: block is a **safety tool** with a report path and a trace
(decision 7), not a "I do not want this thread" preference. It refuses contact with a user, not a
conversation.

### 1.5 Sub-decision 3 — can the thread be closed?

| | Closure rule | Assessment |
|---|---|---|
| **A** | **No manual close.** Writes are allowed while the booking is **not terminal**; at `COMPLETED`, `AUTO_COMPLETED` or `CANCELLED` the thread becomes **read-only** for both parties until the purge | The state of the booking already decides when the conversation is over. Read-only keeps the record readable (Q-018: a user always sees the messages they exchanged) without a second switch to maintain |
| **B** | Either party may close the thread **for themselves** (hide or archive on their device) | Harmless, and it is not a server rule: it overlaps Q-020's client retention, so it belongs there, not here |
| **C** | Either party may close the thread **for both** | Lets one side erase the other's access to what was said — including during a dispute (Q-018). Rejected |

One consequence to confirm rather than decide: `DISPUTED` is not a terminal state in
`docs/03-domain/state-machines.md`, so under A the thread stays writable while a dispute is open. The messages
written there are visible to support under Q-018 and protected from the purge by Q-021. If the
owner wants a disputed thread frozen instead, that is an answer of its own.

### 1.6 What Q-016 is **not**

| Not this question | Where it is decided |
|---|---|
| Negotiation before a booking, via `provider_offers.message` | **Q-010** scope decision (decided) |
| Report and block: grounds, trace, what happens to the blocked user | **ADR-017 decision 7**, and the moderation policy (**Q-005**, **Q-012**) |
| How long the thread is kept, purged, or read by support | **Q-015**, **Q-021**, **Q-022**, **Q-018** — decided |
| Attachments inside a thread | **Q-017** — open |
| The client's own retention setting | **Q-020** — decided |

### 1.7 Recommendation

1. **One conversation per booking**, created lazily at the first message, membership derived from
   the booking (ADR-017 decision 4). No conversation without a booking.
2. **Both parties may write first, from `PENDING_PAYMENT`.** The accepted offer is the consent;
   a provider with no booking has no channel to a client.
3. **No decline.** Ignoring and block are the only refusals; a decline button on an active booking
   would silence the party that needs the channel most.
4. **No manual close.** Writes are allowed while the booking is not terminal; at `COMPLETED`,
   `AUTO_COMPLETED` or `CANCELLED` the thread becomes read-only until the purge. A party who wants
   a thread off their device uses Q-020's retention, not a close action that affects the other.
5. **Booking state decides, not a stored flag.** Read-only is derived from
   `booking_status = COMPLETED | AUTO_COMPLETED | CANCELLED` at send time; the same transaction
   that checks membership (ADR-017 decision 1) checks the state and refuses a write on a terminal
   booking (for example `409`, not `403` — the user is a member, the booking is over).

Points 1 and 5 are engineering shapes that follow from ADR-017; the product choices are 2, 3 and 4.

### 1.8 What changes when it is answered

- `OPEN_QUESTIONS.md`: Q-016 → `DECIDED (date)`, with the three answers recorded.
- `docs/06-features/messaging/README.md`: "Still open" loses Q-016; a lifecycle section records the
  rule.
- `requirements/backlog.md`: `MESSAGING-001` (conversation per booking) and `MESSAGING-002` (send
  and list) gain their acceptance criteria: allowed writer states, read-only on terminal,
  `409` on a write to a terminal booking.
- Schema v1.2 (`conversation`, `message`): **no extra column** for the rule of 1.7 — read-only is
  derived from `bookings.status`. The conversation row keeps only what ADR-017 already requires.
- `adr/ADR-017-realtime-messaging.md` is not reopened: Q-016 fills a gap it left, it changes no
  decision.
- Still open next to this answer: attachments (**Q-017**) and the moderation policy (**Q-005**,
  **Q-012**).

---

## 2. Restated so it can be answered

> **Q-016:** from which booking state may a conversation be opened, and by which party (only the
> client / both)? Can the other party decline the thread? Can either party close it, and does that
> affect only themselves or both? What happens to the thread when the booking ends?

Three answers, one line each:

1. **Opening** — from which state, and by whom: __________
2. **Decline** — yes / no: __________
3. **Close** — never / for oneself / for both, and read-only at the booking's end: __________

---

## 3. One-line summary

**Recommendation: one thread per booking, opened lazily at the first message; both parties write
from `PENDING_PAYMENT`; no decline and no manual close; the thread turns read-only when the booking
reaches a terminal state.**
