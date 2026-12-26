# Q-003 — KYC/KYB level per provider category and who verifies: decision brief

**Status:** DECIDED 2026-12-26 — all five recommendations adopted (ladder A, verifier A, display A, evidence A, fallback A); see §0. This brief is not legal advice.
**Owner:** product owner, with Burkina Faso legal counsel and compliance input.
**Bounded by:** Q-004 (Burkina Faso obligations — decided 2026-12-26: law 037-2026/ALP and ARCOD,
entity-neutral build, retention values configurable, nine controls and the legal note are launch
gates), Q-001 / Q-002 (payment provider and escrow holder — the licensed holder does its own KYC on
NAFA and on the merchants it pays), Q-012 (admin roles — open), Q-005 (Trust Score — open), Q-006
(dispute evidence — open), Q-017 (no attachments in the MVP, object storage not yet provisioned),
AUTH-001 (phone mandatory, activation gated on email verification), PROV-004 (`verification_status`,
`provider_verifications`, `provider_certifications`), plan tasks P3-07 and P9-04.

---

## 0. Outcome — DECIDED 2026-12-26

All recommendations are adopted:

- **Ladder — option A:** **L1 identity** for every provider **before the first booking**;
  **L2 licence/diploma** only for categories whose activity is regulated by law (list fixed by
  compliance with counsel); **L3 KYB** (RCCM, IFU, legal representative, address) for
  registered-business providers; recipients (clients) stay at **L0** (verified phone + email only).
  A provider may create and edit a profile while `PENDING` but is not bookable until `VERIFIED`
  at the level the category requires.
- **Category rule:** each category carries its **required verification level** (and required
  document type when regulated); a regulated category cannot go live until its required document
  type is defined with counsel. The list is fixed by compliance, not engineering.
- **Verifier — option A:** an **eKYC vendor for L1** (document read, liveness, face match,
  sanctions screening) **and a NAFA admin for L2 licences, L3 business files and exceptions**.
  The vendor must cover **CNIB and the new AES biometric card**; written quotes to Smile ID,
  Verita and one or two other vendors. The vendor contract, the processor terms and the **ARCOD
  transfer authorisation** (Q-004) are **launch gates**.
- **Fallback — option A:** if no eKYC contract is signed before launch, **manual NAFA review** by
  an admin covers L1, L2 and L3; the launch is not blocked for lack of a vendor.
- **Public display — option A:** a **badge** ("Identité vérifiée", "Professionnel vérifié",
  "Entreprise vérifiée") and the verification date/category; **never a document or ID number**.
- **Evidence — option A:** private encrypted object storage; the **raw image is deleted after the
  decision** (short configured delay, e.g. 30 days, confirmed with counsel in the Q-004 legal
  note); the result, type, date, reviewer and a reference are kept. Object storage is shared with
  dispute evidence (Q-017 / DISP-001/002).
- **Schema:** unchanged (v1.2). `provider_verifications.verification_type` carries the level/type;
  the required level per category is a category attribute added by a future schema decision when
  `CAT-001` lands. No table is created by this answer.

The rest of this brief is kept as the record of what was weighed.

---

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-003 | Compliance |** What KYC/KYB level is required for each provider category and which
> party performs verification?

The row asks two things:

