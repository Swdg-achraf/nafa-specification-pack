# Q-002 — the escrow mechanism that is legally and contractually supported: decision brief

**Status:** DECIDED 2026-12-26 — account per operator, `HELD` on holder confirmation and fallback chosen; see §0.
**Owner:** product owner, with a Burkina Faso legal counsel and a technical lead.
**Bounded by:** Q-001 (decided 2026-12-26: Orange Money + Moov Money through one aggregator, Wave if
an aggregator offers it for Burkina; shortlist pawaPay, CinetPay or PayDunya, InTouch Burkina (direct
or via Hub2); signed contract is a launch gate), Q-004 (decided 2026-12-26: law 037-2026/ALP,
entity-neutral build, legal note and ARCOD filings are launch gates), Q-003 (KYC — open), Q-006
(dispute evidence and decisions — open), Q-007 (commission — open), ESC-001 to ESC-004
(`escrow_status`, financial operations, ledger, outbox).

---

## 0. Outcome — DECIDED 2026-12-26

- **Holder — owner's direction:** **one dedicated NAFA account per payment operator** (Orange
  Money, Moov Money, Wave where available) holds the funds between payment and release.
- **Legal condition (binds this choice):** under BCEAO Instruction n° 001-01-2024 (arts. 9 and 48),
  that account must be a **dedicated escrow/cantonnement account held by a licensed actor** (a bank
  or a licensed payment institution) that actually receives, keeps and releases the funds under a
  written convention; an ordinary NAFA merchant account or wallet operated by NAFA itself is not
  an escrow (option D rejected). Counsel validates the montage under article 9 and the banking law
  (including the 2026 text) before launch, and the holder's terms of §1.6 are obtained in writing.
- **`HELD`:** the escrow row moves to `HELD` only when the holder confirms that the funds are held
  for that booking — never on a mere payment success.
- **Fallback:** if no written mechanism is confirmed before launch — **no live payment** (test
  adapter only, as in Q-001) or **direct payment without an escrow promise**; a merchant balance
  is never presented as an escrow.
- ESC-001 to ESC-004, the ledger and the outbox stay as approved; the holder adapter (instruction,
  confirmation, refund, reconciliation) is added behind a port.

The rest of this brief is kept as the record of what was weighed.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-002 | Payment / Escrow |** What exact escrow/fund-holding mechanism is legally and
> contractually supported by the selected provider(s)?

The pack already draws the **logical** escrow — `escrow_status` moves `PENDING → HELD →
RELEASE_PENDING → RELEASED`, `FROZEN` on a dispute, `REFUND_PENDING → REFUNDED`; every transition
writes a `financial_operations` row, balanced ledger entries, a domain event and an outbox event in
one transaction. What it does **not** say is **who physically holds the buyer's money between the
payment and the release**, and under which contract. That is Q-002.

The question carries three choices for the owner:

1. **who may hold the funds** — a licensed payment institution, a bank under a convention, a
   marketplace sub-account at the provider, or nobody (no real escrow in the MVP);
2. **what makes the escrow real** — the provider or bank confirms, in writing, that funds sit in a
   protected account and are released only on NAFA's instruction;
3. **what happens if no mechanism is confirmed before launch** — direct payment without escrow, no
   live payment, or delay.

### 1.2 What the pack already fixes

- **ESC-001 to ESC-004:** escrow starts from a verified successful payment, has one row per booking
  (duplicate creation prevented), releases only when the release conditions hold, is idempotent and
  audited, and **freezes** on an open dispute.
- **State machine:** `HELD` after payment; `FROZEN` is mandatory when a dispute opens; every
  transition writes `financial_operations`, balanced `financial_ledger_entries`, `domain_events`
  and `outbox_events`.
- **Payment rules:** the client never sets `SUCCEEDED`; only a verified callback or server
  verification does (PAY-001/004).
- **Q-001:** one aggregator behind the ADR-006 adapter; the signed provider contract is a launch
  gate; if no contract before launch, test adapter only.
- **Q-004:** the entity stays neutral until counsel decides; the nine compliance controls and the
  legal note are launch gates.
- **Still open next to Q-002:** Q-007 (what NAFA keeps on release), Q-006 (who decides a dispute and
  what happens to a refund after it), Q-003 (KYC level).

### 1.3 The legal frame (sources in §1.10)

