# Q-004 — Burkina Faso regulatory and privacy obligations for NAFA: decision brief

**Status:** DECIDED 2026-12-26 — all recommendations are adopted; see §0. This brief is not legal advice.
**Owner:** product owner, with a Burkina Faso legal counsel.
**Bounded by:** Q-003 (KYC/KYB level), Q-006 (dispute evidence), Q-015 / Q-021 / Q-022
(retention, decided), Q-008 (hosting provider and region), Q-001 / Q-002 (payment provider and
escrow), Q-010 and Q-017 (messaging: text only), AUTH-001 (account deletion), ADR-008, ADR-017.

---

## 0. Outcome — DECIDED 2026-12-26

All recommendations are adopted:

- **Entity and local presence — C:** the build and the specs stay **entity-neutral**; the operating
  entity and any local representative are decided **with counsel before production launch**, before
  contracts and ARCOD filings.
- **Hosting and transfers — A:** **hosting outside Burkina Faso is allowed** (subject to Q-008),
  with an **ARCOD prior authorisation** for the transfer as a launch gate, confidentiality and
  reversibility clauses and encryption; no sensitive data and no identifying health data go
  abroad.
- **Retention and deletion — A:** the pack's numbers are confirmed as **configured defaults,
  pending the legal note**: active thread 24 months after the last message; server purge at
  `booking_terminal_at + 60 days` with a dispute hold (Q-015, Q-021); digest 12 months after the
  purge (Q-022); access audit at least 12 months; account deletion per AUTH-001 (option A for v1,
  anonymisation with salted `phone_hash` — option C — as the target once counsel confirms);
  financial and accounting records per the accounting rule counsel confirms, never routinely
  deleted.
- **Controls before go-live — A:** the nine controls of §1.6 are **launch gates of the MVP**:
  processing register; ARCOD formalities (declarations, transfer authorisation, profiling/AI
  authorisation or opinion for the Trust Score V1 and the AI-assisted dispute processing); impact
  assessment before enabling them; DPO designation decision; breach notification runbook and
  register (48 hours); data-subject rights path (2 months at most, including contestation of
  automated reasoning); processor contracts; human validation of automated outcomes; consent and
  legal-basis wording.
- **Legal note — commissioned:** a Burkina Faso legal note is the written answer to Q-004 and a
  production-launch gate; it must confirm the entry-into-force calendar, the ARCOD procedure and
  every point marked "to confirm" in this brief. It must also cover the **tax and invoicing
  treatment of the NAFA commission** (Q-007, decided 2026-12-26: the provider pays, 10 % global
  default with an optional per-category override; `commission_amount` is the total kept by NAFA,
  taxes included if any — VAT rate, invoice issuer and accounting entries for the commission and
  for refunds to confirm).
- Nothing here is legal advice: the brief compiles public sources dated 2026-12-26; counsel
  confirms before launch.

The rest of this brief is kept as the record of what was weighed.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-004 | Compliance |** Which Burkina Faso regulatory and privacy obligations apply to NAFA's
> operating entity and data flows?

The question carries four things at once: which texts apply to NAFA; what they require before and
after a go-live; which choices belong to the owner (entity, hosting, retention); and which controls
engineering must build, and when.

### 1.2 The law changed in 2026 — read this before any compliance text

Two texts adopted on 3 August 2026 replace the framework the pack was written under:

| Text | What it does | Key dates |
|---|---|---|
| **Loi n° 037-2026/ALP** on the protection of natural persons in the processing of personal data | Replaces **loi n° 001-2021/AN of 30 March 2021** (art. 68). Gives controllers **six months from entry into force** to comply (art. 67) | Adopted 3 Aug 2026; promulgated by **décret n° 2026-1034/PF of 22 September 2026** |
| **Loi organique n° 038-2026/ALP** creating **ARCOD** (Autorité de régulation de la communication et du traitement des données à caractère personnel) | Merges the **CIL** and the **CSC** into one regulator; pending files stay with CIL/CSC until ARCOD is operational (art. 72) | Same dates; president named 16 Oct 2026, ten councillors sworn in 4 Dec 2026 |

