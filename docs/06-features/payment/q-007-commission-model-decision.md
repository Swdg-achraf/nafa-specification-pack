# Q-007 — initial commission model, calculation and collection moment, refund treatment: decision brief

**Status:** DECIDED 2026-12-26 — recommendations adopted on payer (A), rate (A, 10 %),
calculation and collection (A) and housekeeping; the refund treatment of a non-zero payment is
option B (commission kept in full); a full refund earns zero commission; see §0. This brief is
not legal advice.
**Owner:** product owner, with accounting/legal input.
**Bounded by:** Q-013 §9.5 / amendment **A3** (representation decided 2026-11-12: nullable
commission snapshot on `bookings` + ledger), Q-001 (payment provider: one aggregator, fees
2.5–3.3 % collection), Q-002 (escrow: account per operator held by a licensed actor, `HELD` on
holder confirmation, a refund is a new payout), Q-004 (legal note, entity, taxes to confirm),
Q-006 (dispute outcome `CLIENT_FAVORED` / `PROVIDER_FAVORED` / `PARTIAL` — open), Q-003 (KYC —
decided), CAT-003 (`pricing_rules`), ESC-002 / ESC-004, P3-03 and P7-10.

---

## 0. Outcome — DECIDED 2026-12-26

The owner adopted the recommendations on who pays, the rate, the calculation and collection
moment, and the housekeeping rules, and chose **option B** for the refund treatment of a
non-zero payment:

- **Who pays — option A:** the **provider**. The client pays the displayed price
  (`agreed_amount`); the commission is deducted from the provider's payout
  (`provider_payout_amount = agreed_amount − commission_amount`).
- **Rate model — option A:** one **global default rate of 10 %** (`0.1000`), with an
  **optional per-category override**; no provider-specific rate and no volume tiers in the MVP.
  The rate is stored as a ratio on the booking snapshot; a new rate applies only to bookings
  created after its effective date, with written notice to providers (30 days).
- **Calculation and collection — option A:** the commission is **calculated and snapshotted at
  booking creation** (offer accepted → booking), before payment; it is **collected at
  release**: the holder pays the provider the net `provider_payout_amount` and NAFA the
  commission (`NAFA_COMMISSION_REVENUE`), with ledger entries posted in the same transaction
  as the release. A failed payment or a cancelled booking creates no revenue. **Without an
  escrow (the Q-002 fallback), the collection route is not settled by this answer** (the brief
  proposed a monthly invoice; to settle with the Q-001 / Q-002 contract terms).
