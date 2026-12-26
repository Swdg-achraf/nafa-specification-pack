# Q-017 — attachments in a conversation: allowed, and with which limits: decision brief

**Status:** DECIDED 2026-12-26 — option **A** of §1.3 is adopted: no attachments in the MVP; see §0.
**Owner:** product owner.
**Bounded by:** ADR-017 (accepted 2026-12-26: first slice is text only, decision 6), ADR-008 (object
storage is separate from relational data), Q-010 (messaging in the MVP, text first), Q-015 and
Q-021 (the 60-day purge and its hold), Q-022 (digest retention, 12 months), Q-018 (dispute
visibility). Open next to it: Q-004 (legal), Q-005 and Q-012 (moderation policy), Q-006 (dispute
evidence policy).

---

## 0. Outcome — DECIDED 2026-12-26

**Option A is adopted: a message in a thread carries no file in the MVP.** The thread stays
text-only, as ADR-017 decision 6 states. No `attachment` table, no upload endpoint and no object
storage are added for messaging in this slice.

- **Reopening conditions (recorded now):** an attachment slice starts only when (a) the moderation
  answer exists (Q-005, Q-012), (b) the legal answer on files and metadata exists (Q-004), and
  (c) object storage is provisioned — preferably once, shared with the dispute evidence path
  (`DISP-001/002`), which needs it anyway.
- **Ready-made rule set kept:** if attachments reopen, the proposal of §1.3 B, §1.4, §1.5 and §1.6
  applies — images only (JPEG, PNG, WebP); 5 MB per file; 3 per message; 10 files / 30 MB per
  booking; types checked on magic bytes; private bucket; short-lived signed URL after the
  booking-membership check; quarantine and antivirus scan; EXIF stripped; deleted with the message
  body at `booking_terminal_at + 60 days`, held by an open dispute; per-file digest to confirm
  under the 12-month rule of Q-022.
- **No engineering change follows:** schema v1.2 keeps no `attachment` table; `Attachment` stays a
  name in the domain and data-model docs only; no `MESSAGING-010` story is created.
- Still open next to this answer: the moderation policy (**Q-005**, **Q-012**), the legal basis
  (**Q-004**), the dispute evidence policy (**Q-006**).

The rest of this brief is kept as the record of what was weighed.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-017 | Messaging |** Are attachments allowed, and with which size, type and storage limits
> (ADR-008)?

Four decisions are hidden in that one row:

1. **whether** a message may carry a file in the MVP at all;
2. **what** may be attached — which file types, and how large, and how many;
3. **where** the file lives and who may fetch it (storage, access, scanning);
4. **how long** it lives and what a purge or a dispute does to it.

### 1.2 What the pack and the code already fix

- **ADR-017 decision 6 (accepted 2026-12-26):** "the first slice is text only. No attachments, no
  read receipts, no typing indicators, no presence. Attachments would require the ADR-008 path and
  a moderation answer; they are a later slice, not a hidden part of this one."
- **ADR-008 (approved):** files are separated from transactional relational data — a file goes to
  object storage, the row in PostgreSQL keeps only a reference and its description.
- `docs/02-architecture/infrastructure.md`: S3-compatible object storage is **optional, and only
  when a feature needs it**. Nothing in the stack includes it today.
- **Q-010 (decided 2026-11-16):** free text in the MVP; attachments are a separate question,
  "excluded here".
- **Retention (Q-015, Q-021, Q-022):** the server copy of a message is purged 60 days after
  `booking_terminal_at`, held while a dispute is open; a digest survives 12 months after the purge.
  None of these rules was written with a file in mind.
- **Visibility (Q-018):** messages are visible to support only while a dispute is open.
- **Named but not built:** `Attachment` appears in `docs/03-domain/domain-model.md` and
  `docs/04-data/entities.md`, and `messaging` owns "conversations, messages and attachments
  metadata" in `docs/02-architecture/backend-modules.md`. No `attachment` table, no upload
  endpoint, no object storage client and no file storage configuration exist in the code
  (migrations stop at `V004`; the messaging schema v1.2 is not written).
- **A second, separate file path exists in the plan:** dispute evidence (`DISP-001/002`). It also
  needs object storage, but its retention and access rules are Q-006, not Q-017.

So the real question is: **does a thread stay text-only for the MVP, or does a photo become part of
what a client and a provider exchange** — and if the second answer wins, under which guardrails?