The sources consulted do not confirm the Journal officiel publication date, nor that all implementing
decrees (formalities, DPO, design guarantees) are published. **Counsel must confirm the
entry-into-force calendar and the current filing procedure with ARCOD.** Any compliance note that
still describes only the CIL procedure is out of date.

### 1.3 What law 037-2026/ALP requires (as reported by the sources of §1.11)

| Topic | Rule | Articles |
|---|---|---|
| Scope | Applies to a controller established in Burkina Faso, and to a foreign controller or processor that targets persons in Burkina Faso (offer of goods or services, monitoring, profiling, geolocation, an app or platform accessible in the country). A foreign actor designates a **local representative** when the nature, scale or purpose of the processing justifies it | 1–3 |
| Legal bases | **Prior consent** as the principle, with exceptions: contract or pre-contractual measures, legal obligation, vital interests, legal claims, public interest or an authority's instruction. **No general "legitimate interest" exception was found** | 11 |
| Prior formalities | Normal **declaration** (general rule), simplified declaration where the Authority's norm provides, an **opinion**, or an **authorisation**. Authorisation is required in particular for private genetic or biometric data, file interconnection, the national identification number, some **profiling or predictive AI processing**, and **any transfer abroad**. Forms and conditions come by regulation | 34–40 |
| DPO | A data protection officer is designated when the nature, scope or purpose justifies it (public bodies, large-scale processing) | 33 |
| Impact assessment | Required for high-risk processing, in particular large-scale biometric, health or minors' data, systematic large-scale monitoring of public spaces, and large-scale **AI or profiling**; the result goes to the Authority, which decides to authorise or not | 28 |
| Breach notification | **Notification to the Authority within 48 hours of discovery** when the breach may create a risk for rights and freedoms; individual information when the risk is high. Failure: 500,000–3,000,000 FCFA or 2% of turnover (4% repeat) | 24, 63 |
| Data-subject rights | Information, access, **contestation of the reasoning used**, opposition, rectification, updating, locking or deletion, right to be forgotten and portability in the cases the law lists. A rectification or deletion must be passed on to recipients and justified **within two months at most** | 13–19 |
| Retention | Limited to what the purpose requires; longer keeping only for archives, history, statistics or research under guarantees, or where a text authorises or requires it | 8, 32 |
| Transfers and location | **Prior authorisation** (arts. 37, 46), an adequate protection level, confidentiality and reversibility clauses and security measures including encryption; derogations exist (specific informed consent, contractual necessity, Authority authorisation — art. 48). Sensitive data are in principle not transferred; **identifying health data must be hosted in Burkina Faso** unless derogated. **No general rule was found that requires all data to be hosted in Burkina Faso** | 46–48 |
| Sanctions | The Authority can stop a processing, lock data, withdraw an authorisation, order erasure. Fines vary: missing formalities 1–5 M FCFA (+1%, then 2% of turnover); security failure 1–10 M (+2%, then 4%); diversion of purpose or unlawful collection 5–100 M (+3%, then 6%); unlawful sensitive processing 10–100 M (+3%, then 6%) | 49–50, 54–64 |
| Minors | **No stand-alone digital age of consent was found.** Do not assume a European age (13, 15 or 16). Minors appear as a risk criterion and through their legal representative | 28 et al. |

Not found in the sources: a general data or declaration tax; an automatic obligation for a foreign
company to incorporate in Burkina Faso (the local-representative rule is conditional).

### 1.4 Other texts that touch the platform

| Text | What it requires from NAFA | Link |
|---|---|---|
| **Loi n° 045-2009/AN of 10 Nov 2009** — electronic transactions and e-signature | Publish the information the law requires on the service provider (identity, establishment, authorisation where relevant) and clear transaction information; e-signature rules if NAFA relies on one | Terms, checkout, provider profiles |
| **Loi n° 016-2017/AN of 27 Apr 2017** — consumer protection and competition | Information, price display and invoicing rules | Catalogue, booking, receipts |
| **Loi n° 014-2024/ALT of 9 Jul 2024** — information-systems security; decrees of 30 Jul 2026 on periodic audits and accredited auditors | Security obligations for in-scope entities; confirm whether NAFA is in scope | Security policy, audit schedule |
| **Loi n° 046-2024/ALT of 30 Dec 2024** — AML/CFT; **CENTIF** | Customer due diligence, record keeping and suspicious-transaction reports for subject entities; a marketplace is not automatically subject — its status depends on what it does with funds | Q-001, Q-002, Q-003 |
| **BCEAO Instruction n° 001-01-2024 (23 Jan 2024)** — payment services in the UMOA; **Instruction n° 003-03-2025 (18 Mar 2025)** — KYC | Providing payment services professionally needs a licensed status; a platform that only connects through a licensed operator must not receive, hold or transfer funds itself without legal analysis | Q-001, Q-002 |
| **Code pénal (loi n° 025-2018/AN of 31 May 2018)** | Computer-offence provisions apply (fraud, misuse of data) | Security, log retention |

