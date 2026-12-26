# Q-001 — Mobile Money providers available for the MVP: decision brief

**Status:** DECIDED 2026-12-26 — rails, access route, shortlist and fallback chosen; see §0.
**Owner:** product owner, with business, legal and technical input.
**Bounded by:** ADR-006 (payment provider adapters), Q-002 (escrow mechanism — open), Q-003 (KYC
level — open), Q-004 (Burkina Faso obligations, decided 2026-12-26: build entity-neutral, legal note
and ARCOD filings are launch gates), Q-007 (commission — open), PAY-001 to PAY-006 (the payment
stories), ADR-012 (transactional outbox).

---

## 0. Outcome — DECIDED 2026-12-26

- **Rails:** **Orange Money and Moov Money** are accepted in the MVP. **Wave is also accepted if
  an aggregator offers it contractually for Burkina Faso** — the sources of 2026-12-26 did not
  verify a Wave merchant API in Burkina (pawaPay lists only Orange and Moov); the written quotes
  must say whether Wave is available, and if not, Wave is added later behind the same adapter.
- **Access:** **one aggregator** covering Orange, Moov and — where available — Wave.
- **Shortlist for written quotes and sandbox:** **pawaPay**, **CinetPay or PayDunya**, and
  **InTouch Burkina (direct or via Hub2)**; one is signed for the MVP, a second is kept as fallback
  behind the ADR-006 adapter.
- **If no contract is signed before launch:** **no live provider**; the payment domain is built
  and tested against the PAY-006 port with a test adapter.
- **Custody stays Q-002**, answered with the chosen provider's written terms; **the signed contract
  is a launch gate**, after the Q-004 entity decision.

The rest of this brief is kept as the record of what was weighed.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-001 | Payment |** Which Mobile Money provider(s) are contractually available for the MVP?

The row asks a factual question ("which providers can we contract?") but it drives two choices that
belong to the owner:

1. **which wallet rails** the MVP accepts — Orange Money only, or Orange and Moov Money, or more;
2. **how NAFA reaches them** — one aggregator, a direct operator integration, a locally licensed
   payment institution, or no live provider yet.

It is not the escrow mechanism (Q-002) and not the commission model (Q-007). It is the choice that
tells **PAY-002, PAY-003 and PAY-004** which adapter to build.

### 1.2 What the pack already fixes

- **ADR-006:** every provider sits behind an adapter; no provider SDK leaks into domain code.
- **PAY-001:** payment is a server-controlled state machine (`INITIATED → PROCESSING → SUCCEEDED |
  FAILED | EXPIRED`); clients never set `SUCCEEDED`.
- **PAY-002:** initiation stores the external transaction identifier and is idempotent; credentials
  stay server-side.
- **PAY-003:** callbacks require authenticity verification, are safe when duplicated and reconcile
  against server state.
- **PAY-004:** server-side verification before a payment is trusted.
- **PAY-006:** the adapter port is provider-neutral and can be built **without** a provider (plan
  task P7-02); it is not blocked by Q-001.
- **Q-004 (decided 2026-12-26):** the build stays **entity-neutral**; the operating entity and any
  local representative are decided with counsel before launch. A merchant account or contract that
  needs a Burkinabè company therefore waits on that decision, not on engineering.
- **Q-003:** the KYC level per provider category is open — Q-001 picks the pipe, not the identity
  rules.

### 1.3 The landscape in Burkina Faso as of December 2026 (sources in §1.11)

**Regulatory frame.** BCEAO Instruction n° 001-01-2024 (23 January 2024) on payment services in the
UMOA reserves payment services to licensed or registered providers (art. 9) and requires funds
protection — if funds are not transferred by the end of the next business day, they go to a
**cantonnement** account at a bank or microfinance institution (art. 48). On 29 June 2026 the BCEAO
national list for Burkina Faso showed **one electronic-money issuer, Orange Money Burkina**, and
**two payment institutions: InTouch Burkina (EP.BF.001/2025) and Kerry Payments Burkina
(EP.BF.002/2025)**. Moov Money, Telecel Money and Wave appear in bank-partnership arrangements.

**Wallet rails.**