### 1.3 Sub-decision 1 — is a file allowed in a thread?

| | Rule for the MVP | Assessment |
|---|---|---|
| **A** | **No attachments in the MVP.** The thread stays text-only, as ADR-017 decision 6 states. The question is answered "not now", with the conditions written down for a later slice | Nothing to build, no new infrastructure, no moderation gap. A photo of the gate or the broken tap is useful, but a phone call and a dispute evidence upload already cover the urgent needs (Q-010 §1.2) |
| **B** | **Images only** (JPEG, PNG, WebP) | The real use case: show a gate, a meter, a leak. Narrow enough to scan, limit and describe. Still needs storage, scanning, EXIF removal and a purge rule for files |
| **C** | **Images and PDF documents** | Adds invoices and quotes, i.e. a second family of content to scan and moderate. More surface for less value in a thread that lasts until the booking ends |
| **D** | Any file type | Rejected: executables, archives, HTML/SVG (script carriers), office files with macros. An open file drop between strangers needs a full moderation team |

### 1.4 Sub-decision 2 — limits (only if B, C or D is chosen)

The limits are product values, configured, not constants in the code:

- **allow-list of types**, checked on the **file's actual bytes** (magic number), never on the
  name or the declared type; anything not on the list is refused;
- **size per file** — proposed: **5 MB**;
- **files per message** — proposed: **3**;
- **total per booking** — proposed: **10 files or 30 MB**, whichever comes first — the booking is
  the natural quota, because it is also the unit of retention;
- a **small preview** may be generated server-side; the client does not trust a provider's
  thumbnail.

Whatever the numbers, the decision is that they are **configuration**, so they can change without
a migration.

### 1.5 Sub-decision 3 — where the file lives and who may read it

If a file is allowed, these shapes follow from ADR-008, ADR-017 and the existing architecture; they
are not product choices of their own:

1. **Object storage, not PostgreSQL.** The file goes to a **private bucket**; the `attachment` row
   holds id, message id, storage key, declared type, verified type, size, digest and timestamps.
   A blob column in the database is not an option.
2. **No public URL, ever.** A file is fetched through a **short-lived signed URL** issued only
   after the same check as the thread: membership derived from the booking (ADR-017 decision 4).
   A URL that leaks is unusable once it expires.
3. **Scan before it is available.** A file is quarantined until an antivirus scan passes; an
   infected or unreadable file is refused and never shown to the other party.
4. **Strip metadata** (EXIF and GPS in particular). A photo of a home can carry its exact
   coordinates; that is personal data under Q-004, and the recipient does not need it.
5. **Serve it so it cannot execute.** Download with a neutral content type and
   `Content-Disposition: attachment`, no inline rendering of anything active.
6. **A new infrastructure dependency** (S3-compatible object storage, its bucket policy, its
   lifecycle) that the MVP does not run today; `docs/02-architecture/infrastructure.md` allows it
   only when a feature needs it. This cost is paid once, ideally for both messaging attachments and dispute evidence.

### 1.6 Sub-decision 4 — retention, dispute and verification

If a file is allowed, it should follow its message, not a second clock:

- the file is **deleted at the same moment as the message body** — `booking_terminal_at + 60
  days` — and an **open dispute holds that deletion** until it is resolved (Q-021), exactly like
  the body;
- the `attachment` row may survive the file as metadata (it is the row that proves what was sent),
  with the same 12-month horizon and the same hold as the message digest (Q-022);
- **verification:** ADR-017 decision 9 covers the **body**. Extending it to a file means the
  attachment row stores its own **content digest** (SHA-256 of the bytes, keyed like the message
  digest) and the verification endpoint answers `match` / `mismatch` / `unknown` **per file**,
  under the same rules. That extension is a decision of its own to confirm, not a silent
  consequence — say "yes" or "not now";
- **client copy:** Q-020 lets the client keep an encrypted copy of the thread with a lifetime the
  user picks. Whether the client also keeps the files, and under which setting, is the same rule;
  it does not change the server clock.

### 1.7 What Q-017 is **not**