| Text / rule | What it says | What it means for Q-002 |
|---|---|---|
| **BCEAO Instruction n° 001-01-2024** (23 January 2024) — art. 4, 9, 19 | Payment services (receiving and executing payment operations, transfers, acquisition of payment operations) are reserved to licensed providers; **no one may provide them professionally without an approval and prior registration**; the approval decision states the services the provider may offer | A non-licensed marketplace must not itself receive buyer funds on a regular basis to release them to sellers |
| Same instruction — **art. 48** | Funds received by a payment institution must be identifiable separately; if they have not been transferred to the beneficiary or another provider by the end of the next business day, they go to **cantonnement accounts** at a bank or a microfinance institution, separate from the institution's own funds; acquisition balances are settled within the contractually agreed delay | The **licensed institution** holds and protects the funds; cantonnement protects funds held by the institution — it does not create a general right for a marketplace to hold money |
| Same instruction — art. 69, 71, 75 | Immediate refund for an unauthorised operation; conditional refund for certain operations (e.g. amount not shown at authorisation); irrevocability of payment orders | A Mobile Money payment already executed is **not reversed** because a buyer disputes the quality of the service: a refund is a **new payout**, with its own rules and fees |
| **Banking law, loi n° 058-2008/AN** — art. 2 and 5 | Receiving funds from the public and making payment means available are banking operations | A bank account is a possible custody, but the bank must be the actor that actually receives, keeps and releases the funds under a convention; a "séquestre" label on NAFA's own account does not make it lawful. A new banking text was adopted on 26 June 2026 — its final promulgation and entry into force must be confirmed with counsel |

**Bottom line of the legal frame:** a mandate or a convention does not replace a licence if the
real activity falls under article 9. The custody and movement of funds must be organised with an
actor that is allowed to do it, and that actor must be **the one holding the funds**.

### 1.4 What actually exists in Burkina Faso in December 2026

**Licensed payment institutions.** The BCEAO list of 31 August 2026 shows two payment institutions
approved in Burkina Faso: **InTouch Burkina (EP.BF.001/2025, approved 9 May 2025)** and **Kerry
Payments Burkina (EP.BF.002/2025, approved 2 September 2025)**. Their approval fixes their service
scope (art. 19). The public list does **not** say whether they offer a per-booking hold with
deferred payout to a marketplace: that must be asked in writing (authorised service number, account
where funds are kept, deferred-instruction clause).

**Banks.** UBA, Coris, Ecobank, BOA and others can open a dedicated account and negotiate a
multipartite convention. No public bank product confirming a marketplace escrow was found. The
convention must say who owns the funds, who can block and release them, what happens on insolvency,
how disputes and refunds are handled, and the bank's compliance must accept the structure.

**Aggregators — documented features are not escrow.**

| Provider | What is documented | Why it is not a per-booking escrow |
|---|---|---|
| **HUB2 / InTouch** | Successful payments are credited to the merchant's collection account; settlement is requested from the dashboard, after HUB2 review | A merchant balance held by the provider, not a hold per booking released after the service |
| **CinetPay** | Funds available on the balance within **8 days at most**; payouts on merchant request; freezes on fraud/suspicion | Balance + payout on request; no public per-order hold-and-release escrow |
| **pawaPay** | **Split Payments** pays the recipient's share automatically once the deposit completes | Split at payment time, not deferred to service completion |
| **FedaPay** | Marketplace account and sub-accounts split an approved payment between platform and providers; a general page mentions **72 hours** before transfer to the balance | Automatic split at payment; not an escrow triggered after the service |
| **PayDunya** | SoftPay for Orange/Moov Burkina; disbursement API | Payout API exists; no public per-order deferred release for Burkina |
| **LigdiCash** | Merchant sub-accounts per operator; Mobile Money payouts; bank transfer delays by contract | No escrow API in the documentation |
| **Wave** | Listed by the BCEAO with UBA/Orabank partnership | No escrow product verified |
| **Orange / Moov** | Merchant payment offers | No regulated marketplace escrow product verified |

No "ready-to-plug" regulated Mobile Money escrow product was found in Burkina Faso. A merchant
balance, a sub-account or a split feature does **not** prove that the funds are legally held for the
seller or kept in a cantonnement account: the provider's licence and the written contract decide.

### 1.5 The options that are really the owner's

#### Sub-decision 1 — who holds the funds between payment and release