| Rail | What the sources confirm | Direct merchant API verified? |
|---|---|---|
| **Orange Money Burkina** | Licensed e-money issuer (EME.BF.011/2016); online payment and cash-in; developer portal Orange Connect with sandbox; production requires a company file (CNIB of the director, RCCM, statuts if applicable, RIB, IFU, criminal record extract, activity sheet) and signed contract | **Yes** (sandbox, then validation before production) |
| **Moov Money (Moov Africa)** | Active offer through bank partnerships (e.g. UBA Burkina, Ecobank Burkina) | **No public developer portal verified**; direct contract or aggregator |
| **Telecel Money** | Launched end 2024; Wendkuni Bank International issues the e-money, Telecel Faso distributes it | **No public merchant API verified**; to confirm with WBI/Telecel |
| **Wave** | Listed by the BCEAO in bank partnership (UBA Burkina, Orabank Burkina) | **Merchant API in Burkina not verified**; do not extrapolate from Senegal or Côte d'Ivoire |
| **Other wallets** (Coris Money, Wizall, BMoney) | Listed in BCEAO material | No widely documented merchant integration verified |

Market shares **for Burkina alone** were not found. The BCEAO 2024 report gives UEMOA-wide value
shares (about 38.4% Orange, 28.4% Wave, 17.4% MTN, 6.9% Moov) — useful as an order of magnitude,
not as a Burkina figure.

**Access routes (aggregators and licensed providers).**

| Provider | Burkina rails documented | API, sandbox, webhooks | Indicative cost and status |
|---|---|---|---|
| **pawaPay** | **Orange + Moov** (collection and payout, per operator); no Wave or Telecel for Burkina | REST API, sandbox, test numbers, configurable callbacks; production after onboarding | Published page: Orange collection **3.3%**, Moov collection **3%**, Moov payout **2%** (Orange payout shown N/A) — confirm by written quote |
| **CinetPay** | **Orange Money + Moov Money** + cards | API Direct, sandbox, signed webhooks; marketplace use presented | Country-dependent fees; a secondary page gives **2.5%** mobile money and **3.5%** card for Burkina — indicative only. Not in the BCEAO list of Burkinabè payment institutions |
| **PayDunya** | **Orange Money + Moov Burkina**, collection and disbursement | API, test mode, IPN/callback, redistribution/disbursement API; webhook signature not verified | Burkina tariff not confirmed; not found in the BCEAO Burkinabè list |
| **FedaPay** | **Orange + Moov** | REST API, test mode, signed webhooks; marketplace sub-accounts and commission sharing | Burkina tariff not established; Marketplace account required; not found in the BCEAO Burkinabè list |
| **InTouch Burkina** (via Hub2) | **Licensed payment institution (EP.BF.001/2025)**; Hub2's gateway table lists **Orange and Mobicash** for Burkina pay-in; Moov not listed there | InTouch API and developer portal; onboarding through commercial team; Hub2 sandbox/live and signed webhooks | Pricing not public. Licence verified for InTouch, not for Hub2 |
| **Bizao, Semoa** | Aggregator offers exist | API documented (Bizao); Burkina rails, contracting entity and prices not established | Ask for a written proposal naming the operators |
| **Kerry Payments Burkina** | Licensed payment institution (EP.BF.002/2025) | API, wallets and sandbox not verified publicly | Ask directly |
| **Local gateways** (GounsPay, LigdiPay, YengaPay) | Announce APIs, sometimes Orange/Moov/Telecel | Commercial pages only | Due diligence only until licensing and funds protection are verified |

**A documented API is not a contract.** Public pages show technical capability and announced
coverage. They do not prove that NAFA is eligible, that a Burkinabè merchant contract is open, that
funds are protected, or that the provider holds a licence for the services it performs.

**Settlement, refunds, split and custody.** The models differ: merchant balance and bank payout on
request, direct payment/transfer APIs, marketplace sub-accounts, redistribution APIs. No uniform
refund rule for Mobile Money was established for Burkina. **Escrow is the separate question Q-002**:
a platform that is not licensed should not itself receive and hold buyer funds to release them later;
the custody and movement of funds must be organised with a licensed actor (cantonnement account,
licensed provider with deferred payout instruction, or a bank escrow agreement).

### 1.4 The choices that are really the owner's

#### Sub-decision 1 — which wallet rails the MVP accepts