### 1.5 What the pack already fixes

- **Privacy by design** is a project principle (`docs/00-project/principles.md`), and data
  minimisation is a product rule (`docs/01-product/business-rules.md`).
- Messages: text only (Q-017), stored on client and server, server copy purged at
  `booking_terminal_at + 60 days`, suspended by an open dispute (Q-015, Q-021), digest kept 12
  months after the purge (Q-022), visible to support only on an open dispute (Q-018); encryption at
  rest, not end to end (ADR-017).
- Account deletion: the phone stays reserved for v1; anonymisation with a salted `phone_hash`
  **is explicitly deferred to Q-004** (AUTH-001, D4).
- Hosting, region, RTO/RPO: Q-008, Q-009 (open).
- Payment provider, escrow, KYC level: Q-001, Q-002, Q-003 (open).
- Administration roles and moderation: Q-012, Q-005 (open).
- `docs/04-data/database.md` already requires retention, deletion and anonymisation rules before
  production launch for identity, location, message attachments (none in the MVP), dispute evidence
  and audit data.

### 1.6 The choices the owner actually has in Q-004

Three choices are product or company choices. The rest is a legal answer that counsel must write.

#### Sub-decision 1 — operating entity and local presence

| | Choice | Assessment |
|---|---|---|
| **A** | **Burkina Faso operating entity** | Simplest with ARCOD, the payment provider (Q-001, Q-002) and a local team; costs incorporation, accounting and tax |
| **B** | **Foreign entity, with a local representative where law 037 requires it** | No incorporation now; the representative is conditional; the e-transactions law still requires identifiable provider information; payment and KYC questions get harder |
| **C — recommended** | **Decide with counsel before production launch; keep the build and the specs entity-neutral until then** | Nothing in the MVP code depends on the entity; the choice must be made before contracts and ARCOD filings, not invented by engineering |

#### Sub-decision 2 — hosting and transfers abroad

| | Choice | Assessment |
|---|---|---|
| **A — recommended** | **Hosting outside Burkina Faso is allowed** (subject to Q-008 provider and region), with **ARCOD prior authorisation** for the transfer as a launch gate, confidentiality and reversibility clauses, encryption at rest and in transit, and a return path | Usual managed-cloud options; one more filing in the launch checklist; no sensitive data and no identifying health data go abroad |
| **B** | **All data stay in Burkina Faso** | Aligns with the stated national-hosting direction; restricts the Q-008 provider choice and raises cost and disaster-recovery questions; law 037 does not require it in general |

#### Sub-decision 3 — retention and deletion defaults

| | Choice | Assessment |
|---|---|---|
| **A — recommended** | **Confirm the pack's numbers as configured defaults, pending counsel**: active thread 24 months after the last message; server purge at `booking_terminal_at + 60 days` with a dispute hold (Q-015, Q-021); digest 12 months after the purge (Q-022); access audit at least 12 months; account deletion per AUTH-001 (option A for v1, **anonymisation with salted `phone_hash`, option C, as the target once counsel confirms**); financial and accounting records kept per the rule counsel confirms, never routinely deleted | Keeps the decided rules; the numbers live in configuration, so a legal floor or ceiling changes them without a migration |
| **B** | Different numbers now | Nothing in the sources consulted supports a different number today; changing them now would be guessing |

#### Sub-decision 4 — compliance controls built before go-live