| | Mechanism | Assessment |
|---|---|---|
| **A — recommended** | **A licensed payment institution holds the funds** (InTouch Burkina or Kerry Payments, or the aggregator's licensed partner if the contract names it): the institution receives the payment into a protected/cantonnement account, tracks the balance **per booking**, and executes the payout on NAFA's release instruction, or the refund on the refund instruction | Strongest fit with the BCEAO rule: NAFA never holds funds. Condition: the institution confirms **in writing** that its approved scope covers this, names the conservation account and accepts per-booking deferred instructions. Risk if it does not: fall back to B |
| **B** | **Bank escrow**: a Burkinabè bank keeps the funds on a dedicated account under a multipartite convention (NAFA, bank, and if needed the provider); the provider credits that account; the bank executes release and refund instructions | Possible if a bank accepts the structure and its compliance validates it; counsel must confirm it under art. 9 and the banking law (including the 2026 text). Heavier, slower, likely fees |
| **C** | **Marketplace sub-accounts at the aggregator** (FedaPay Marketplace, PayDunya redistribution, CinetPay merchant balance…) | Documented features exist, but they split at payment or keep a merchant balance; they are not a per-booking escrow. Acceptable only if the provider is licensed for it and its contract explicitly says the funds are held for the booking until release; otherwise it is just NAFA owning a balance — risk under art. 9 |
| **D** | **NAFA itself holds the funds** (its own merchant account or wallet) | **Rejected**: providing payment services without approval (art. 9); a "séquestre" label does not change it |
| **E** | **No fund holding in the MVP**: the payment goes straight to the provider's account at payment time; NAFA charges its commission separately (invoice, subscription, or later payout); the product does not promise escrow | Honest fallback if no lawful custody is confirmed before launch. It changes the product promise and the booking/dispute flows (no `FROZEN` escrow), and must be verified with counsel |

#### Sub-decision 2 — what the pack records as `HELD`

Whatever the holder (A, B): the `escrow` row moves to `HELD` only when the **holder confirms** that
the funds are held for that booking, not when the payment merely succeeds. `RELEASED`, `REFUNDED`
and `FROZEN` follow the holder's written rules (release on NAFA's authenticated instruction; freeze
by blocking the release instruction while a dispute is open — the funds stay in the holder's
protected account until the dispute is resolved).

#### Sub-decision 3 — if no written mechanism is confirmed before launch

| | Fallback | Assessment |
|---|---|---|
| **A — recommended** | **No live payment** in the MVP (test adapter only, as already decided in Q-001), or **no escrow claim** (option E) if the provider contract is signed and the owner accepts direct payment without escrow | Never present a merchant balance as escrow; the product promise stays honest. Delaying real money is better than building a custody that does not hold legally |
| **B** | **Delay the launch** until a licensed holder confirms the mechanism | Safest for the promise, but blocks the beta with no date |

### 1.6 What the chosen holder must confirm in writing

1. Its **approval or licence** and the **service scope** that covers receiving, keeping and
   disbursing funds for a marketplace (art. 19);
2. **who owns the funds** and the **account where they are kept** (cantonnement),
   separate from the holder's own funds;