- **Refund treatment — full refund earns zero commission; non-zero payment keeps the
  commission in full (option B):**
  - cancelled before any service (client cancels in time, provider cancels, provider no-show)
    or dispute `CLIENT_FAVORED`: **full refund of `agreed_amount`; NAFA earns 0 commission**;
  - dispute `PROVIDER_FAVORED`: no refund; the provider gets `provider_payout_amount`; NAFA
    keeps the commission;
  - dispute `PARTIAL` (client refunded `R`, provider keeps `agreed_amount − R`, non-zero):
    **the commission is kept in full** as snapshotted at booking — no prorating;
  - refunds are **reverse ledger entries** derived from the dispute decision (ESC-004); they
    never edit the booking snapshot;
  - **left to settle in ESC-004:** a partial refund that leaves the provider less than the
    full commission (how the shortfall is borne) is not covered by this answer;
  - **operator / holder fees on a refund:** not settled by this answer (the brief recommended
    NAFA's cost); to confirm with the Q-001 / Q-002 contract terms.
- **Housekeeping:** commission rounded to the nearest currency unit (XOF: nearest franc, half
  up); `provider_payout_amount = agreed_amount − commission_amount`; no minimum fee;
  `commission_amount` is the total amount kept by NAFA, tax included if any (VAT and invoicing
  treatment added to the Q-004 legal note).
- **Schema:** no change to v1.2. The booking snapshot stays the representation (A3). The
  optional per-category override has **no storage in the artifact**: the comment on
  `pricing_rules` states that commission is not stored on price rules (A3). A future schema
  decision (v1.3) fixes where the rate configuration lives (a category attribute or a
  `commission_rules` table) when `CAT-001` lands; payout code keeps failing closed on NULL
  snapshot columns until a rate source is configured.

The rest of this brief is kept as the record of what was weighed.

---

## 1. What the question actually means

### 1.1 As written

From `OPEN_QUESTIONS.md`:

> **Q-007 | Commission |** What is the initial NAFA commission model and when is it
> calculated/collected?

The **representation** is already decided (Q-013 §9.5, 2026-11-12): a nullable snapshot on
`bookings` (`commission_rate` 0–1, `commission_amount`, `provider_payout_amount`,
`commission_amount + provider_payout_amount = agreed_amount`, immutable after acceptance by
`trg_booking_terms_immutable`) and the append-only financial ledger as the accounting record.
What stays open is the **product model**:

1. **who pays the commission** — the provider (deducted from his payout) or the client (added on
   top of the price);
2. **the rate and its source** — global, per category, per provider, tiered; initial value;
3. **when it is calculated** and **when NAFA actually gets the money**;
4. **what happens to the commission on a refund** — full refund, partial refund, cancellation;
5. the housekeeping rules: rounding, rate changes, who bears the operator's fees.

### 1.2 What the pack already fixes

- **Snapshot at booking:** `agreed_amount` is what the client pays for the booking; the three
  commission columns stay `NULL` until the model is answered; **payout code must fail closed on
  NULL** (never assume 0 %). Once written, the terms cannot change
  (`trg_booking_terms_immutable`).
- **ESC-002:** release is triggered by `COMPLETED`; amount from the booking snapshot; ledger
  entries for commission and payout; idempotent per booking.
- **ESC-003:** an open dispute freezes the escrow; no `FROZEN → RELEASED` without a recorded
  decision.
- **ESC-004:** refund path writes reverse ledger entries from the dispute decision; the commission
  refund policy is **Q-007**.
- **Q-002:** a Mobile Money payment is irrevocable; a refund is a **new payout** by the holder
  (its own rules and fees). `HELD` only on the holder's confirmation.
- **Q-001:** collection fees are around **2.5–3.3 %** through an aggregator (pawaPay published:
  Orange 3.3 %, Moov 3 %; Moov payout 2 %); direct operator contracts are around **1.2–2 %**
  (Orange Money) and **1–1.5 %** (Moov Money), payout/settlement around **0.5–1 %**. Exact fees
  come from the signed contract.
- **Currencies:** default `XOF`, no minor unit; another currency would need its own rounding.
- **Ledger vocabulary reserved in Q-013 §9.5:** `account_code = NAFA_COMMISSION_REVENUE` (credit),
  provider payable for the payout leg, `reason_code = 'COMMISSION'`. The vocabulary is plain text
  in the schema; the list is confirmed when the payout slice lands.
- **Q-004 (decided 2026-12-26):** the entity stays neutral until counsel decides; the legal note
  confirms tax treatment (VAT on the commission, invoicing) — not invented here.

### 1.3 The market frame (sources in §1.11; 2026-12-26)

| Reference | What it shows |
|---|---|
| NeoShop (Burkina Faso marketplace, CGU) | **10 % seller commission**, buyer pays the displayed price; commission includes payment fees; **30 days' notice** before a rate change; paid orders keep the rate in force at payment |
| Kolonell (marketplace guides, 2026) | Marketplace commission commonly **5–20 %**, typical **15 %**; West African marketplaces in 2026 at **8–20 %**; the commission must cover PSP fees (~1.5 % in their example), support and margin; payout cost (~1 %) weighs on the margin; volume-tiered rates are an option |
| Konekta (Senegal/Côte d'Ivoire) | Subscription 2,000 FCFA/month + **2 %** per sale, or **3 %** for peer listings |
| Mobile Money operator pricing (Burkina, 2026) | Client payment is free for the buyer; the merchant bears the fee: Orange 1.2–2 % (cap 2,500 FCFA), Moov 1–1.5 % (cap 2,000 FCFA); settlement ~0.5 % |
| Aggregators (Q-001) | Collection 3.3 % (Orange) / 3 % (Moov), Moov payout 2 %, per the published pages — to confirm in the signed contract |

**Reading for NAFA:** a commission of **10 %** is a common, defensible starting point for a local
services marketplace and leaves a margin after the aggregator's ~3 % collection and ~2 % payout;
15 % is the market's upper common value but heavier for small providers; below 8 % covers the
aggregator's fees with little left. The final value also depends on holder fees (Q-002, not yet
quoted).

### 1.4 The choices that are really the owner's

#### Sub-decision 1 — who pays the commission

| | Payer | Assessment |
|---|---|---|
| **A — recommended** | **The provider**: the client pays the displayed price (`agreed_amount`); the commission is **deducted from the provider's payout** (`provider_payout_amount = agreed_amount − commission_amount`) | Matches the schema (`commission + payout = agreed_amount`), matches Mobile Money habits (buyer pays the displayed price; fees on the merchant side) and keeps the client's checkout simple. The provider sees the rate before accepting an offer |
| **B** | **The client**: the commission is added on top of the service price; the provider receives the full price | More transparent for the provider, but the client pays more than the displayed price (consumer information rules, surprise at checkout) and the payment amount must include the fee in `agreed_amount`; conversion drops |
| **C** | **Split**: a small fixed client fee + a reduced provider rate | More revenue, but two fees, two disclosures and two refund rules for an MVP |

#### Sub-decision 2 — rate model and source

| | Model | Assessment |
|---|---|---|
| **A — recommended** | **One configured global default rate**, with an **optional per-category override** in `pricing_rules` (the category rate wins, else the global rate); no provider-specific rate in the MVP; no volume tiers | Simple, explainable, fits `pricing_rules` and the booking snapshot; categories that are more costly to serve (heavy payment volume, more disputes) can be adjusted without a schema change; provider-specific deals and tiers are added later as a new rule |
| **B** | **One single global rate**, no override | Simplest; a category that cannot afford the rate has no adjustment short of changing the global rate |
| **C** | **Per category only** from day one | Forces a rate on every category before launch; more configuration work |
| **D** | Tiered by provider volume or revenue | Retention-friendly for large providers, but a snapshot rule with thresholds and monthly volume tracking — not an MVP need |

The rate is stored as a **ratio** (`0.1000` = 10 %), on the booking, with the amount rounded by the
application (see sub-decision 5). **Rate change rule:** a new rate applies **only to bookings
created after its effective date** (the snapshot protects the others); providers are notified with
a written notice (market practice: 30 days).

#### Sub-decision 3 — when it is calculated and when NAFA collects it

| | Calculation | Collection | Assessment |
|---|---|---|---|
| **A — recommended** | **At booking creation** (offer accepted → booking), snapshot written before payment | **At release**: the escrow is released on NAFA's instruction; the holder pays the provider the **net** amount (`provider_payout_amount`) and NAFA the commission (`NAFA_COMMISSION_REVENUE`); ledger entries posted in the same transaction as the release | The commission is earned when the service is completed and paid from money that exists; a failed payment or a cancelled booking never creates revenue; a dispute keeps the money frozen with the holder until the decision. If Q-002 falls back to no escrow (direct payment), the collection route becomes a **monthly invoice to the provider** for completed bookings — recorded as the fallback |
| **B** | At booking creation | **At payment**: the commission is taken out of the payment before the escrow; the escrow holds only the provider's share | Immediate cash, but an open dispute cannot refund the full `agreed_amount` (part is already NAFA revenue), and the escrow amount no longer equals the booking amount — it conflicts with the Q-002 freeze and refund rules |
| **C** | At booking creation | **Monthly invoice** to the provider for every completed booking | Works even without escrow; but NAFA carries the collection risk, issues invoices, and chases unpaid providers |

#### Sub-decision 4 — refund treatment

The booking snapshot is **immutable**: a refund posts **reverse ledger entries** derived from the
decision (ESC-004); it never edits `commission_rate` or `commission_amount` on the booking.

| Case | Recommended rule (option A) |
|---|---|
| Cancelled before any service (client cancels in time, provider cancels, provider no-show) | **Full refund of `agreed_amount` to the client; NAFA earns 0 commission**; provider gets 0 |
| Dispute outcome `CLIENT_FAVORED` | **Full refund of `agreed_amount`; NAFA earns 0 commission** |
| Dispute outcome `PROVIDER_FAVORED` | **No refund**; provider gets `provider_payout_amount`; NAFA keeps the commission |
| Dispute outcome `PARTIAL` (client refunded R, provider keeps `agreed_amount − R`) | **Commission applies only to the amount the provider keeps**: `commission = round(rate × (agreed_amount − R))`; the client's refund includes the share of commission on R; reverse entries post the difference from the original commission |
| Operator / holder fees on a refund | **NAFA's cost** (the refund is a new payout, Q-002); they are never deducted from the client's refund or added to the provider's share |

| | Refund policy | Assessment |
|---|---|---|
| **A — recommended** | Full refund ⇒ zero commission; partial refund ⇒ commission **prorated to the amount kept by the provider**; provider-favoured ⇒ commission kept; operator/holder fees are NAFA's cost | Fair and easy to explain ("NAFA takes its commission only on what the provider actually earns"); prevents earning from a failed service; matches the reverse-ledger design |
| **B** | Commission **kept in full** on any non-zero payment, whatever the dispute outcome | Simpler ledger, but NAFA earns on a service judged defective, and the client is refunded less than expected — a trust and dispute cost |
| **C** | A **fixed case fee** on top of the prorated rule (e.g. for a dispute) | Extra revenue and a deterrent to abusive claims, but a new fee code, a new disclosure and a new debate; later decision once disputes have data (Q-006) |

#### Sub-decision 5 — housekeeping rules

| | Rule | Recommended |
|---|---|---|
| **Rounding** | Commission rounded to the nearest currency unit (XOF: nearest franc, half up); `provider_payout_amount = agreed_amount − commission_amount` so the sum is exact by construction | **Yes** |
| **Rate change** | Applies only to bookings created after the effective date; written notice to providers (30 days) | **Yes** |
| **Minimum fee** | None in the MVP (a minimum would need another column or rule) | **Yes (none)** |
| **Taxes** | The snapshot's `commission_amount` is the total amount NAFA keeps, tax included if any; VAT/invoicing treatment is confirmed with the accountant and counsel (Q-004 legal note); a later tax change does not rewrite old snapshots | **Yes** |
| **Rounding in refunds** | `PARTIAL` refund: the commission on the kept amount is rounded once, in XOF, then the refund is computed from it; no fractional franc in the ledger | **Yes** |

### 1.5 What Q-007 is **not**

| Not this question | Where it is decided |
|---|---|
| Commission representation (snapshot on `bookings` + ledger) | **Q-013 §9.5 / A3** — decided 2026-11-12 |
| Commission applied to a disputed case, authority matrix, SLA, evidence | **Q-006** — open (defines `R` and the outcome) |
| Payment provider fees, contract, aggregator | **Q-001** — decided 2026-12-26; fees per signed contract |
| Escrow holder, refund mechanics (new payout) | **Q-002** — decided 2026-12-26 |
| Pricing baseline per category, units | **CAT-003** — `pricing_rules` exists; commission is not stored on price rules |
| Tax, entity, invoicing law | **Q-004** legal note — open point |

### 1.6 Why the answer is not obvious

- **Fees move the floor.** With an aggregator, collection (~3–3.3 %) plus payout (~2 %) can reach
  ~5 % of a transaction before the holder's fees; a 5 % commission may net nothing. The signed
  contract (Q-001) and holder terms (Q-002) are not yet known — the rate may need a revision once
  the quotes are in.
- **Escrow makes the collection moment a trust decision.** Taking the commission at payment feels
  simpler, but it makes a full refund impossible from the escrow and breaks the freeze rule.
- **The market is diverse.** Rates from 2 % + subscription to 15 % exist in the region; no
  Burkina-specific study for services was found. The brief relies on a Burkinabè marketplace
  (10 %), regional guides (8–20 %), and payment cost data.
- **Partial refunds are the real case.** Most disputes end in an arrangement; the prorated rule
  decides who bears the commission on the refunded part.
- **The snapshot is immutable by design.** Whatever is answered, refunds must be modelled as new
  ledger entries, not as an edit of the booking's rate.

### 1.7 Recommendation

1. **Who pays — option A:** the **provider** pays; the client pays the displayed price; the
   commission is deducted from the provider's payout.
2. **Rate model — option A:** one **global default rate**, **10 %** as the initial value, with an
   optional **per-category override**; no provider-specific rate and no tiers in the MVP; a new
   rate applies only to bookings created after its effective date, with 30 days' notice.
3. **Calculation and collection — option A:** snapshot at **booking creation**; revenue earned and
   collected at **release** (the holder pays the provider net and NAFA the commission); ledger
   entries in the release transaction; if Q-002 falls back to no escrow, the commission is
   **invoiced monthly** to the provider for completed bookings.
4. **Refunds — option A:** full refund ⇒ zero commission; `PARTIAL` ⇒ commission prorated to
   what the provider keeps; `PROVIDER_FAVORED` ⇒ commission kept; operator/holder fees are NAFA's
   cost; refunds are reverse ledger entries, never an edit of the booking snapshot.
5. **Housekeeping:** rounding to the nearest franc, no minimum fee, `commission_amount` is the
   total kept by NAFA (tax included if any), tax treatment in the Q-004 legal note.

### 1.8 What changes when it is answered

- `OPEN_QUESTIONS.md`: Q-007 → `DECIDED (date)`, with payer, rate, source, collection moment and
  refund rule recorded; the "blocks" row becomes `— (decided)` where it applies.
- `docs/06-features/payment/README.md` and `docs/06-features/escrow/README.md`: the chosen model
  recorded.
- `requirements/backlog.md`: `ESC-002`, `ESC-004`, `CAT-003` (rate source) and `PAY` payout
  criteria updated with the model.
- `docs/04-data/q-004-regulatory-privacy-decision.md` / legal note: the VAT/invoicing question on
  the commission added.
- Execution dossier and workbook: Q-007 row, P3-03, P7-08, P7-10 updated.
- Still open next to it: Q-005, Q-006, Q-008, Q-009, Q-011, Q-012.

### 1.9 Sources consulted (2026-12-26)

- NeoShop Burkina Faso — CGU (10 % seller commission, displayed price, 30 days' notice, rate at
  payment).
- Kolonell — marketplace commission guides 2026 (5–20 %, typical 15 %, 8–20 % West Africa; PSP
  cost; payout cost; tiered model example).
- Konekta — seller terms (subscription + 2 % / 3 %).
- Simiz — Burkina Faso mobile money merchant fees 2026 (Orange 1.2–2 % capped, Moov 1–1.5 %
  capped, Wizall ~1 %, settlement ~0.5 %, buyer pays no fee).
- Q-001 brief (aggregator fees: pawaPay 3.3 % / 3 % / payout 2 %) and Q-002 brief (refund is a
  new payout; holder terms to confirm).
- Q-013 §9.5 (A3 representation, accountable codes, rounding in the application).

---

## 2. Restated so it can be answered

> **Q-007:** who pays the commission, at which rate and from which source, when is it calculated
> and collected, and what happens to it on a refund?

One line per choice:

1. **Payer** — A (provider, deducted from payout) / B (client, on top) / C (split):
   __________
2. **Rate model** — A (global default + optional category override) / B (single global) / C (per
   category only) / D (tiers): __________
3. **Initial rate** — 10 % / 15 % / 12 % / 8 % / other: __________
4. **Collection** — A (snapshot at booking, collected at release via the holder; monthly invoice
   if no escrow) / B (at payment) / C (monthly invoice always): __________
5. **Refund treatment** — A (full refund ⇒ zero commission; partial ⇒ prorated; provider-favoured
   ⇒ kept; operator fees NAFA's cost) / B (kept in full) / C (prorated + fixed case fee):
   __________
6. **Housekeeping** (rounding to the franc, no minimum fee, 30 days' notice, tax included in
   `commission_amount`) — yes / no: __________

---

## 3. One-line summary

**Recommendation: the provider pays a 10 % commission (global default, optional category override)
snapshotted at booking creation and collected at escrow release, with full refunds earning zero
commission and partial refunds prorated to what the provider keeps.**
