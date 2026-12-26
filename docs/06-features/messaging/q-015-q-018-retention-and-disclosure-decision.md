# Q-015 and Q-018 — message retention and dispute disclosure: decision brief

**Status:** ANSWERED 2026-11-16, revised the same day — see §0. Sections 2 and 3 are kept as the
record of what was weighed; they are no longer the recommendation.
**Owner:** product owner (Q-015 touches legal, Q-018 touches operations).
**Bounded by:** Q-004 (Burkina Faso regulatory obligations — still open) and Q-006 (dispute
evidence policy and reviewer authority matrix — still open).

---

## 0. Outcome — ANSWERED 2026-11-16, revised the same day

**Q-015.** Conversations are stored **on the client and on the server**. The client decides whether
to keep its own copy (encrypted at rest, key issued by the application server). The **server deletes
its copy 60 days after the end of the iteration** — read as the booking reaching a terminal state,
because the pack defines no "iteration". Nothing is recoverable after that.

**Q-018.** A user always sees the messages they exchanged. They become visible to **support and
administrators only when a dispute is opened**.

### 0.1 What this changes in the rest of this brief

- **§2.3** (server-side tiers with a legal hold) is replaced by a **single server TTL of 60 days**
  after the booking's terminal timestamp. The client-side retention the owner described is a
  separate client feature, not a server rule.
- The **schema v1.2 returns**: `conversation` and `message` tables, each message carrying the purge
  timestamp.
- **ADR-017** decisions 1 and 5 are restored, decision 8 is replaced by the 60-day TTL.
- **Q-019 is closed**: the server holds a copy, so dispute access is server-mediated and recovery is
  possible inside the window — and impossible after the purge.

### 0.2 What the decision leaves open

1. **Q-021 — ANSWERED 2026-11-16: an open dispute suspends the server purge until it is resolved.** A
   case can therefore never lose its server copy mid-flight, and Q-018's access right is always
   backed by data. What happens *after* resolution — deletion straight away, or a fresh window — is
   evidence policy and remains **Q-006**.
2. **The 60-day window is the evidence horizon.** It is much shorter than a dispute policy would
   normally want; that is a consequence of the number, and it belongs in **Q-006**, which is still
   open.

### 0.3 Engineering requirements this decision brings (not owner decisions)

- "End of the iteration" must be a **stored terminal timestamp on the booking**, not recomputed when
  the purge runs, or a reopened booking silently moves the deadline.
- The purge is a **job keyed on a stored `purge_after`**, idempotent and audited: deleting evidence
  without a trace is worse than keeping it.
- The device copy uses a server-issued key; the server copy relies on storage encryption. This is
  **encryption at rest, not end-to-end**, and the UI must not claim otherwise (Q-004).
- The client-side keep-or-delete choice is a **client promise**: the server cannot verify it and must
  not report it as a server fact.
- **Multi-device**: a second device sees the thread while the server copy lives, then only what it
  stored locally.

### 0.4 The digest that outlives the payload (added 2026-11-16)

When the server purges a message body, it **keeps a digest of that message**. A copy produced later
by a party can therefore still be checked against what the server actually received — the only
mechanism that makes a client-side copy verifiable after J+60. The scheme (canonical form, HMAC
rather than a bare hash, key versioning, `match`/`mismatch`/`unknown`) is **ADR-017 decision 9**.

What it changes here:

- **The 60-day figure is no longer the absolute end of evidentiary value.** The server can no longer
  *produce* a conversation after the purge, but it can *validate* one a party brings. §0.2 (the
  evidence horizon) must be read with that correction.
- **An export becomes usable evidence.** Under Q-018, a reviewer may receive the copy a party
  exports and have it checked message by message, instead of judging an unverifiable screenshot.
- **It proves integrity, not authorship.** Without a client-side signature the digest says "this text
  is the one the server ingested", not "this person wrote it". A verification result must never be
  presented as a statement about who is telling the truth.
- **Messages the server never received answer `unknown`** — for instance anything sent while both
  parties were offline, if the relay never stored it. That is a fact about the pipeline, not about
  the party.
- **A keyed digest is mandatory**: a bare hash of a two-word message is reversible by guessing, so a
  leaked digest table would disclose the conversations it was supposed to protect.
- **How long the digests themselves are kept was opened as Q-022 and decided on 2026-12-26**:
  kept 12 months after the purge, suspended while a dispute is open until it is resolved, kept
  until that deadline on account deletion (`q-022-digest-retention-decision.md`). Whether a digest
  of a short message is personal data is Q-004.

