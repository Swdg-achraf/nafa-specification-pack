# Q-020 — client-side message retention: decision brief

**Status:** DECIDED 2026-11-16 — the recommendation of §1.7 is adopted; see §0.
**Owner:** product owner.
**Bounded by:** Q-015 (the server copy and its 60-day purge), Q-021 (that purge is suspended while
a dispute is open), Q-004 (any legal floor or ceiling).

---

## 0. Outcome — DECIDED 2026-11-16

The recommendation in §1.7 is adopted as written:

- **default: no expiry** — a user keeps their own history until they say otherwise;
- **"never" is available**, and it is the default;
- **the clock runs from the last message of the thread**, not from the booking's end, and the UI must
  say so in those words;
- picker: **1 day, 2 weeks, 3 months, 1 year, never**;
- a short choice must warn that the server copy is also gone after 60 days, so the thread is lost
  for good — including for a later dispute.

Engineering consequences: `MESSAGING-006` gains these as acceptance criteria. The setting lives on
the device: **no migration, no schema change**. The server cannot verify a device deletion and must
not report it as a server fact.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-020 | Messaging |** What is the default local retention period, which values may the user pick,
> and may expiry be disabled?

Three decisions are hidden in that one row:

1. **a default** — what happens to a user who never opens the setting;
2. **a list of values** — what the picker offers;
3. **a right to refuse expiry** — whether "never delete" is an option at all.

### 1.2 Where this choice sits, after Q-015 and Q-021

The server keeps a copy for **60 days after the booking reaches a terminal state**, suspended while
a dispute is open, then deletes it. After that deletion, **the device copy is the only one left**.

So this is not a cosmetic preference: it decides whether a user still has the record of a job, a
price, a promise or an insult two months later. The setting is the *only* thing standing between a
user and the permanent loss of their own history.

### 1.3 What each sub-decision changes for a user

| Sub-decision | What it decides in practice | The trap |
|---|---|---|
| **Default** | What happens to the majority who never change a setting | A short default deletes things the user never chose to delete — it reads as a bug, not a policy |
| **Values** | The picker: 1 day, 2 weeks, N months | The clock is ambiguous: from the last message? from the booking's end? from the moment the setting was chosen? Three different behaviours, one label |
| **Refusing expiry** | Whether "never" exists | If it does not, a user who wants to keep evidence of a problem has no way to do so — and after J+60 there is no server copy to fall back on |

**The clock matters as much as the duration.** "2 weeks" measured from the last message of the
thread means an active conversation never expires; measured from the booking's end it can delete a
thread that is still being used. The two are not interchangeable and only one can be written in the
UI without lying.

### 1.4 What it is **not**

| Not this question | Where it is decided |
|---|---|
| The server's 60-day purge, and its suspension during a dispute | **Q-015**, **Q-021** — decided |
| A legal minimum or maximum retention | **Q-004** — it can override anything below |
| Which messages a dispute may use, and for how long afterwards | **Q-006**, **Q-018** |
| Attachments, if they ever exist | **Q-017** |
| Deletion of the account itself | **Q-015** (the account recovery case) |
| Where the messages are stored and how they are encrypted | **Q-015**, ADR-017 |

### 1.5 Why the answer is not obvious

- **A default is a decision made on behalf of users who never see it.** Choosing "1 day" as the
  default means silently destroying a year of exchanges for everyone who ignores settings.
- **The two retentions are not independent.** A user who picks "delete after 2 weeks" on the device
  and loses a dispute at month 3 has no copy anywhere: the server one is gone at J+60, theirs at
  J+14. Nothing in the UI makes that connection for them unless we write it.
- **Indefinite retention has a cost too**: on the low-end devices this product targets, "keep
  everything forever" is a storage bill the user did not ask for.
- **The deletion is unverifiable.** It happens on the device; the server cannot confirm it, cannot
  audit it, and must not report "deleted" as a server fact. Any claim to the contrary is a promise
  the system cannot keep.

### 1.6 Options

| | Default | Picker | Refuse expiry? | Assessment |
|---|---|---|---|---|
| **A** | Never expires | 1 day, 2 weeks, N months, **never** | Yes | Safest for the user's own record; the device copy is the last survivor, so silence must not delete it. Slight storage cost |
| **B** | 2 weeks | same list, no "never" | No | Balanced on paper, but silently deletes the only remaining copy at J+14 for users who never chose anything, and gives no way to keep evidence |
| **C** | 1 day | same list, no "never" | No | Maximum privacy, maximum surprise: it looks like a data-loss bug on day two |

### 1.7 Recommendation — **A**

1. **Default: no expiry.** The user keeps their own history until they say otherwise. It is the only
   default that never destroys something the user did not choose to destroy, and it is consistent
   with Q-018 ("a user always sees the messages they exchanged").
2. **Picker: 1 day, 2 weeks, 3 months, 1 year, never.** Your three values plus the two that keep the
   list usable beyond a quarter.
3. **"Never" is available, and is the default** — so refusing expiry is not a special case, it is
   the resting state.
4. **The clock runs from the last message in that thread**, not from the booking's end, because
   conversations outlive the job they were about. It must be said in the UI in those words.
5. **A short choice must carry a warning that names the consequence**: after 60 days the server copy
   is also gone, so a short device retention means the thread is lost for good — including for a
   later dispute.

Points 2 to 5 are engineering shapes that follow from your three values; only the default and the
"never" right are product decisions. If you prefer a stricter product line (no "never"), that is a
legitimate answer — it just has to be said, because it removes the user's ability to keep evidence.

### 1.8 What changes when it is answered

- `MESSAGING-006` gains its acceptance criteria (default value, the list, the clock, the warning).
- Nothing changes server-side: **no migration, no schema change**, the setting lives on the device.
- The tests are client-side only, and the server must not claim knowledge of a device deletion.
- `docs/04-data/database.md` and the schema are untouched by this answer.

---

## 2. Restated so it can be answered

> **Q-020:** when a user has never touched the setting, after how long does the app delete its own
> copy of a conversation (never / 1 day / 2 weeks / N months)? Which values may they choose instead?
> And may they choose "never"?

Three answers, one line each — that is the whole decision.
