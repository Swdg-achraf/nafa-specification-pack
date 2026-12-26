# Q-022 — retention of message digests after the payload purge: decision brief

**Status:** DECIDED 2026-12-26 — options **B + B** of sections 1.6 and 1.7 are adopted; see §0.
**Owner:** product owner (Q-022 touches legal).
**Bounded by:** Q-015 and Q-021 (the 60-day purge and its hold — decided), ADR-017 decision 9
(the digest scheme — accepted 2026-12-26), Q-004 (legal obligations — open), Q-006 (dispute
evidence policy — open).

---

## 0. Outcome — DECIDED 2026-12-26

Options **B** (lifetime) and **B** (account deletion) are adopted, with the two shapes of §1.8:

- **Lifetime — B:** the digest is kept **12 months after the payload purge**. An **open dispute
  suspends the deletion until the dispute is resolved** (same hold as the body purge, Q-021). After
  that deadline the digest is deleted and the answer is `unknown`, never `mismatch`.
- **Account deletion — B:** the digests stay until their normal deadline; the account row keeps
  `deleted_at`, and a verification result never names an author.
- **Engineering requirements that follow:** the message row stores `digest_purge_after`, set when
  the body is purged; the digest job is idempotent and audited, and never deletes before the stored
  deadline; old digest keys are kept as long as the digests that use them; 12 months is a
  configured value, not a constant in the code, so Q-004 and Q-006 can change it.

The rest of this brief is kept as the record of what was weighed.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-022 | Messaging / Legal |** How long are message digests retained after the payload purge,
> and do they survive account deletion?

Two decisions are hidden in that one row:

1. **a lifetime** — when the server deletes the digest of a message whose body it already deleted;
2. **a survival rule** — what deleting an account does to the digests of that user's messages.

### 1.2 What a digest is, in plain terms

When the server deletes a message body at `booking_terminal_at + 60 days` (Q-015, Q-021), it keeps
the row and stores a **keyed fingerprint** of the message: an HMAC-SHA-256 (ADR-017 decision 9).
The fingerprint cannot be turned back into the text. It only lets the server answer one question:
*does a copy presented by a party match the message the server received?*

The answer is one of three words, per message:

| Answer | What it says |
|---|---|
| `match` | The copy is the message the server received |
| `mismatch` | The copy differs from the message the server received |
| `unknown` | The server has no digest for that message (never received it, or the digest is already deleted) |

The digest exists **only** so that a conversation a party kept on their own device (Q-020: no
expiry by default, "never" available) can still be checked after the server's copy is gone.

### 1.3 What each sub-decision changes in practice

| Sub-decision | What it decides in practice | The trap |
|---|---|---|
| **Lifetime** | Whether a copy exported two years after a booking can still be verified | Too short: the digest is gone before the copy is ever presented, and the answer becomes `unknown` — the fingerprint did its job for nobody. Too long: the server keeps a pseudonymous record of everything ever said, with no content and no end |
| **Account deletion** | What happens to the digests of a user who closes their account | Deleting the author's digests means the **other party** can no longer verify those messages: their copy answers `unknown`. Keeping them keeps a link between a deleted account and what was said |

### 1.4 What Q-022 is **not**

| Not this question | Where it is decided |
|---|---|
| The 60-day purge of message bodies, and its suspension during a dispute | **Q-015**, **Q-021** — decided |
| How the digest is computed, keyed and versioned | **ADR-017 decision 9** — accepted |
| Whether the verification endpoint exists, and its three answers | **ADR-017 decision 9** — accepted |
| Whether a digest of a short message is personal data | **Q-004** — open, and it can override any answer below |
| The evidence policy: which messages a dispute may use, and for how long after | **Q-006** — open |
| The client's own retention setting | **Q-020** — decided |

### 1.5 Why the answer is not obvious

- **The digest is built to outlive its content.** A short lifetime defeats the only reason it
  exists; an unlimited one keeps a record that has no content yet never disappears.
- **The two sides are not equal.** The author's account can be closed; the other party's copy is
  still on their device. A rule that follows the author's account alone decides for both.
- **It is derived from the body, so it is not "non-personal" by construction.** A digest of two
  words can be tested by guessing candidate texts; the HMAC key stops an outsider, not the server
  operator. Whether that counts as personal data is **Q-004**.
- **A deleted digest is not a "mismatch".** When a digest is gone, the honest answer is `unknown`.
  Nothing in the system must let a missing digest look like a forged copy.
- **A key rotation is a second clock.** A digest whose key version is no longer kept cannot be
  verified even if the row exists (ADR-017 decision 9).