| | Rails | Assessment |
|---|---|---|
| **A — recommended** | **Orange Money + Moov Money** | The two rails with documented coverage across the main aggregators; avoids tying the MVP to one wallet. Telecel, Wave and others stay out until a contract proves them |
| **B** | **Orange Money only** | Biggest single rail and a direct developer portal, but a client without Orange Money cannot pay; the second rail would come later with a second integration |
| **C** | Orange + Moov + **Telecel Money** | Wider reach in theory; no verified merchant API, no aggregator coverage in the sources consulted; adds a third onboarding before the first payment works |

#### Sub-decision 2 — how NAFA reaches the rails

| | Access route | Assessment |
|---|---|---|
| **A — recommended** | **One aggregator covering Orange + Moov** (shortlist below) | One API, one contract, one sandbox, Orange + Moov in a single integration; provider can be swapped behind the ADR-006 adapter. Risk: the aggregator may not be a licensed payment institution in Burkina — its licence, custody role and settlement flow must be written in the contract (feeds Q-002) |
| **B** | **Direct Orange Money (Orange Connect)** | Direct relationship with the licensed issuer, public sandbox; but one rail only, a company file (RCCM, IFU, RIB, CNIB…) that waits on the Q-004 entity decision, and a second integration for Moov later |
| **C** | **Locally licensed payment institution** (InTouch Burkina, directly or through Hub2; Kerry Payments to interview) | Strongest local regulatory standing; Orange confirmed, Moov/Mobicash coverage and pricing to confirm; onboarding through the commercial team |
| **D** | **No live provider in the MVP** | PAY-001, PAY-006 and PAY-005 are built against the port with a test adapter; no real money moves in the beta. Honest if no contract can be signed before launch, but the product promise (escrow, commission, payout) stays untested |

#### Sub-decision 3 — which candidates receive a written quote request

The brief proposes a shortlist of **three** for a written quote and sandbox test, then **one** for
the MVP contract and a **second** kept as the fallback behind the same adapter:

1. **pawaPay** — Orange + Moov, public REST API and sandbox, published fees;
2. **CinetPay** or **PayDunya** — Orange + Moov, marketplace and payout/disbursement features;
3. **InTouch Burkina (direct or via Hub2)** — locally licensed payment institution, to compare
   regulatory standing, Moov coverage and pricing.

FedaPay may replace one of the three if its Marketplace offer is preferable; Bizao or Kerry Payments
may be added on the owner's request.

### 1.5 What a provider must confirm in writing before selection

1. **Contracting entity** and its licence or registration applicable to Burkina Faso; who holds the
   funds and in which account (feeds Q-002);
2. **Activated wallets** on NAFA's account — Orange Money and Moov Money, collect **and** payout;
3. **API and sandbox** — REST or equivalent, test numbers, webhook signature, idempotency keys;
4. **Settlement** — currency, destination (bank account or wallet), frequency, delay, reserve;
5. **Fees** for a Burkinabè merchant — collection, payout, refund, fixed fees, VAT;
6. **Limits** per transaction and per wallet, and the error/decline codes;
7. **Refund / reversal** rules and delays per rail;
8. **Split / deferred payout / custody** options, if the provider can host the escrow (Q-002);
9. **KYC documents required** from the merchant and whether a foreign entity is accepted (ties to the
   Q-004 entity decision);
10. **Support and SLA** — contact, incident handling, reconciliation file or API.

### 1.6 What Q-001 is **not**

| Not this question | Where it is decided |
|---|---|
| Where funds are held between payment and release, and who may hold them | **Q-002** — open |
| KYC/KYB level for provider onboarding and who verifies | **Q-003** — open |
| Commission rate, collection moment, refund treatment | **Q-007** — open |
| Payment state machine, idempotency, callback verification | **PAY-001 to PAY-006**, ADR-006 — fixed |
| Operating entity and ARCOD compliance | **Q-004** — decided (entity-neutral build, counsel before launch) |
| Dispute evidence and refund decisions | **Q-006** — open |

### 1.7 Why the answer is not obvious

- **No Burkina-specific market shares were found**, so "the biggest wallet" cannot be settled by a
  number from the sources; Orange + Moov is the coverage the aggregators document.
- **Documented API is not eligibility.** A provider can publish Burkina coverage and still refuse a
  foreign entity, a pre-revenue marketplace or a custody model.
- **Fees move the economics.** Published rates around 2.5–3.3% on collection before payouts,
  refunds or fixed fees: they interact with the commission model still open in Q-007.