1. **how much identity or business proof** NAFA asks a provider — before the profile goes live,
   before the first booking, or only for some categories (a doctor's diploma, a driver's licence, a
   hairdresser's CNIB…);
2. **who checks it** — a NAFA administrator reviewing documents, an external identity-verification
   service, the payment institution, or nobody in the MVP.

KYC (Know Your Customer) is the check of a **person**. KYB (Know Your Business) is the check of a
**registered company**. GAFI / CENTIF call both "customer due diligence".

### 1.2 What the pack already fixes

- **Data model v1.2:** `provider_profiles.verification_status` (`UNVERIFIED`, `PENDING`, `VERIFIED`,
  `REJECTED`); `provider_verifications` rows carry `verification_type varchar(60)`, `status`,
  `submitted_at`, `reviewed_at`, `reviewer_id` (a `users` row), `notes`, `evidence_object_key`;
  `provider_certifications` carries a diploma or licence with `issuer`, `reference`, `issued_on`,
  `expires_on`, `status`, `evidence_object_key`. **No level or type vocabulary is encoded** — the
  schema deliberately leaves it open.
- **P3-07:** the status machine and its audit are built without the answer; no `UNVERIFIED →
  VERIFIED` jump without evidence; **collecting evidence is blocked by Q-003**.
- **AUTH-001:** every account has a verified phone and a verified email before activation. That is
  account proof, not identity proof.
- **Q-004 (decided 2026-12-26):** identity documents are personal data under law 037-2026/ALP and
  ARCOD: data minimisation, processing register, legal basis, configured retention, processor
  contracts, **ARCOD prior authorisation for transfers abroad**; no sensitive or identifying health
  data abroad.
- **Q-017 (decided 2026-12-26):** no file in a message thread; object storage is not provisioned
  yet and should be provisioned once, shared with dispute evidence (`DISP-001/002`) — KYC evidence
  would be a **third user** of that storage.
- **Q-002 (decided 2026-12-26):** funds are held by a licensed actor; the holder performs its own
  AML/KYC checks on NAFA as merchant and on payouts. That check does **not** replace NAFA's own
  provider verification.
- **Categories are data (`CAT-001`), not a list in the pack.** No category list exists at this date,
  so "per category" cannot be a fixed table in this brief; it is a **rule** to apply when categories
  are published.

### 1.3 The legal frame (sources in §1.11)

| Text / rule | What it says | What it means for Q-003 |
|---|---|---|
| **Law n° 046-2024/ALT of 30 December 2024** — AML/CFT; **CENTIF** | Customer due diligence (identify, verify from reliable independent sources, risk-based, keep records) applies to **financial institutions** and to the listed **designated non-financial businesses and professions** (EPNFD: casinos, real estate, precious metals and cultural goods, legal professions, accountants, company-service providers…). | A service marketplace is **not on the list**; Q-004 already noted its status "depends on what it does with funds". With Q-002 (licensed holder), the licensed actor is the AML subject entity. NAFA's provider verification is a **trust and contract duty**, not a statutory CDD duty as of today — counsel confirms in the Q-004 legal note |
| **Law n° 037-2026/ALP and ARCOD** (Q-004) | Personal-data duties for any controller: purpose, minimisation, legal basis, retention, processor contracts, ARCOD formalities; transfer abroad needs prior authorisation | CNIB or passport images, selfies and biometric comparisons are personal data (possibly sensitive). Collect the minimum, store privately, keep the result and audit trail; the raw image has a short, configured lifetime. Whether face matching / biometrics needs a specific ARCOD authorisation is **to confirm with counsel** |
| **E-transactions / consumer information** (Q-004 brief) | Identifiable provider information must be shown | A verified identity gives a basis for the public profile; the level of detail published is decided here |
| **Professional licences and diplomas** | Regulated activities (health, legal, transport of passengers, childcare, security, electrical…) require a licence or a diploma by law | For those categories, a verified identity is not enough — the licence/diploma must be checked (`provider_certifications`). The list belongs to counsel / compliance, not to engineering |
| **CNIB replaced by the AES biometric card** | The CNIB is gradually replaced since **1 December 2025** by the new AES biometric identity card (ONI); both stay in circulation during the transition | Document reading must accept **CNIB and the AES card** (and passports); a vendor that only reads the CNIB leaves part of the providers out. Documents accepted in the first months of the transition must be checked against what people actually hold |

### 1.4 What actually exists in Burkina Faso in December 2026

**Identity documents people hold:** CNIB, the new AES biometric card (transition), passport,
driver's licence, consular or resident card for foreigners, voter's ID; for companies: **extrait
RCCM** (OHADA register; eFN RCCM portal `fichiernationalrccm.bf` since 28 December 2023), **IFU**
(tax identifier), `statuts`, proof of address, ID of the legal representative.

**Who can verify:**

| Route | What is documented (2026-12-26) | Limits |
|---|---|---|
| **NAFA admin review (manual)** | The schema already provides `reviewer_id`, `reviewed_at`, `notes`, `evidence_object_key`; the admin role matrix is Q-012 | Every file is checked by a person: slow, no automated authenticity check, needs private object storage and a trained reviewer; works with no vendor contract |
| **Smile ID** | Supports **Burkina Faso National Identity Card, passport, driver's licence, voter's ID, occupation card, registration certificate**; document + selfie, liveness, face match, AML screening (sanctions, PEP, adverse media); ISO 27001, SOC 2 | Paid service, quote not public; coverage of the **new AES card** is not established; company-registry data for Burkina not verified; data goes abroad → processor contract and ARCOD transfer authorisation (Q-004) |
| **Verita** | Reads **CNIB and passport** (MRZ), face match, liveness, sanctions/PEP; can be installed **on NAFA's servers** (data stays in the perimeter) | Business-registry cross-check for Burkina is **only scoped in a pilot**, not automatic; AES card set up in a pilot |
| **Other eKYC vendors** (Toden, ID Analyzer, Know Your Customer / KYC Sphere, Dojah, Docusign…) | Public pages announce Burkina Faso document or registry coverage; KYC Sphere claims registry data from the Fichier national RCCM (updated November 2026) | Marketing pages are not a contract: ask for a Burkina test, the AES-card coverage and the exact data flow |
| **Payment institution / bank (Q-001, Q-002)** | Does its own KYC on NAFA and on payouts | Not a substitute for provider verification; cannot be asked to verify a hairdresser's CNIB |

**No public price list** was found for these services; written quotes are needed. **No vendor
verified the new AES card** in the sources consulted; this is a written question before selection.

### 1.5 The choices that are really the owner's

#### Sub-decision 1 — the level ladder and who must reach which level

| Level | What is checked | Who must reach it |
|---|---|---|
| **L0 — account** | Verified phone + verified email (already AUTH-001) | Every account (clients and providers) |
| **L1 — identity** | Full name, valid ID document (CNIB or AES card, or passport), selfie/liveness or a manual check, document validity | Every **provider** |
| **L2 — licence / diploma** | L1 + the professional licence or diploma required by law for that category (`provider_certifications`) | Providers in **regulated categories** only |
| **L3 — business (KYB)** | RCCM extract, IFU, legal representative identity, registered address | Providers that are **registered companies** (or legal persons) |

Which ladder does the owner adopt?

| | Ladder | Assessment |
|---|---|---|
| **A — recommended** | **L1 for every provider before the first booking**; **L2 only for regulated categories**; **L3 for registered-business providers**; clients stay at L0 | Honest trust signal without over-collecting; matches the schema (`provider_verifications` + `provider_certifications`); a provider can create and edit a profile while `PENDING`, but cannot be booked until `VERIFIED` at the level his category requires |
| **B** | **Light MVP:** L0 only; no document check; all profiles stay `UNVERIFIED` | Fastest and cheapest; zero friction; but the "verified provider" trust promise disappears and Q-005's identity signal has nothing to score |
| **C** | **Heavy:** L1 + L3 for every provider, L2 for regulated categories | Strongest safety, heaviest onboarding and the largest personal-data footprint; likely to slow provider sign-up |

**Rule for "per category" (all options):** a category carries a **required verification level**
(`none`, `L2`, `L3`) defined when the category is published; a category whose activity is regulated
by law **cannot go live** without its required document type (e.g. "diplôme d'État d'infirmier",
"permis de transport") defined with counsel. The list of regulated categories is fixed by
compliance with counsel, not by engineering; until it exists, every category is L1 only.

#### Sub-decision 2 — who performs verification

| | Verifier | Assessment |
|---|---|---|
| **A — recommended** | **Vendor for L1 identity** (document read + liveness + sanctions screening) **and NAFA admin review** for exceptions, L2 licences and L3 business files | Fast, automated authenticity check for the high-volume step; human judgement where it matters (licences, companies, exceptions); needs a vendor contract, processor terms and ARCOD transfer authorisation (Q-004) as launch gates; fallback to B if no contract before launch |
| **B** | **NAFA admin reviews everything manually** | Works today with the schema and no vendor; no transfer of ID images abroad; slow, costs reviewer time, weaker forgery detection; depends on Q-012 admin roles and on object storage |
| **C** | **Vendor only**, fully automated, no NAFA review except flagged files | Least effort; but licences and company files need a human, and an automated rejection without human review conflicts with the Q-004 control "human validation of automated outcomes" |
| **D** | **No verification in the MVP** | Only L0 (phone + email); verification deferred to a later release. Same trade-off as sub-decision 1 option B |
| **E** | **Delegate to the payment institution** | Rejected for provider checks: the holder's KYC covers NAFA as merchant and the payout accounts, not each provider's identity or diploma |

#### Sub-decision 3 — what the public profile shows

| | Display | Assessment |
|---|---|---|
| **A — recommended** | A **badge** ("Identité vérifiée", "Professionnel vérifié", "Entreprise vérifiée") and the verification date/category; **no document, no ID number** shown publicly | Clear trust signal, minimal exposure (privacy rule of `business-rules.md`) |
| **B** | Badge + verified name as on the ID | Stronger signal; publishes more personal data and may conflict with a chosen display name |
| **C** | No public badge | Verifications stay internal; the trust signal is lost |

#### Sub-decision 4 — evidence storage and retention

| | Evidence | Assessment |
|---|---|---|
| **A — recommended** | Private object storage, encrypted; **the raw document image is deleted after the decision** (or after a short configured period, e.g. 30 days), keeping the result, the type, the date, the reviewer and a reference — no raw CNIB kept long-term | Minimisation (Q-004); limits the impact of a breach; a re-check asks for the document again. The retention delay is a configured value, confirmed with counsel in the legal note |
| **B** | Keep the document image for the life of the account + configured period (e.g. 5 years) | Easier re-verification and audit; much larger sensitive-data footprint, stronger ARCOD obligations, bigger breach impact |

#### Sub-decision 5 — fallback if no eKYC contract is signed before launch

- **A — recommended:** **manual NAFA review (sub-decision 2, option B)** for L1, L2, L3 — the
  product keeps its verified badge, with a slower queue; no block on the launch for lack of a vendor.
- **B:** no verification in the MVP (L0 only) until a vendor is signed.
- **C:** delay the launch until the vendor contract is signed.

### 1.6 What a vendor or a reviewer must confirm in writing

1. Coverage of **CNIB and the new AES biometric card** in Burkina Faso (and passport), with a live
   or sandbox test;
2. Which checks: document read, MRZ, face match, liveness, sanctions/PEP screening;
3. **Data location** and whether an on-premise or regional option exists; transfer terms for the
   ARCOD authorisation (Q-004);
4. Processor terms: purpose limitation, no reuse for model training, sub-processors, deletion,
   audit rights;
5. Price per verification, minimum volume, sandbox access;
6. Result format and audit trail returned to NAFA (`verification_type`, result, date);
7. For registry checks: source (Fichier national RCCM), update delay, coverage of the RCCM/IFU;
8. Support and escalation for false rejections.

And for the chosen level, the **list of regulated categories** and their required documents, with
the legal reference, signed by compliance and counsel.

### 1.7 What Q-003 is **not**

| Not this question | Where it is decided |
|---|---|
| Governing law, ARCOD formalities, retention values, launch controls | **Q-004** — decided 2026-12-26 |
| Admin roles and who may review or reject a file | **Q-012** — open |
| Trust Score weights and thresholds (identity verification is a signal) | **Q-005** — open |
| Dispute evidence and its retention | **Q-006** — open |
| Merchant KYC imposed on NAFA by the payment institution or bank | **Q-001 / Q-002** contracts — separate |
| Verification status machine, audit, `UNVERIFIED → VERIFIED` evidence rule | **PROV-004**, P3-07 — fixed |
| Messaging attachments | **Q-017** — decided (none in the MVP) |

### 1.8 Why the answer is not obvious

- **No statutory KYC duty falls on NAFA for its providers** as of today (marketplace not on the
  EPNFD list; Q-002 keeps funds at a licensed actor) — the level is a **product and trust choice**,
  not a legal minimum; counsel confirms.
- **The new AES biometric card** is replacing the CNIB since December 2025; no vendor verified it in
  the sources consulted. A check designed only for the CNIB excludes part of the providers.
- **KYB in Burkina is harder than KYC**: registry cross-checks are automatic for Côte d'Ivoire but
  only "scoped in a pilot" at Verita; other vendors claim the Fichier national RCCM, to be tested.
- **Personal-data cost:** ID images and selfies are sensitive data; transferring them abroad adds an
  ARCOD authorisation (Q-004); keeping them long-term enlarges the breach impact.
- **Object storage does not exist yet** (no attachments in Q-017); KYC evidence is a third user of
  the storage that dispute evidence will also need.
- **Admin roles are open (Q-012):** whoever reviews a CNIB must be an authorised, audited role.
- **The category list is not published yet (CAT-001):** the "per category" matrix is a rule (required
  level on the category) plus a list from compliance, not a table engineering can fill alone.

### 1.9 Recommendation

1. **Ladder — option A:** L1 identity verification for every provider **before the first booking**;
   L2 licence only for categories whose activity is regulated by law (list fixed with counsel);
   L3 KYB for registered-business providers; recipients (clients) stay at L0 (phone + email).
2. **Verifier — option A:** use an eKYC vendor for L1 (document + liveness + screening), NAFA admin
   review for L2 licences, L3 business files and exceptions; **fallback to manual NAFA review** if
   no vendor contract before launch. Ask Smile ID, Verita and one or two others for written quotes
   covering the **AES card**, the data flow and the price; the vendor contract, processor terms and
   ARCOD transfer authorisation are launch gates.
3. **Display — option A:** a badge and the verification date/category, never a document or ID
   number.
4. **Evidence — option A:** private storage, raw image deleted after the decision (configured
   delay, confirmed with counsel), result and audit trail kept; storage shared with dispute
   evidence (Q-017 / DISP-001/002).
5. **Category rule:** each category carries its required verification level; a regulated category
   cannot go live until its required document type is defined with counsel.
6. The schema stays as is: `provider_verifications.verification_type` carries the level/type, the
   required level is a new attribute of the category (schema v1.3 decision when CAT-001 lands), no
   table is created by this answer.

### 1.10 What changes when it is answered

- `OPEN_QUESTIONS.md`: Q-003 → `DECIDED (date)`, with ladder, verifier, fallback and display
  recorded; the "blocks" row becomes `— (decided)` where it applies.
- `docs/06-features/providers/README.md`: the chosen levels, verifier and evidence rule recorded.
- `requirements/backlog.md`: `PROV-004` gains its acceptance criteria (required level per category,
  evidence collection, review decision, audit, display badge, no jump to `VERIFIED` without
  evidence).
- `docs/03-domain/state-machines.md`: verification transitions noted if a new state or actor is
  added.
- `docs/04-data/q-004-regulatory-privacy-decision.md` / legal note: the evidence retention delay
  and the ARCOD transfer authorisation for the vendor added to the register.
- Execution dossier and workbook: Q-003 row, P3-07 and P9-04 updated.
- Still open next to it: Q-005, Q-006, Q-007, Q-008, Q-009, Q-011, Q-012.

### 1.11 Sources consulted (2026-12-26)

- Law n° 046-2024/ALT of 30 December 2024 (assembleenationale.bf PDF); CENTIF-BF generic and
  sector guidelines (EPNFD scope, art. 2 point 26).
- Law n° 037-2026/ALP and ARCOD (Q-004 brief, 2026-12-26).
- Verita — Burkina Faso country page (CNIB/passport, AES card pilot, on-premise, registry checks in
  a pilot; updated 2026-10-19).
- Smile ID — Burkina Faso page, supported documents, Africa document verification coverage (BF
  `IDENTITY_CARD`, passports, etc.).
- KYC Sphere / Know Your Customer — Burkina Faso company registry page (Fichier national du
  Registre de commerce et du crédit mobilier, updated 2026-11-20).
- Conduit — Burkina Faso KYB identifiers (IFU, numéro RCCM) and document list.
- Toden, ID Analyzer, Dojah, DocuSign — Burkina Faso document coverage pages.
- Luo Pay onboarding requirements — documents accepted in Burkina (CNIB, passport, consular card,
  RCCM via CEFORE).
- eFN RCCM portal (fichiernationalrccm.bf, launched 2023-12-28) via Conduit page.

---

## 2. Restated so it can be answered

> **Q-003:** what identity or business proof does NAFA ask a provider, for which categories, who
> checks it, and what does the public profile show?

One line per choice:

1. **Ladder** — A (L1 identity for every provider before booking, L2 licence for regulated
   categories, L3 KYB for companies, clients L0) / B (L0 only) / C (L1 + L3 for everyone):
   __________
2. **Verifier** — A (eKYC vendor for identity + NAFA admin for licences, business files and
   exceptions) / B (NAFA admin only) / C (vendor only) / D (none in MVP): __________
3. **Public display** — A (badge + verification date, no document/ID number) / B (badge + verified
   name) / C (no badge): __________
4. **Evidence** — A (raw image deleted after decision, result + audit kept) / B (image kept for the
   account life + configured period): __________
5. **If no eKYC contract before launch** — A (manual NAFA review) / B (no verification) / C (delay):
   __________

---

## 3. One-line summary

**Recommendation: verify every provider's identity (L1) before the first booking, check licences
only for regulated categories (L2), check companies (L3), use an eKYC vendor for identity with
manual NAFA review as fallback, show a badge only, and delete raw documents shortly after the
decision.**