| | Choice | Assessment |
|---|---|---|
| **A — recommended** | **Adopt the list below as launch gates of the MVP** | Makes Q-004 executable instead of a document; most items are small against the risk and the fines |
| **B** | Only a privacy notice and account deletion now; the rest at launch | Less work now; a breach inside the 48-hour window would be handled without a runbook |
| **C** | Nothing until counsel's note arrives | Accepts that the build may need rework; the note has no date |

The list of option A:

1. **Processing register** — one entry per purpose (account, booking, payment, messaging, trust
   score, reviews, dispute, audit/security, fraud), with basis, retention and recipients.
2. **ARCOD formalities** before go-live — declaration per processing; authorisation for any transfer
   abroad; authorisation or opinion for **profiling or predictive AI** (Trust Score V1) and, to
   verify, for the **AI-assisted dispute processing** (Q-006); forms confirmed with the Authority.
3. **Impact assessment** before enabling the Trust Score V1 and the AI-assisted dispute processing
   (high-risk profiling or AI under art. 28).
4. **DPO designation assessment** — a recorded decision: designated or not, and why.
5. **Breach notification runbook** — detect, qualify, notify ARCOD within 48 hours, inform users
   when the risk is high, keep a breach register.
6. **Data-subject rights path** — privacy notice at registration; access, rectification, deletion,
   portability where applicable, **contestation of automated reasoning**; answer within two months
   at most; pass corrections on to recipients.
7. **Processor contracts** — confidentiality, security, reversibility and a sub-processor list
   (hosting, email/SMS, payment provider, Keycloak host if external).
8. **Human validation of automated outcomes** — already the pack rule for disputes; keep the Trust
   Score reasoning explicable and contestable.
9. **Consent and legal-basis wording** — per purpose; marketing and notification preferences
   separate (NOTIF-002); counsel confirms where consent is needed.

### 1.7 What Q-004 is **not**

| Not this question | Where it is decided |
|---|---|
| KYC/KYB level per provider category, and who verifies | **Q-003** — open |
| Which Mobile Money providers, and which escrow mechanism is lawful | **Q-001**, **Q-002** — open |
| Evidence retention, reviewer authority and escalation SLA for disputes | **Q-006** — open |
| Hosting provider and region | **Q-008** — open |
| Administration roles and permissions | **Q-012** — open |
| Retention of message bodies and digests | **Q-015**, **Q-021**, **Q-022** — decided; Q-004 can set the legal floor or ceiling |
| Whether attachments are allowed | **Q-017** — decided (none in the MVP) |
| Transport, sequencing and digest scheme of messaging | **ADR-017** — accepted |

### 1.8 Why the answer is not obvious

- **The framework changed in 2026.** A compliance plan written against law 001-2021 or the CIL
  alone is obsolete.
- **The regulator is new.** ARCOD was sworn in on 4 December 2026; its filing forms and application
  texts are not all confirmed published. Plan a filing path; do not assume it.
- **Fines scale with turnover** (1% to 6%, depending on the breach), and the **48-hour** breach
  notice is short for a small team without a runbook.
- **Profiling and AI are named.** The Trust Score V1 and the AI-assisted dispute processing are not
  neutral features under this law: impact assessment and possibly prior authorisation.
- **No general "legitimate interest" basis was found.** Any pack rule that assumed it must be
  verified by counsel.
- **Transfers are authorised, not free.** Hosting in the EU is possible, but only with a prior
  ARCOD authorisation and clauses; Q-008 must carry that constraint.
- **Sensitive data stay in the country.** No sensitive data and no identifying health data go
  abroad; Q-017 (no attachments) keeps photos and their EXIF out of the thread, which helps.
- **Not legal advice.** This brief compiles public sources dated December 2026. Counsel must confirm
  every point, and the Journal officiel date, before launch.

### 1.9 Recommendation

1. Take **law 037-2026/ALP and ARCOD** as the governing framework (the 001-2021/CIL texts are
   repealed) and commission a **Burkina Faso legal note** as the written answer to Q-004; the note
   is a production-launch gate.