| Not this question | Where it is decided |
|---|---|
| The moderation policy: grounds, report path, what happens to a reported file | **Q-005**, **Q-012** — open; ADR-017 decision 6 requires this answer before any attachment |
| Whether a photo or a digest is personal data, and the legal basis | **Q-004** — open |
| Which files a dispute may use as evidence, and for how long | **Q-006** — open |
| The dispute evidence upload path (`DISP-001/002`) | **EPIC-DISP**, Q-006 and Q-012 |
| Purging message bodies, holding them for a dispute, digest lifetime | **Q-015**, **Q-021**, **Q-022** — decided |
| Whether messaging is in the MVP | **Q-010** — decided |
| Conversation lifecycle | **Q-016** — decision brief requested |

### 1.8 Why the answer is not obvious

- **Attachments are the riskiest object in the chat.** A text message is scanned by nothing; a file
  can carry malware, illegal images or harassment material that a support team must see and act
  on — and the moderation answer (Q-005, Q-012) is open. ADR-017 decision 6 says so explicitly.
- **A file is harder to keep than a text.** It lives in a different store, needs scanning, EXIF
  removal, signed URLs and its own deletion job; the 60-day purge and the dispute hold were
  written for rows, not for objects.
- **The evidence chain changes.** The digest of ADR-017 decision 9 covers the text. A party who
  presents a photo needs the same `match` / `mismatch` / `unknown` answer to be meaningful, or the
  attachment is verifiable by nobody after the purge.
- **The value is real but small in a first slice.** The journeys of Q-010 §1.2 are met by text:
  the gate code, the delay, "the invoice is missing" — and a formal dispute already has its own
  evidence path.
- **Doing it badly is worse than not doing it.** A file drop with no scan, no size limit and no
  purge rule would be built once and then defended.

### 1.9 Recommendation

1. **Option A — the thread stays text-only for the MVP.** ADR-017 decision 6 is not reopened; no
   attachment table, no upload endpoint, no object storage is added for messaging in this slice.
2. **Write the reopening conditions down:** an attachment slice starts only when (a) the
   moderation answer exists (Q-005, Q-012), (b) the legal answer on files and metadata exists
   (Q-004), and (c) object storage is provisioned — preferably once, shared with the dispute
   evidence path (`DISP-001/002`), which needs it anyway.
3. **Keep the ready-made rule set in this brief** (§1.3 B, §1.4, §1.5, §1.6) so that the later
   slice starts from a written proposal instead of a blank page.

If the owner wants photos in the MVP instead, **option B** is the defensible choice: images only,
5 MB per file, 3 per message, 10 files / 30 MB per booking, types checked on magic bytes, private
bucket, short-lived signed URL after the booking-membership check, quarantine and antivirus scan,
EXIF stripped, deleted with the message body at `booking_terminal_at + 60 days`, held by an open
dispute, and — to confirm — a per-file digest in the 12-month rule of Q-022.

### 1.10 What changes when it is answered

- **If A (recommended):** `OPEN_QUESTIONS.md` Q-017 → `DECIDED (date)`, "not in the MVP; reopening
  conditions recorded"; the messaging README "Still open" loses Q-017; `ADR-017` decision 6 stays
  as written (the brief becomes its record); no schema change; the execution dossier and the
  workbook note that Q-017 no longer blocks anything in the MVP.
- **If B/C/D:** the same register and README updates, **plus** an amendment to ADR-017 decision 6
  (it explicitly excluded attachments), a new `MESSAGING-010` backlog story with acceptance
  criteria from §1.4–§1.6, an `attachment` table in schema v1.2 (ADR-008), an object-storage
  provisioned in `infrastructure.md` and the compose stack, and a decision on the per-file digest.
- Either way, `requirements/backlog.md` records the answer on `EPIC-MESSAGING`.
- Still open next to this answer: the moderation policy (**Q-005**, **Q-012**), the legal basis
  (**Q-004**), the dispute evidence policy (**Q-006**).

---

## 2. Restated so it can be answered

> **Q-017:** may a message in a thread carry a file in the MVP (no / images only / images and PDF
> / any file)? If yes, which limits (size, count, quota), and does the thread stay text-only until
> the moderation and legal answers exist?

One answer is enough:

1. **Attachments in the MVP** — none / images only / images + PDF / any: __________
2. **If yes** — size, count, quota, and per-file digest extension: __________

---

## 3. One-line summary

**Recommendation: keep the thread text-only for the MVP (option A), write down the conditions to
reopen it, and keep the ready-made rule set for a later images-only slice.**
