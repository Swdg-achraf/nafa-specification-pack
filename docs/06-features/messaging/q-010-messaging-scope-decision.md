# Q-010 — Messaging scope in the MVP: decision brief

**Status:** DECISION REQUESTED — 2026-11-16 (this brief is not a decision)
**Owner:** product owner
**Blocks:** `P6-05` as currently worded, the `messaging` module, and any mobile screen that
would carry a conversation.
**Does not block:** `P6-05`'s actual deliverable (booking notifications), which is a different
concern — see §2.1.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-010 | Messaging | Is in-app realtime messaging included in MVP or deferred? | OPEN |
> Impact: Messaging implementation scope**

Read literally, it asks one thing: **at MVP, can a client and a provider exchange free-text
messages inside NAFA?** Everything else in the sentence — "realtime", the channel, attachments —
describes *how*, and gets decided only if the answer to the first part is yes.

### 1.2 What "in-app messaging" means for a user — three concrete journeys

Abstract scope questions are decided badly. These are the three situations the feature exists for,
and what happens **today**, without it:

| Journey | What a user wants | Today, without messaging | What messaging would add |
|---|---|---|---|
| **Before booking** | The provider needs one detail before quoting (surface size, access, urgency); the client wants to check availability | The client can only put it in the request criteria; the provider can answer with `provider_offers.message`, a single note attached to the quote, frozen once the offer is answered | An exchange, negotiable, with a history |
| **Around the intervention** | "I'm 15 minutes late", "the gate code is 4521", "is the water cut off?" | Phone call or SMS — the number is mandatory at registration, so both parties already have it | Traceability, and no number disclosure before acceptance |
| **After the intervention** | "The invoice is missing", "the tap still leaks" | Phone, then a formal dispute (`DISP-*`) with uploaded evidence | Written evidence produced naturally, before it escalates |

That table is the entire value case. Note what it is **not**: nothing in these journeys requires
messages to appear in under a second.

### 1.3 "Realtime" is a second decision, and the question conflates the two