3. whether it can track a **balance per booking** (or a dedicated ledger) until release;
4. **instruction rules** — who may instruct (NAFA's authenticated call), release, refund, cancel;
5. **freeze** — how a release is blocked during a dispute, and for how long;
6. **insolvency / protection** of funds;
7. **settlement and refunds** — delays, per-rail rules (Orange, Moov, Wave), whether a refund is a
   new payout and its fees;
8. **fees** — collection, payout, refund, bank transfer, dispute, reserve;
9. **KYC documents** required from the merchant and whether the entity question (Q-004) affects
   eligibility;
10. **reconciliation** — statement or API to match every operation to a booking.

### 1.7 What Q-002 is **not**

| Not this question | Where it is decided |
|---|---|
| Rails, provider shortlist, access route | **Q-001** — decided 2026-12-26 |
| Commission rate, collection moment, refund treatment | **Q-007** — open |
| Dispute authority, evidence policy, who decides a refund | **Q-006** — open |
| KYC/KYB level per provider category, and who verifies | **Q-003** — open |
| Escrow states and transitions, ledger and outbox rules | **ESC-001 to ESC-004**, `docs/03-domain/state-machines.md` — fixed |
| Operating entity and Burkina Faso compliance | **Q-004** — decided (entity-neutral build, legal note and controls as launch gates) |

### 1.8 Why the answer is not obvious

- **The regulatory risk is real.** Article 9 of the BCEAO instruction reserves payment services to
  licensed providers; a marketplace that regularly receives buyer funds to pay sellers may be
  providing a payment service without a licence.
- **No plug-and-play escrow exists in Burkina.** No regulated Mobile Money escrow product was
  found; the main features available are split-at-payment or merchant balances.
- **Split is not escrow.** pawaPay Split Payments and FedaPay Marketplace pay the recipient's share
  when the payment succeeds — not after the service.
- **A refund is a new payout.** Mobile Money orders are irrevocable; a dispute refund is not a
  reversal of the original transfer.
- **A licensed institution's approval has a scope.** The public BCEAO list proves the licence, not
  that the specific product (per-booking hold, deferred payout to a marketplace) is offered.
- **The entity is still open (Q-004).** Opening a bank or institution account and signing the
  convention wait on counsel's entity decision.
- **Not legal advice.** This brief compiles public sources dated 2026-12-26; counsel must validate
  the chosen mechanism before launch.

### 1.9 Recommendation

1. **Target mechanism — option A:** a **licensed payment institution** (InTouch Burkina or Kerry
   Payments Burkina) receives, holds (cantonnement) and releases the funds on NAFA's authenticated
   instruction, with a balance tracked per booking; ask the shortlisted providers of Q-001 which
   licensed institution holds the funds and get the written terms of §1.6.
2. **Alternate — option B:** a **bank escrow** under a multipartite convention, if no institution
   confirms the per-booking hold or its price is unacceptable; counsel validates it under article 9
   and the banking law before launch.
3. **Never hold the funds at NAFA** (option D rejected); never call a merchant balance an escrow.
4. **Fallback — no live payment or no escrow claim** if no written mechanism is confirmed before
   launch (sub-decision 3, option A); the pack builds `HELD` only on the holder's confirmation
   (sub-decision 2).
5. The escrow state machine, ledger and outbox stay as approved; only the **holder adapter**
   (instruction, confirmation, refund, reconciliation) is added behind a port.

### 1.10 What changes when it is answered

- `OPEN_QUESTIONS.md`: Q-002 → `DECIDED (date)`, with the mechanism, holder and fallback recorded;
  the "blocks" row becomes `— (decided)` where it applies.
- `docs/06-features/escrow/README.md`: the chosen mechanism recorded; link to the written terms
  (outside the repository if confidential).
- `requirements/backlog.md`: `ESC-001` to `ESC-004` gain their acceptance criteria (holder
  confirmation before `HELD`, release and refund on instruction, freeze by blocking the release,
  reconciliation, no `HELD` on a mere payment success).
- `docs/03-domain/state-machines.md`: unchanged; a note says `HELD` means "confirmed held by the
  holder".
- `docs/06-features/payment/README.md`: the custody role named with the chosen provider.
- **Q-007** (commission) and **Q-006** (dispute/refund) take the mechanism as input.
- Execution dossier and workbook: Q-002 row and P7-07 to P7-10 updated.
- Still open next to it: Q-003, Q-005, Q-006, Q-007, Q-008, Q-009, Q-011, Q-012.

### 1.11 Sources consulted (2026-12-26)

- BCEAO — Instruction n° 001-01-2024 (23 January 2024), full text; transitional notice 006-05-2025.
- BCEAO — list of approved payment institutions in the UMOA, 31 August 2026 (InTouch Burkina
  EP.BF.001/2025; Kerry Payments Burkina EP.BF.002/2025).
- BCEAO — e-money establishments and bank partnerships list (Wave with UBA/Orabank).
- Banking law, loi n° 058-2008/AN (arts. 2, 5); National Assembly announcement of a new banking
  text adopted on 26 June 2026.
- HUB2 — pay-in/pay-out operations and settlement requests documentation.
- CinetPay — API Direct and terms of service (balance availability within 8 days, freezes).
- pawaPay — markets page and Split Payments documentation.
- FedaPay — payment methods, Marketplace account and sub-accounts, funds availability page.
- PayDunya — SoftPay and disbursement API documentation.
- LigdiCash — merchant account, payout and settlement FAQ.
- Orange Burkina — merchant payment page and Orange Money FAQ.

---

## 2. Restated so it can be answered

> **Q-002:** who holds the buyer's money between payment and release, and under which written
> contract? And what does the MVP do if no lawful mechanism is confirmed before launch?

One line per choice:

1. **Holder** — A (licensed payment institution) / B (bank escrow convention) / C (marketplace
   sub-accounts) / E (no fund holding in the MVP): __________
2. **If no written mechanism before launch** — no live payment (test adapter) / no escrow claim
   (direct payment) / delay the launch: __________
3. **`HELD` meaning** — confirmed held by the holder before the escrow row moves to `HELD`
   (recommended) / accept with the current rule: __________

---

## 3. One-line summary

**Recommendation: let a licensed payment institution (InTouch or Kerry Payments) hold the funds in
a cantonnement account and release them on NAFA's instruction, with a bank escrow convention as
alternate; NAFA never holds the funds; if no written mechanism is confirmed before launch, do not
claim an escrow — test adapter only or direct payment without escrow.**