- **Nothing here is urgent to build.** The verification endpoint does not exist yet, and no digest
  has been written. The answer can arrive before the schema is written for `MESSAGING-009`.

### 1.6 Options — lifetime

| | Lifetime | Assessment |
|---|---|---|
| **A** | Deleted with the body, at `booking_terminal_at + 60 days` | Simplest, but it erases the fingerprint at the moment it becomes useful. Rejects ADR-017 decision 9 in practice |
| **B** | **12 months after the payload purge**, extended while a dispute is open until it is resolved | Bounded on both sides: long enough for a dispute opened late and for a claim brought within a year, short enough to end. Streak: every answer after that is `unknown` by design |
| **C** | **5 years after the payload purge** | Stronger evidence horizon, but keeps a pseudonymous record for most of a decade with no content left to justify it |
| **D** | Indefinite, until account deletion | Cheapest to write (no digest job). Unbounded growth and no end state; hard to defend under data minimisation (Q-004) |

### 1.7 Options — account deletion

| | Rule | Assessment |
|---|---|---|
| **A** | Delete every digest authored by the deleted user | Erases the link at once — but the other party's copy of those messages becomes unverifiable (`unknown`), and that party did nothing wrong |
| **B** | **Keep the digests until their normal lifetime ends; the account row keeps `deleted_at`, no name is shown on a verification result** | The other party keeps a verifiable record; the store stays bounded by the lifetime chosen in §1.6. The personal-data question is Q-004's |
| **C** | Delete all digests of every conversation the deleted user took part in | Erases both sides' evidence, including messages the other party wrote. Hard to justify to that party |

Note on B: under AUTH-001 (option A, decided 2026-11-12) a deleted account keeps its row with
`deleted_at` set and its phone number reserved, so a digest is not orphaned by the deletion itself.
If Q-004 later requires physical erasure, the rule becomes A and the other party's copies answer
`unknown` — that is the consequence to accept, not to hide.

### 1.8 Recommendation — adopted as B + B on 2026-12-26

- **Lifetime — B: 12 months after the payload purge**, and an **open dispute suspends the digest
  deletion until the dispute is resolved**, exactly as it suspends the body purge (Q-021). The
  number is a configured value, not a constant in the code, so Q-004 and Q-006 can change it
  without a migration.
- **Account deletion — B: digests stay until their normal lifetime ends.** A verification result
  never names an author and never turns a missing digest into `mismatch`.
- Two shapes follow from these answers and are not decisions of their own:
  1. the message row carries **`digest_purge_after`** (or an equivalent stored deadline), set when
     the body is purged, so the deadline is not recomputed by the job;
  2. the digest job is **idempotent and audited**, like the body purge: it deletes the digest
     columns and the row only when nothing else is left, and it never deletes before the stored
     deadline.
- Old **digest keys are kept as long as the digests that use them** — otherwise rotation silently
  turns every older message into `unknown`.

If you prefer a longer horizon (C or D), that is a legitimate answer; it just has to be said,
because it keeps a record of every conversation for years after the text is gone.

### 1.9 What changes when it is answered

- `OPEN_QUESTIONS.md`: Q-022 → `DECIDED (date)`, with the numbers recorded.
- `adr/ADR-017-realtime-messaging.md`: decision 9 no longer says the retention is open; the note in
  *Status* about Q-022 is removed.
- `docs/06-features/messaging/README.md`: "Still open" loses Q-022.
- `requirements/backlog.md`: `MESSAGING-009` gains its acceptance criteria (lifetime, hold, account
  deletion, `unknown` for a deleted digest).
- Schema v1.2: the `message` row carries the digest columns (ADR-017 decision 9 already lists
  `body_digest` and `digest_key_version`) plus `digest_purge_after`. No migration exists yet, so
  nothing has to be altered.
- Still not decided by this answer: the legal floor or ceiling (**Q-004**) and the dispute
  evidence policy (**Q-006**).

---

## 2. Restated so it can be answered

> **Q-022:** when the server has purged a message body, how long does it keep the digest of that
> message (with the body / 12 months / 5 years / indefinitely), and does an open dispute suspend
> that deletion? And when a user closes their account, are the digests of their messages deleted
> with it, or kept until their normal end?

Two answers, one line each — that is the whole decision.

---

## 3. One-line summary

**Recommendation: keep the digest 12 months after the payload purge, suspended while a dispute is
open; keep it until that deadline when an account is deleted; never answer `mismatch` for a digest
that no longer exists.**