The word comes from `docs/06-features/messaging/README.md` ("WebSocket is the baseline option for
realtime communication"), which pre-orients the *transport* while leaving the *scope* open. The two
axes are independent:

| | Transport: pull/polling | Transport: WebSocket |
|---|---|---|
| **Feature out of MVP** | no messaging at all | no messaging at all |
| **Feature in MVP** | in-app messaging, refreshed on open — the `B` option below | in-app messaging, pushed — the `C` option below |

So "is messaging in the MVP?" and "is it realtime?" are two answers, not one. The question as
written only works if read as: *is there an in-app conversation at all*; the transport is a
consequence, recorded in the ADR required by option B/C.

### 1.4 The boundary: what Q-010 is **not**

Five adjacent things get confused with it, and none of them is decided here:

| Not Q-010 | What it is | Why the confusion happens |
|---|---|---|
| **Booking notifications** (`P6-05`, `EPIC-NOTIF`) | One-way, system → user, typed events ("your booking is confirmed"), no free text | Both reach the user "in the app"; the plan even marks `P6-05` as blocked by Q-010 |
| **`provider_offers.message`** | A note attached to a quote, one shot, part of the offer record | It is literally called `message` in the schema |
| **Dispute evidence** (`DISP-001/002`) | Files and statements uploaded into a dispute case | Both produce "written proof" |
| **NAFA ↔ user support** | An internal/admin channel, different audience and different authorization | Same technology, opposite direction |
| **Phone / WhatsApp** | Contact entirely outside the platform | It is the fallback that makes deferral viable — but it is a *policy* (mask or reveal the number, and when), not a scope decision |

### 1.5 Why the answer is not obvious

- **Traceability vs scope.** In-app text is the cheapest way to produce dispute evidence, but it
  drags in moderation (report/block), a retention rule, and a strict "participants only"
  authorization rule — every one of them needing a decision *before* the first message is sent.
- **Disintermediation cuts both ways.** A phone reveal lets users leave the platform; in-app
  messaging does not prevent that either, it only makes the attempt visible.
- **The costs are wildly asymmetric.** `A` costs zero schema; `B` costs a schema v1.2, an ADR and a
  moderation policy; `C` costs infrastructure that ADR-010 constrains (no Kubernetes at MVP).

### 1.6 Restated so it can be answered with one word

> At MVP, can a client and a provider exchange **free text inside NAFA**, or is the only channel a
> **notification** plus a **phone reveal after acceptance**?

- No free text → **Option A** (deferred).
- Free text, pulled → **Option B** (minimal).
- Free text, pushed, with attachments → **Option C** (full realtime).

---

## 2. What the pack and the repository already establish

| Source | What it says | Consequence |
|---|---|---|
| `OPEN_QUESTIONS.md` | Q-010 `OPEN` | No scope decision has been taken |
| `docs/06-features/messaging/README.md` | 3 lines: "Conversation, messages and attachments. WebSocket is the baseline option for realtime communication. MVP inclusion remains open." | The *technical shape* is pre-oriented (WS), the *scope* is not |
| `requirements/backlog.md` | **No `EPIC-MESSAGING`, no `MESSAGING-*` story.** Only `EPIC-NOTIF` (NOTIF-001 push, NOTIF-002 preferences) | Including messaging means authoring an epic and its stories first — the pack's own gate |
| `docs/04-data/q-013-data-model-v1-decision.md` §6 | "Conversation, Message, Attachment — blocked by Q-010 (MVP scope) — **no** [does not block the model], defer until scope is decided" | The schema was deliberately written without messaging |
| Same, §9.4 amendment A7 | "**Messaging stays out by scope (Q-010)**" | The approved artifact (v1.1) contains **zero** messaging tables |
| `nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql` | `provider_offers.message` is a quote note; `user_preferences.notification_channels` is a channel map | Neither is messaging; grep finds no `conversation`, no `message_thread` |
| `NAFA_plan_mise_en_oeuvre.xlsx` | `P6-05 "Notifications transactionnelles minimales (réservation)"` has `Bloqué par = Q-010` | **The plan conflates notifications and messaging** (§2.1) |
| `apps/backend/.../messaging`, `.../notifications` | empty packages (`.gitkeep` only) | Nothing to delete, nothing to reuse |

### 2.1 The plan's `Bloqué par` is too broad

`P6-05` is *notifications*, and notifications do not depend on Q-010 at all: a booking-status
email needs the outbox (ADR-012), an SMTP/API adapter and `user_preferences.notification_channels`
— none of which is messaging. Only the **realtime in-app channel** inside P6-05 depends on Q-010.
Whichever answer is chosen, `P6-05` should be split, or its `Bloqué par` cell cleared and its scope
narrowed to email/notification.

---

## 3. The three answers, and what each one costs

### Option A — Deferred: notifications only (no in-app messaging)

| | |
|---|---|
| Schema | No change. Artifact v1.1 stays as approved. |
| Backend | `notifications` module: outbox consumer, channel port, email adapter, preferences check. `messaging` package stays empty. |
| Clients | No conversation screen. Booking detail shows state and a "contact" action under a product rule. |
| Effort | ~2 days (`P6-05` as planned). No new infrastructure. |
| New decisions required | None (a contact-visibility rule may be needed, but it is small). |
| Main risk | Contact moves off-platform (phone/WhatsApp). Since `phone_e164` is **mandatory at registration**, this is already possible today — deferring does not create the risk, it stops hiding it. |
| Secondary risk | Disputes (Q-006) lose written in-app evidence. Mitigated by the evidence-upload path of DISP-001/002, which exists independently. |

### Option B — Included, minimal: text only, one thread per booking, REST + polling

| | |
|---|---|
| Schema | New tables (`conversation`, `message`), i.e. artifact **v1.2** + a new ADR. New migration `V005`. |
| Backend | `messaging` module: send/list, pagination, "participants of this booking only" authorization (BOLA is the real risk here), outbox event to notify. |
| Clients | One thread screen per booking. Polling, no WebSocket. |
| Effort | ~8 days backend + ~3 days mobile + ~1 day admin (report/read). |
| New decisions required | Retention duration, who may initiate (client only? both?), abuse/report policy, attachment policy (excluded here). |
| Main risk | Moderation: an open text channel between strangers needs a report path and a retention rule **before** opening, otherwise the first abuse case has no procedure. |

### Option C — Included, full realtime: WebSocket, attachments, receipts, presence

| | |
|---|---|
| Schema | B + attachments (object storage, ADR-008) + read receipts. |
| Backend | WS endpoint, connection auth, fan-out (Redis pub/sub is allowed as transport only, ADR-007), presence, delivery/read state, moderation tools. |
| Clients | Thread + unread badges + attachments. |
| Effort | ~14–18 days plus operational work. |
| Main risk | Highest: an always-on channel with sticky-session/scaling constraints (ADR-010 forbids Kubernetes for the MVP), a second state store to reconcile, and moderation load. |
| Note | `docs/06-features/messaging/README.md` names WebSocket as the baseline *if* messaging is in scope; it does not make it the MVP shape. |

---

## 4. Recommendation — Option A (deferred), with an explicit revisit trigger

Reasoning, in order of weight:

1. **The gate is documentary, not technical.** No epic, no story, no acceptance criteria exist for
   messaging. The pack forbids implementing unapproved behaviour; including messaging tomorrow
   means writing EPIC-MESSAGING and its stories first, which is more work than the code.
2. **The approved schema deliberately excludes it.** Adding it is a v1.2 schema change plus an ADR
   — legitimate, but it spends the review budget of the MVP on a feature whose demand is unproven.
3. **The MVP already has a contact channel.** Phone is mandatory at registration; a marketplace
   that masks it until acceptance and reveals it after is a complete product for a first release.
4. **The genuine MVP need behind Q-010 is notification, not conversation.** Booking state changes
   must reach both parties; that is `P6-05` minus the realtime channel, and it is blocked by
   nothing.

**Revisit trigger (record it when Q-010 is closed):** open EPIC-MESSAGING — Option B — if the
closed beta shows either (a) a material share of accepted bookings stalling on "how do I reach the
provider", or (b) disputes that cannot be decided for lack of written exchange. Both are
measurable in the beta of `P11-01`; neither requires guessing now.

If the owner's priority is **dispute evidence** rather than convenience, Option B is the right
minimum: it is the smallest scope that produces written evidence, and it does not need WebSocket.

---

## 5. If Option A is accepted — what changes in the repository

1. `OPEN_QUESTIONS.md`: Q-010 → `DECIDED (deferred, `<date>`)`, with the revisit trigger in the
   Impact cell.
2. `docs/06-features/messaging/README.md`: rewritten — out of MVP, why, revisit trigger, and what
   would have to be authored first (epic, stories, schema v1.2, ADR).
3. `requirements/backlog.md`: a line under the messaging area saying it is out of MVP by Q-010, so
   a future reader does not re-litigate it.
4. `NAFA_plan_mise_en_oeuvre.xlsx`: `P6-05` `Bloqué par` → `—`, its label narrowed to
   "Notifications transactionnelles (email)"; `P10-02` unchanged.
5. No migration, no schema change, no new ADR. `apps/backend/.../messaging` keeps its `.gitkeep`.

## 6. If Option B or C is accepted — what has to be authored first

1. An **ADR** for the messaging transport (polling vs WebSocket), retention and attachment policy.
2. A **schema bump to v1.2** of `nafa/db/schema/nafa_postgresql_schema_v1_corrige.sql`, with the
   conversation/message tables and their constraints (participants derived from the booking, not
   supplied by the client).
3. **Stories**: `EPIC-MESSAGING` + `MESSAGING-001` (open/send/list a thread), `MESSAGING-002`
   (report/block), with acceptance criteria including "a non-participant receives 403".
4. Then `V005` migration, module implementation, contract update, BOLA tests.

---

## 7. What this brief does not decide

Even under Option B/C, these stay open and must be answered separately: retention duration and
deletion behaviour (see Q-006 for the dispute side), who may initiate a thread, whether attachments
are allowed and their size/type limits, and whether messages are disclosed in a dispute (and to
whom).

---

## 8. One-line summary

**Recommendation: defer messaging from the MVP (Option A); ship booking notifications now; reopen as
Option B only if beta evidence shows contact or evidence gaps.**