---

## 1. What the two questions actually mean

### 1.1 As written

From `OPEN_QUESTIONS.md`, two separate rows:

> **Q-015 | Messaging / Legal |** How long are conversations retained, and what happens on account
> deletion or on a dispute closure?

> **Q-018 | Messaging / Disputes |** Are messages disclosed in a dispute, and to whom (both parties,
> reviewer, both)?

Each row hides two questions. Q-015 = *a period* **and** *a deletion rule*. Q-018 = *whether* **and**
*to whom*. An answer of the form "keep two years" or "yes, disclosed" is therefore incomplete: it
leaves the second half undecided, and the second half is the one an implementer cannot guess.

### 1.2 What Q-015 means for a user — three moments, not one

"Retention" sounds like a single dial. In practice it decides what happens at three moments a user
experiences directly:

| Moment | What the user sees today (ADR-017) | What Q-015 decides |
|---|---|---|
| **A thread goes quiet** | Nothing is ever deleted | Does it disappear after N months? Silently, or with a notice? |
| **A user deletes their account** | `users.deleted_at` is set; messages stay | Are their messages erased, or kept with the name removed? Note the body is *also* the other party's record — erasing it erases their side too |
| **A dispute on that booking is opened or closed** | No hold exists | Does the countdown stop? Restart when? Does a decided case survive the purge? |

That third row is why a pure "delete after N months" job is not an answer: it either destroys
evidence of a live case, or has to be special-cased later under pressure.

### 1.3 What Q-018 means for a user — "disclosed" is not a yes/no

"Disclosed" implies one reader; there are three, and they are independent permissions:

| Reader | The question it raises | Likely answer |
|---|---|---|
| **The two parties** | Can they still read their own thread after the booking closes? | Yes — it is their conversation; the only open point is until when (§1.2) |
| **The reviewer deciding a case** | Can they read the thread of the disputed booking? | Only within the case, audited, announced — or never |
| **Everyone else** (support, admin, other cases) | Can anyone browse a conversation with no case? | No. This is the option that must be named and refused explicitly |

So the real question is not "are messages disclosed?" but **"which reader, under which trigger, with what trace?"**

### 1.4 Why they come together

They are one subject because each answer eats the other's options:

- If messages are **never disclosed** in a dispute (Q-018 = no), they have no evidentiary value, so
  a short retention is defensible and cheap.
- If they **are** disclosed (Q-018 = yes), then retention sets the horizon within which a dispute can
  still rely on them: purging at 6 months closes the door on any dispute opened on month 8.
- Either way, **Q-004 fixes the legal floor** and **Q-006 fixes the dispute-side ceiling**. Neither is
  answered, so the numbers below are proposals to be confirmed, not findings.

A second constraint matters as much: `docs/04-data/database.md` already requires retention,
deletion and anonymisation rules **before production launch** for identity, location, attachments,
dispute evidence and audit data. This is a launch gate, not a nice-to-have (P9-04).

### 1.5 What they are **not**

| Not these questions | Where it is decided |
|---|---|
| The **legal** periods and lawful bases under Burkina Faso law | **Q-004** — it can invalidate every number in §4 |
| The dispute-side evidence policy, reviewer authority matrix and SLA | **Q-006** |
| Who a "reviewer" is and what they may approve | **Q-012** — Q-018's permission is inert without it |
| Attachment retention and limits | **Q-017** — attachments are not in the first slice |
| Whether messaging exists at all | **Q-010** — decided 2026-11-16 (in the MVP) |
| Retention of `audit` / `security_events` beyond the minimum | **Q-004** |

### 1.6 Why the answers are not obvious

- **Privacy against evidence.** Data minimisation argues for short retention; dispute fairness
  argues for long. Both are legitimate, and the pack cannot pick without Q-004.
- **A deletion promise that cannot be kept.** "Delete my account" cannot mean "erase the thread of
  a case currently being decided" — so the answer must describe a hold, and say who can invoke it.
- **The audit trail is the hidden cost.** Case-scoped disclosure is cheap to *say* and expensive to
  *prove*: one permission, one audit row per read, one notification, plus a snapshot that survives
  the purge. Skipping them turns "audited access" into a claim nobody can verify.
- **Two sources of truth if done carelessly.** If a case references live messages instead of copying
  them, retention and disputes start fighting: every purge becomes a case-breaking event.