2. Choose **sub-decision 1 option C** (entity-neutral build, decision with counsel), **sub-decision
   2 option A** (hosting abroad allowed only with a prior ARCOD authorisation and clauses),
   **sub-decision 3 option A** (confirm the pack's retention numbers as configured defaults; move
   AUTH-001 to anonymisation + `phone_hash` once counsel confirms), and **sub-decision 4 option A**
   (the nine controls are launch gates).
3. Keep every retention number in configuration, not in a migration: Q-004 and counsel can change
   it without a schema change.

### 1.10 What changes when it is answered

- `OPEN_QUESTIONS.md`: Q-004 → `DECIDED (date)`, with the choices and the legal-note status
  recorded; the "what each question blocks" row becomes `— (decided)` where it applies.
- `docs/04-data/database.md`: the retention table is filled with the confirmed numbers and the
  anonymisation rule; `docs/01-product/business-rules.md` Privacy section gains the confirmed rules.
- `docs/02-architecture/security.md`: breach notification (48 h), rights path (2 months), register
  and impact assessments; `docs/02-architecture/infrastructure.md` and Q-008: transfer constraint.
- `docs/06-features/authentication/auth-001-registration-decision.md`: D4 option C (`phone_hash`,
  schema change) if counsel confirms anonymisation.
- `requirements/backlog.md`: the compliance items are recorded (register, declarations, impact
  assessment, DPO, breach runbook, rights path, processor contracts) and `P9-04` / `P3-07` leave
  `blocked by Q-004` where the legal answer was the only blocker.
- Execution dossier and workbook: Q-004 row and P9-04 updated.
- Still open next to this answer: Q-001, Q-002, Q-003, Q-005, Q-006, Q-008, Q-011, Q-012, Q-016.
  Q-004 gives the legal floor; Q-006 gives the dispute-side ceiling.

### 1.11 Sources consulted (2026-12-26)

- Loi n° 037-2026/ALP and décret n° 2026-1034/PF: legiburkina.gov.bf (document 01a1537f…,
  visualiser); cil.bf (décret page, page_id=1027).
- Loi organique n° 038-2026/ALP and décret n° 2026-1035/PF: legiburkina.gov.bf (document 01a14ef5…,
  download); cil.bf (page_id=1027).
- ARCOD appointments: gouvernement.gov.bf (nomination of the president); burkina24.com, 4 Dec 2026
  (swearing-in).
- Status report Burkina Faso, edition 2026-12-20:
  corpus.data-landscapers.io/reports/BFA/BFA-status-2026-12-20.pdf.
- Loi n° 045-2009/AN: mdenp.gov.bf (PDF).
- Loi n° 016-2017/AN: legiburkina.gov.bf (décret 2017-0401/PRES).
- Loi n° 014-2024/ALT: assembleenationale.bf (PDF).
- Loi n° 046-2024/ALT: assembleenationale.bf (PDF); CENTIF guidelines.
- BCEAO instructions 001-01-2024 and 003-03-2025: bceao.int (PDFs).
- Repealed text, for history only: loi n° 001-2021/AN and the CIL declaration page (cil.bf).

---

## 2. Restated so it can be answered

> **Q-004:** which Burkina Faso rules apply to NAFA's entity and data flows, and which of them enter
> the MVP build now?

One line per choice:

1. **Operating entity and local presence** — A (Burkina Faso entity) / B (foreign entity + local
   representative) / C (counsel before launch, entity-neutral build): __________
2. **Hosting and transfers abroad** — A (abroad with ARCOD prior authorisation) / B (all data in
   Burkina Faso): __________
3. **Retention and deletion defaults** — A (confirm the pack's numbers, `phone_hash` once counsel
   confirms) / B (different numbers, state them): __________
4. **Controls before go-live** — A (the nine controls are launch gates) / B (minimum now) / C (wait
   for counsel): __________
5. **Legal note** — commissioned / not now: __________

---

## 3. One-line summary

**Recommendation: adopt law 037-2026/ALP and ARCOD as the governing framework, commission a
Burkina Faso legal note, keep the build entity-neutral, allow hosting abroad only with a prior
transfer authorisation, confirm the pack's retention numbers as configuration, and treat the nine
controls — register and formalities, impact assessment for the Trust Score and the dispute AI, DPO
assessment, 48-hour breach runbook, 2-month rights path, processor contracts, human validation — as
launch gates.**