- **Licence matters for escrow.** Aggregators are not all licensed payment institutions in Burkina;
  Q-002 cannot be answered without knowing who holds the funds.
- **The entity is not fixed yet.** Q-004 keeps the build entity-neutral, so a direct Orange Money
  merchant account or a Burkinabè contract waits on counsel.
- **Telecel and Wave are uncertain.** Announced products and bank partnerships do not prove a
  merchant API; do not make the MVP depend on them.

### 1.8 Recommendation

1. **Rails — option A:** Orange Money + Moov Money for the MVP; the other wallets stay out until a
   contract proves them.
2. **Access — option A:** **one aggregator** covering Orange + Moov, with a REST API, sandbox,
   signed webhooks and payout/refund capability; request written quotes from **pawaPay, CinetPay or
   PayDunya, and InTouch Burkina (direct or via Hub2)**, test the sandbox, sign one for the MVP and
   keep a second as fallback behind the ADR-006 adapter.
3. **Escrow custody is not implied:** who holds the funds is Q-002, answered next with the chosen
   provider's written terms.
4. **Signature is a launch gate**, after counsel fixes the entity (Q-004); PAY-002, PAY-003 and
   PAY-004 can be developed against the chosen sandbox in the meantime.

If no contract can be signed before launch, **option D** (no live provider, test adapter only) is
the honest fallback: the payment domain is still built and tested, and real money waits.

### 1.9 What changes when it is answered

- `OPEN_QUESTIONS.md`: Q-001 → `DECIDED (date)`, with the rails, access route and chosen provider
  recorded; the "blocks" row becomes `— (decided)` where it applies.
- `docs/06-features/payment/README.md`: provider and integration shape recorded; link to the
  contract and sandbox credentials location (never in the repository).
- `requirements/backlog.md`: `PAY-002`, `PAY-003`, `PAY-004` leave `blocked by Q-001` and gain the
  provider-specific acceptance criteria (webhook signature, idempotency, reconciliation, error
  codes, limits).
- `adr/ADR-006` stays as accepted; a provider adapter is added behind the PAY-006 port; secrets go
  through environment/secret management only.
- `docs/06-features/escrow/README.md` and **Q-002** take the provider's custody terms as input.
- `docs/02-architecture/infrastructure.md`: the production configuration names the provider
  environment.
- Execution dossier and workbook: Q-001 row and P7-03..P7-05 updated.
- Still open next to it: Q-002, Q-003, Q-007, Q-006.

### 1.10 Sources consulted (2026-12-26)

- BCEAO — payment services instruction 001-01-2024 and transitional notice 006-05-2025.
- BCEAO — e-money establishments list (28 February 2026) and Burkina licensed-establishments list
  (29 June 2026).
- BCEAO — annual report on digital financial services in the UEMOA, 2024.
- Orange Connect Burkina — developer start-up guide and required documents.
- Wendkuni Bank — Telecel Money launch; Telecel Faso — Telecel Money terms.
- pawaPay — Burkina market page, API/sandbox documentation, fees page.
- CinetPay — API Direct, payments coverage, pricing page and terms.
- PayDunya — developer documentation (introduction, SoftPay, disbursement, redistribution), fees.
- FedaPay — payment methods, sandbox, signed webhooks, Marketplace account documentation.
- Hub2 — provider policies, API keys, webhooks; InTouch — API and developer portal.
- Bizao, Semoa — public product pages.

---

## 2. Restated so it can be answered

> **Q-001:** which Mobile Money rails and which access route does NAFA use in the MVP, and which
> provider is contracted first?

One line per choice:

1. **Rails** — Orange + Moov / Orange only / add Telecel: __________
2. **Access** — one aggregator / direct Orange / local licensed EP / no live provider yet:
   __________
3. **Shortlist for written quotes** — pawaPay, CinetPay or PayDunya, InTouch (direct or Hub2) /
   other: __________
4. **Fallback if no contract before launch** — test adapter only (no live payment) / delay launch:
   __________

---

## 3. One-line summary

**Recommendation: accept Orange Money and Moov Money in the MVP through one aggregator behind the
ADR-006 adapter — write to pawaPay, CinetPay or PayDunya and InTouch Burkina for quotes and sandbox
access, keep a second provider as fallback, and leave custody of funds to Q-002.**