### 1.7 Restated so each can be answered

> **Q-015:** after how long is an inactive conversation deleted, what happens when a user deletes
> their account, and what stops the countdown while a booking or a dispute is open?

> **Q-018:** can the reviewer of a dispute read the thread of that booking — and if yes, is every
> access traced and is that fact announced to both parties?

A sufficient Q-015 answer therefore has three parts (period, deletion-on-account behaviour, hold
rule); a sufficient Q-018 answer has three (reader, trigger, trace). Anything shorter is a half
decision, and the missing half is exactly where an implementer would be forced to invent policy.

---

## 2. Q-015 — retention and deletion

### 2.1 The four events the answer must cover

§1.2 describes them from the user's side. Restated as the four state transitions the implementation
has to handle — an option that covers three of them leaves a hole:

| Event | Question it raises |
|---|---|
| **Normal ageing** | After a thread has been inactive for N months, what happens? |
| **Account deletion** | The user leaves: erase the messages, anonymise the author, or keep both? |
| **Dispute opened** | Does normal ageing keep applying to a thread that is now evidence? |
| **Dispute closed** | When may the thread attached to a decided case finally go? |

### 2.2 Options

| | Option | Behaviour | Cost / risk |
|---|---|---|---|
| **A** | **Keep indefinitely** (today's state, ADR-017 §8) | Nothing is purged | Zero work, indefensible under data minimisation; conflicts with any deletion right (Q-004); storage grows with active users |
| **B** | **Fixed age from last message**, then hard delete | e.g. purge at N months regardless of context | Simple, but destroys evidence of a dispute closed last week, or of a booking still under warranty |
| **C** | **Tiered: age-based, with a legal hold** | Normal ageing N months; a dispute (or an open booking) *freezes* the thread until closure + M months, then purge | One column and one job; correct under most privacy regimes; needs the hold to be set transactionally |
| **D** | **Erase with the account, no exception** | Account deletion wipes everything | Clean promise to the user, but makes open disputes undecidable and destroys audit trails |

### 2.3 Recommendation for Q-015: **Option C**, plus one addition

**Tiered retention with a legal hold, and a snapshot at dispute opening** (see §3.3): the hold
protects a live case, the snapshot protects a closed one, so retention never has to choose between
privacy and evidence.

Deletion behaviour, by event:

- **Normal ageing** — messages older than the configured window are deleted by a scheduled job that
  runs on `purge_after`, a timestamp computed at write time and recomputed whenever a hold starts
  or ends. Nothing is deleted by a `WHERE created_at < now() - interval` predicate scattered in code.
- **Account deletion** — the `users` row is soft-deleted (`deleted_at`, already in the schema). The
  message rows survive while a hold applies; the author is **anonymised** (display name replaced,
  `user_id` kept for referential integrity), never the message body, because the body is the other
  party's record too. Without a hold, the thread is purged on its normal schedule.
- **Dispute opened** — `purge_after` is pushed to `dispute_closed_at + M`; the thread is snapshotted
  (§3.3).
- **Dispute closed** — `purge_after` is recomputed; the case's immutable evidence survives the purge
  of the live thread.

### 2.4 What must not happen

- No purge inside an open dispute, whatever the age.
- No job that deletes a message body while leaving its evidence snapshot pointing at a row that no
  longer exists (snapshot copies content, it does not reference).
- No retention number hard-coded in a migration: it is configuration, because Q-004 may change it.

---

## 3. Q-018 — disclosure in a dispute

### 3.1 The three readers

The three independent permissions are laid out in §1.3; the options below are the answers to them.
The one that must be named and refused explicitly is the third: an administrator browsing a
conversation with no case attached.

### 3.2 Options

| | Option | Behaviour | Cost / risk |
|---|---|---|---|
| **A** | **Never disclosed** — disputes rest on uploaded evidence only | Messages are private, full stop | Cleanest privacy story; throws away the most reliable evidence, and pushes disputes toward he-said-she-said |
| **B** | **Reviewer only, on the case, logged, parties informed** | A reviewer deciding case X can read the thread of booking X; every access is audited; both parties are told the thread is part of the case | Needs one permission, one audit row, one notification; the minimum that makes messaging useful as evidence |
| **C** | **Full disclosure to both parties** | Everything in the case file is visible to both | Deters abuse, but exposes the other party's words out of context and invites retaliation |
| **D** | **Any administrator, any time** | Browsing access | Unacceptable: an admin can read private conversations with no case and no trace |

### 3.3 Recommendation for Q-018: **Option B**, with the snapshot rule

1. **Parties keep full access to their own thread**, always — including after the booking closes,
   until the retention window expires.
2. **A reviewer reads only within a case**: the thread of the disputed booking, only while the case
   is open, and only with the `dispute:read-messages` permission, which itself depends on the
   reviewer role matrix (**Q-012**, still open — a permission without a matrix is a permission
   granted to nobody or to everybody).
3. **Every access is written to the audit trail** (`security_events` / `audit`), with the case, the
   reader, the timestamp and the range read. Reading without a row is a bug, not an oversight.
4. **Both parties are notified** that the thread is part of the case — disclosure is not secret from
   the people whose words are being read.
5. **Snapshot at opening.** When a dispute is opened, the relevant thread is copied into the
   dispute's evidence store as an immutable record (the artifact already declares
   `trg_evidence_immutable`): message ids, author, timestamps and a hash of each body. The case then
   rests on a frozen record, and Q-015's purge can never silently rewrite a decided case.
6. **No cross-case access.** A reviewer on case X cannot read booking Y's thread, even for the same
   users.

### 3.4 What must not happen

- No endpoint that lists "all conversations" for an administrator.
- No disclosure before a case exists, and none after it closes.
- No audit entry written *after* the read is served (log-then-serve, or the access is untraceable
  when the request fails halfway).

---

## 4. The numbers, if you want defaults now

Proposals only — **Q-004 must confirm or replace them**, and none of these is legal advice.

| Parameter | Proposed default | Basis |
|---|---|---|
| Active thread retention | **24 months** after the last message | Covers a booking, its warranty period and a late dispute, without keeping a decade of small talk |
| Hold on dispute opening | until **dispute closed + 12 months** | Aligns with the dispute-side policy still open in Q-006 |
| Hold on open booking | until **booking closed + 3 months** | A late dispute cannot arrive after the thread is gone |
| Account deletion | anonymise immediately; purge on the normal schedule, or after 30 days if no hold | Gives the user a real effect without breaking open cases |
| Access audit retention | **12 months minimum** | Must exceed the dispute window, or the audit dies before the case it documents |
| Message size cap | 4 000 characters | Keeps a thread readable in a review, and cheap to snapshot |

**If Q-004 later imposes a different legal period, only the configuration changes** — this is why
§2.3 requires the retention to be a column and a setting, not a migration constant.

---

## 5. When these are answered — what changes in the repository

### If Q-015 = C (tiered + hold)
1. `OPEN_QUESTIONS.md`: Q-015 → `DECIDED (date)`, numbers recorded, pointer to Q-004 for
   confirmation.
2. Schema v1.2 gains `message.purge_after` (and the hold source: dispute id or booking id); no other
   table changes.
3. `MESSAGING-005` (retention and purge) leaves `blocked by Q-015`, and gains its acceptance criteria:
   "a message inside an open dispute is never purged", "a purged message leaves a closed case's
   evidence intact".
4. A configuration key (not a migration) holds the window; `docs/04-data/database.md` gains the
   retention table, which also serves P9-04.

### If Q-018 = B (reviewer only, logged, snapshot)
1. Schema v1.2 or the dispute slice gains the snapshot record (reuses the evidence table and its
   immutability trigger).
2. A permission `dispute:read-messages` is added to the matrix of **Q-012** — which must therefore be
   answered before the permission is usable.
3. Contract: one read endpoint scoped by case id; no collection endpoint.
4. Tests: a reviewer reads case X (200, audited), reads case Y (403), a party reads its own thread
   after closure (200), an admin without a case reads (403).

---

## 6. What this brief does not decide

- The legal floors — that is Q-004, and it may invalidate every number in §4.
- The dispute-side evidence policy, reviewer authority matrix and escalation SLA — that is Q-006.
- Who a "reviewer" is, and what they may approve — that is Q-012.
- Attachment retention — that is Q-017 (attachments are not in the first slice).
- Retention of `audit`/`security_events` beyond the minimum above — Q-004.

---

## 7. One-line summary

**Q-015: tiered retention with a legal hold and a purge timestamp column, not a fixed age.
Q-018: reviewer-only, case-scoped, audited and announced disclosure, with a snapshot at opening —
so the thread can be purged later without weakening a decided case.**
