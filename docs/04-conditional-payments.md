# Digital euro conditional payments and value-added services

> **Draft.** Planning document. Not legal advice. Not an implementation spec.

**Status.** Product plan for a *private-layer* offering built by a distributing payment service provider (PSP) on top of a digital euro wallet. It is not a Eurosystem product, not programmable money, and not a bid to join the closed 2027 beta pilot.

**Company default:** [00-decisions](00-decisions.md) — VAS ships in Phase C after the free wallet. Official-app first; own-app is a gated add-on and is required before VAS screens the Eurosystem app will not host.

**Hard constraints used throughout this plan**

| Constraint | Consequence for this offering |
|---|---|
| The digital euro is never programmable money. The Eurosystem will not programme spending restrictions. | Conditions live in a PSP-owned conditionality layer. The unit of money stays ordinary, fungible digital euro. |
| Basic consumer wallet functions are free. | This product is a chargeable value-added service (VAS), not a basic scheme service. |
| Official VAS examples include conditional payments, loyalty programmes and pay-on-delivery. | Those are the only extras treated as scheme-aligned. Anything else is labelled a hypothesis. |
| ECB innovation platform (Feb–May 2025) identified conditional payments as a key innovation driver. Tested contexts: online shopping, insurance, mobility, B2B. | MVP verticals are chosen from those tested contexts. B2B is deferred because the first digital euro release is not designed for B2B use cases. |
| Core capability is reservation of funds on the Eurosystem settlement layer. PSPs build the extra technical layer. | Do not invent Eurosystem APIs beyond create / retrieve / update / manage / cancel / expire reservations, plus the already-specified waterfall / reverse-waterfall and REST DESP interface. Unknown production surfaces are open questions. |
| Settlement is on a centralised Eurosystem ledger, not DLT. | No smart-contract money, no on-ledger condition scripts, no token programming. |
| Regulation on the establishment of the digital euro is not adopted. Draft scheme rulebook v0.91 (2 July 2026) is non-binding and must not be used for implementation. | Design against principles and tested capabilities, not a frozen API or a fee schedule. |
| No official fee cap for VAS has been published. Proposed merchant-service-charge caps in the draft Regulation are not adopted and do not apply to VAS. | All prices below are **HYPOTHESIS**. |

**Working timeline (legislation-gated)**

| Phase | When | Relevance to this offering |
|---|---|---|
| Preparation phase closed | Oct 2025 | Innovation-platform findings and reservation-of-funds design exist. |
| Regulation (working assumption) | 2026 | Issuance considered only after adoption. Annexes on basic vs additional services may still change. |
| Rulebook | v0.91 Jul 2026, still flexible | Optional / additional-service treatment of VAS is not final. Functionality roll-out plan for scheme participants is not finalised. |
| Closed industry pilot | Mid / 2H 2027, 12 months, 36 selected PSPs | Out of scope. A new provider cannot join. Learn from public findings only. |
| Potential first issuance | During 2029 | Earliest moment a live VAS can sit on legal-tender digital euro. |
| Wallet basic services go-live | After scheme adherence, certification and issuance | Hard dependency. VAS ships after, not instead of, the free wallet. |

---

## 1. Product definition versus programmable money

### 1.1 What this product is

A **conditional payment** is a payment the *user* authorises in advance, which the *PSP* then completes, cancels or expires when a condition the user chose is verified. Official examples: funds reserved at checkout and released only after the buyer confirms delivery; an insurance reimbursement released when a claim is approved; a mobility fare reserved at tap-in and settled at the best available price at tap-out.

Mechanically the product is two layers:

1. **Settlement layer (Eurosystem).** Reservation of funds: the specified amount is temporarily blocked in the payer’s holding. The available balance falls; the funds are not transferred. Reservations can be created, retrieved, updated (amount or expiry), cancelled, or allowed to expire. Unused funds return to the available balance. Reverse waterfall can fund a shortfall from the linked account; waterfall can defund a merchant who must stay at a zero holding limit.
2. **Conditionality layer (this PSP).** The condition, the evidence that it was met, the parties, the dispute path and the commercial terms. Conditions are stored *externally*. The Eurosystem never sees why the reservation exists.

The money that sits under a reservation is still ordinary digital euro: unremunerated, individually capped, 1:1 with cash and deposits, spendable for any legal purpose once released back to the available balance.

### 1.2 What this product is not

| Programmable money (forbidden) | Conditional payment (this product) |
|---|---|
| The *unit of money* can only be spent on predefined goods, merchants, times or places (a voucher). | The *transfer* is held until a user-chosen condition is met. After release or expiry the euro is unrestricted. |
| The issuer (Eurosystem / state) programmes the restriction. | The user opts in. The PSP operates the rule. The Eurosystem does not programme spending. |
| Breaks fungibility: one digital euro would not always equal one cash euro. | Preserves fungibility. Reserved funds are still digital euro, just not yet available. |
| Would let a public authority restrict what people may buy. | Would let a shopper choose “pay when delivered”, a passenger choose “charge the best daily fare”, or a policyholder choose “pay the garage when the claim is approved”. |

The ECB’s own wording is the product boundary: programmable money is “a digital form of money used for a predefined purpose, like a voucher, with limitations on where, when or with whom it can be used”. The digital euro “would never be programmable money, but it could facilitate conditional payments (for example, if a customer buys something online and chooses the option to pay on delivery)”.

**Product rule.** Every user-facing screen, merchant contract and engineer ticket must describe a *user-authorised transfer rule*, never a *restricted euro*. Features that look like merchant allow-lists, category blocks, expiry of the money itself, or geographically locked balances are out of scope and are a compliance incident if proposed.

### 1.3 Who the product is for

| Party | What they get | What they pay |
|---|---|---|
| Consumer | Safer online checkout, simpler refunds, tap-and-go mobility, optional loyalty later. Basic send / receive / fund / defund stay free. | Only if they opt into a named VAS. No fee for refusing VAS. |
| Merchant / operator | Guaranteed funds without taking the money before the condition; fewer disputes; pan-euro-area reach via one PSP conditionality contract. | VAS fee to this PSP (**HYPOTHESIS**, §6). Distinct from any capped merchant service charge on a *basic* digital euro payment. |
| This PSP | The official private-layer revenue path on top of a free basic wallet. | Build and run the conditionality layer; remain fully responsible under payment, AML, data-protection and consumer law. |
| Eurosystem / DESP | Unchanged: issue and settle a public liability; provide reservation of funds; do not see identities or condition logic. | Nothing from this VAS. |

---

## 2. MVP: reservation-of-funds conditional payments

### 2.1 Recommendation

Ship **one generic conditionality product** and attach **two launch verticals**. Keep a third vertical as the first expansion, not as launch scope.

| Rank | Vertical | Condition the user authorises | Why this is MVP / not |
|---|---|---|---|
| **MVP-1** | **Online shopping — delivery-confirmed release** | “Reserve €X at the merchant. Release to the merchant when I confirm delivery (or when the agreed timeout and evidence rule fire). Cancel / expire and return the funds if the goods are not delivered.” | Official FAQ example. Innovation-platform pioneers and visionaries both tested it. Closest analogue to card pre-authorisation, so merchants already understand the economics. Highest consumer-protection story. Reuses the acquiring / e-commerce path the wallet already needs. |
| **MVP-2** | **Shared mobility and public transport — tap-and-go with fare finalisation** | “Reserve up to €X when I tap in / unlock. Update the reserved amount as the journey progresses. Settle the best available fare (including a daily cap if the operator provides one) at tap-out or end of day. Expire unused headroom.” | Officially tested. The only launch vertical that *requires* reservation **update** (amount and expiry), which is the distinctive Eurosystem capability. Pan-European reach is a real gap versus national transport apps. High frequency, low value — good for proving operations. |
| **First expansion, not launch** | **Insurance — claim or delay reimbursement** | “Reserve or later pay €X to the garage / claimant when the insurer’s claim system marks the claim approved, or automatically refund a ticket when the operator flags a delay beyond the policy threshold.” | Officially tested and a strong trust story, but the oracle is a regulated insurer or operator feed, not a checkout or tap event. More legal drafting, more partners, slower sales cycle. Build the engine so this vertical can plug in; do not make launch depend on it. |
| **Explicitly deferred** | **B2B milestone / split payments** | Milestone release, split to several suppliers, cross-currency. | Pioneers tested related P2B patterns, but the Eurosystem has stated that the **first version of the digital euro will not include B2B use cases**. Cross-currency is also out of the first release. Do not sell B2B digital-euro escrow as an MVP. |

**Why two verticals, not three, at launch.** One engine, two adapters. Online shopping proves the hold-and-release path that merchants already buy. Mobility proves amount-update, expiry and high-volume oracles. Insurance reuses the same engine once those two are stable. Adding insurance at launch would couple go-live to a second heavily regulated industry.

### 2.2 MVP product shape

Name working title: **Hold & Release**.

What the customer opts into:

1. A **mandate** (PSD2-style consent, not a programmed euro) stating the maximum amount, the payee or payee class, the condition, the evidence source, the timeout, and what happens on timeout / dispute.
2. A **reservation** created on the Eurosystem settlement layer for that amount (or a headroom amount for mobility).
3. A **release, partial release, update, cancel or expiry** initiated by this PSP only after the conditionality layer records a verified outcome.
4. A **receipt and dispute handle** that is a VAS artefact, distinct from the scheme’s basic dispute process.

What we will not ship in MVP:

- Courier-device confirmation (that is the later pay-on-delivery extra, §3).
- Loyalty, cashback, vouchers, group-buy, subscriptions.
- Offline conditional payments. Reservation is an online settlement-layer function. Offline is a proximity NFC transfer of tokens on a secure element; mixing the two is an open question (§10).
- Any condition that restricts *where the money may later be spent*.
- Cross-PSP portable condition objects unless and until the rulebook defines them.

### 2.3 Condition catalogue for MVP

| Condition type | Vertical | Evidence (oracle) | Success action | Failure / timeout action |
|---|---|---|---|---|
| Buyer delivery confirmation | Shopping | User confirm in wallet, plus optional carrier tracking status if the merchant supplies it | Full or partial release to merchant | Cancel reservation; funds return to available balance |
| Merchant / carrier non-delivery | Shopping | Carrier “exception / undeliverable” or timeout with no confirm | Cancel | Same |
| Tap-in / vehicle unlock | Mobility | Operator tap or unlock event | Create reservation for headroom €X | None |
| In-trip update | Mobility | Operator meter / distance / time | Update reserved amount or expiry; reverse-waterfall if short | If update fails, keep last good reservation |
| Tap-out / daily fare cap | Mobility | Operator tap-out or end-of-day fare | Release exact fare; cancel unused headroom | If no tap-out by expiry, apply operator no-tap-out rule then expire remainder |
| User cancel before condition | Both | User cancel, if the mandate allows | Cancel reservation | Merchant notified; no transfer |

Partial release is in MVP (damaged item, shorter trip than headroom). Split-to-several-payees is not.

### 2.4 Why not other tested ideas at launch

| Idea | Source | Why later |
|---|---|---|
| Automated escrow without a third-party escrow agent | Visionaries / pioneers | That *is* Hold & Release. Do not rebrand it as a separate product. |
| Milestone / crowdfunding / online-course drip | Pioneers, financial services | Extra state machine, extra consumer-credit and crowdfunding law. |
| Group purchase / pooled reservation | Pioneers, retail | Multi-payer coordination is a different product. |
| Usage-based subscription and energy micropayments | Visionaries | Needs recurring-mandate design and (for energy) a regulated meter oracle. |
| Machine-to-machine / IoT | Visionaries | Identity of the machine, liability, and AML on non-human initiators are unsolved. |
| Supervised wallets for children | Visionaries / pioneers | Inclusion topic for the *basic* wallet and for legal guardianship, not a VAS launch. |

---

## 3. Later extras on the private layer

These extras are in-scope only if they stay optional, user-authorised, and commercially charged. They must not leak into the free basic wallet.

| Extra | Fit with official private layer | Depends on | Earliest phase |
|---|---|---|---|
| **Courier-integrated pay-on-delivery** | Explicit official example (FAQ Q20 / Q21; visionaries). Stronger evidence than buyer-confirm: the courier device records handover, then reserved funds release. | MVP-1 live; last-mile carrier SDK; device certification if the courier device initiates a payment message | Phase 2 |
| **Loyalty programmes** | Explicit official VAS example (FAQ Q6). Cashback, vouchers or discounts *funded by the merchant / this PSP in ordinary digital euro or as a private-ledger point*, never as a restricted digital euro. | E-receipt or payment-reference hook; merchant funding source | Phase 2 |
| **Integrated e-receipts** | Innovation-platform visionaries; strongly encrypted, visible only to buyer and seller. Helps returns, warranties, loyalty. | Merchant item-level feed; archive provider; GDPR lawful basis | Phase 2 |
| **Automated returns / refunds** | Pioneers e-commerce scenario: return window + merchant “goods received back” triggers a B2P refund. | MVP-1; acquiring refund path (already a tested flow: merchant funds, pays user, waterfall / reverse waterfall) | Phase 2 |
| **Usage-based and subscription mandates** | Pioneers / visionaries. Pre-authorise a ceiling; release the measured amount. | Recurring-mandate legal basis; operator meter | Phase 3 |
| **Split payments** | Pioneers (marketplace → supplier + courier + platform). | Multi-payee reservation or multiple linked reservations. Production API support unknown. | Phase 3, after API question is answered |
| **Vehicle-rental damage hold** | Pioneers, transport. Same engine as shopping hold, longer expiry, update on extension. | MVP engine; rental-operator API | Phase 3 |
| **Insurance claim / delay refund** | Officially tested. First expansion vertical. | Insurer / operator oracle; claims legal review | Phase 2 if a launch partner exists, else Phase 3 |
| **B2B milestone and split** | Tested only in a simplified environment; not in first digital euro release. | Scheme actually opens B2B holdings / use cases | Not before the scheme says so |
| **Cross-currency conditional chains** | Discussed by visionaries; Eurosystem says not in the initial release. | Future Eurosystem design | Out of plan |

**Loyalty design rule.** Loyalty must be a *private-layer reward* (points, or a separate ordinary payment from the merchant to the user). It must never be “these digital euro can only be spent at merchant X”. That would be programmable money.

---

## 4. User, merchant and PSP flows

All flows assume the user already has a live, KYC’d digital euro wallet with this PSP, a linked account, and holding-limit / waterfall machinery working. VAS is an overlay.

### 4.1 Common objects

| Object | Owner | Lives where |
|---|---|---|
| Digital euro holding, total / available / reserved balances | Eurosystem ledger, accessed via DESP | Settlement layer |
| Reservation (id, amount, expiry, payer holding, payee holding) | Eurosystem | Settlement layer |
| Mandate (condition, evidence source, timeout, fee disclosure, cancel rules) | This PSP | Conditionality layer |
| Evidence event (delivery confirm, tap-out, claim approved) | Merchant / operator / user, ingested by this PSP | Conditionality layer |
| VAS fee invoice | This PSP | Conditionality layer / billing |
| Basic payment / refund instruction | This PSP as scheme participant | DESP REST, as for any basic payment |

### 4.2 Consumer — online shopping (MVP-1)

1. User checks out at a merchant that offers **Hold & Release**.
2. Merchant (or its acquiring PSP, if different) sends this PSP a **conditional-payment request**: amount, order id, condition type `buyer_delivery_confirm`, timeout, payee alias.
3. Wallet shows a VAS screen, clearly separate from a basic “Pay now” screen: amount, merchant, condition in plain language, timeout, what happens if the parcel does not arrive, **the VAS fee if any is charged to the user** (default: none; merchant pays), and a reminder that this is an optional extra.
4. User authenticates (same SCA as a basic payment).
5. This PSP creates a reservation on the settlement layer. Available balance drops. If the available digital euro is short, reverse waterfall funds from the linked account up to the holding limit — same as a basic payment. If still short, decline. No reservation, no mandate.
6. Merchant is told “funds reserved, not received” and may ship.
7. On delivery, user taps **Confirm** in the wallet (or the carrier event arrives, if the mandate allowed that as sufficient evidence).
8. This PSP instructs a P2B payment that settles the reservation to the merchant holding. Acquiring side immediately defunds the merchant to its dedicated cash account (business users have a zero holding limit).
9. If the user never confirms and the carrier reports failure, or the timeout expires under the disclosed rule, this PSP cancels the reservation (pioneers cancelled via a zero-amount payment in the simulated environment; production cancel verb is an open question). Funds return to available balance.
10. Either party can open a **VAS dispute**. That is this PSP’s process first. Scheme basic dispute remains available for the underlying payment once it has settled.

### 4.3 Consumer — mobility (MVP-2)

1. User opts into Hold & Release for a mobility operator (or a national transport hub that this PSP has contracted).
2. At tap-in / unlock, operator sends `journey_start`. This PSP creates a reservation for the disclosed headroom (for example a daily-cap-sized amount, or a vehicle-specific ceiling). Reverse waterfall may fire.
3. During the journey the operator may send meter updates. This PSP **updates** the reserved amount or expiry. If the new amount exceeds available balance plus linked-account room, the update is rejected and the operator is told the current ceiling — the journey policy is the operator’s, not the Eurosystem’s.
4. At tap-out or end of day the operator sends the fare. This PSP releases the fare and cancels unused headroom.
5. Missed tap-out follows the operator rule that was in the mandate (for example charge the headroom, or charge a posted maximum, then expire the rest). That rule is commercial, not a Eurosystem spending restriction.

### 4.4 Merchant / operator

| Step | Shopping merchant | Mobility operator |
|---|---|---|
| Onboard | Acquiring contract + Hold & Release schedule + condition templates | Operator contract + tap event API + fare-cap policy pack |
| Integrate | Checkout: offer basic digital euro **or** Hold & Release | Existing tap / unlock stack emits start / update / end events |
| During life of the hold | See reserved / released / expired state; cannot pull funds early | See current reserved headroom; cannot pull more than reserved |
| Settlement | Instant P2B into merchant holding then waterfall out to DCA | Same, often as an end-of-day bundle if the operator prefers |
| Refunds | Basic B2P refund after a settled release; or cancel before release | Partial release already handles shorter trips; overcharge uses B2P refund |
| Fees | Pays VAS fee (**HYPOTHESIS**) plus any basic acquiring MSC | Same |

A merchant that only wants a basic digital euro payment must still be able to take one. Hold & Release is never the only way to pay.

### 4.5 This PSP (internal)

1. Authenticate the user; re-check AML on the *online* payment as for any electronic payment.
2. Validate the mandate against the allowed condition catalogue (prevents “only spend at these shops” templates).
3. Call settlement-layer reservation create / update / cancel / settle.
4. Persist condition state, evidence, and a full audit trail. The Eurosystem sees only the reservation and the eventual payment.
5. Drive merchant / operator webhooks.
6. Invoice the VAS fee to the contracted party.
7. File the VAS as an additional / optional service in the scheme attestation if the binding rulebook requires it. Until then, treat it as a private overlay and do not claim scheme certification of the condition logic.

### 4.6 Failure and edge cases

| Case | Behaviour |
|---|---|
| User kills the app after authorising | Reservation already exists. Conditionality layer continues. User can confirm or cancel later in the wallet. |
| DESP reservation create fails | No mandate becomes active. Merchant sees decline. |
| Holding limit plus waterfall still insufficient | Decline. Do not create a “partially reserved” shopping order. Mobility may refuse the trip or fall back to the operator’s own account-based product. |
| Reservation expires while a parcel is in transit | Apply the disclosed timeout rule (usually: extend once on “out for delivery”, else cancel and merchant must request a new hold or a basic payment). |
| Merchant never ships | Timeout cancel. User is not charged. VAS fee: do not charge the user; merchant fee is contractual. |
| User claims non-delivery after confirming | After release this is a refund / dispute, not a reservation cancel. |
| Cross-PSP payer and payee | Payer-side PSP owns the reservation. Payee-side PSP is just the acquiring endpoint of a basic P2B once we release. Condition portability across payer PSPs is an open question. |
| Offline user | MVP refuses the VAS and offers basic online payment or (if in a shop) basic offline proximity pay with no hold. |

---

## 5. Technical layer on top of the distributing wallet

### 5.1 What already exists underneath (do not rebuild)

| Capability | Who provides it | Use in this VAS |
|---|---|---|
| Issuance and settlement on a centralised multi-region ledger | Eurosystem | Final transfer of reserved funds |
| Reservation of funds: create, retrieve, update (amount, expiry), manage, cancel / expire; automatic funding of shortfalls | Eurosystem settlement layer | The only core capability this product is allowed to assume |
| Total vs available vs reserved balances | Eurosystem | Wallet UX and mandate checks |
| Waterfall / reverse waterfall around the unremunerated holding cap | Eurosystem + this PSP’s distribution component | Let users pay while other funds are reserved; let merchants stay at zero holding |
| Dedicated cash account (DCA) funding / defunding | This PSP as scheme participant | Merchant payout, reverse-waterfall source |
| Five DESP components over a PSD2-style synchronous REST interface: alias lookup, risk/fraud, app/SDK, offline solution, secure exchange of payment information | DESP first-ranked providers (Sapient/Tremend, Feedzai, Almaviva/Fabrick, Giesecke+Devrient, Senacor FCS) | Alias for payee; fraud signal on the *payment*; SDK only as the wallet shell. Offline component is **not** used by MVP VAS. |
| Basic access, liquidity and transaction management; minimum UX; dispute; branding; device/app certification | Scheme rulebook (draft, non-binding) | Wallet go-live prerequisite |
| Front-end: Eurosystem app **or** own app with mandatory offline SDK and minimum UX | This PSP’s wallet programme | VAS screens live in the *own-app* path. Do not assume the official Eurosystem app will host third-party conditionality UX. |

### 5.2 What this offering owns

```
                        ┌──────────────────────────────────────┐
                        │  Merchants / operators / oracles      │
                        │  checkout · tap events · claim feeds  │
                        └──────────────────┬───────────────────┘
                                           │ partner APIs (we own)
┌──────────────────────┐                   ▼
│ User wallet (own app │         ┌─────────────────────┐
│ or, if permitted,    │────────▶│  Conditionality      │
│ Eurosystem app deep  │  UX     │  layer (this PSP)    │
│ link)                │◀────────│                     │
└──────────┬───────────┘         │  mandate · catalogue │
           │ basic UX            │  evidence · dispute  │
           │                     │  billing · audit     │
           ▼                     └──────────┬──────────┘
┌──────────────────────┐                    │ reservation
│ Distribution /       │                    │ create/update/
│ funding component    │                    │ cancel/settle
│ (we own)             │                    ▼
└──────────┬───────────┘         ┌─────────────────────┐
           │                     │  Wallet back-end     │
           │                     │  DESP REST adapter   │
           │                     └──────────┬──────────┘
           │                                │
           ▼                                ▼
┌──────────────────────────────────────────────────────┐
│ DESP + Eurosystem settlement (we do not own)          │
│ reservation of funds · payments · waterfall · alias   │
│ risk/fraud · (offline unused by this VAS)             │
└──────────────────────────────────────────────────────┘
```

Modules we write are listed in §11. None of them sit on DLT.

### 5.3 Documented settlement-layer verbs versus unknown APIs

**Assumed, because they were described and tested**

- Create a reservation against an end-user holding for an amount and an expiry.
- Retrieve a reservation by unique id.
- Update reserved amount or extend expiry; trigger automatic funding to cover a shortfall.
- Observe total, available and reserved balances.
- Cancel a reservation (in the simulated environment: a zero-amount payment); otherwise auto-expire and return unused funds.
- Settle a reservation into a merchant holding, then defund via waterfall.
- B2P refund: merchant funds its holding and pays the end user.
- P2P without reservation remains a basic service, unused by this VAS.

**Open — do not code as if they exist**

| Unknown | Why it matters | Until answered |
|---|---|---|
| Production reservation resource names, idempotency, error codes, webhook vs poll | Adapter must be behind an anti-corruption layer | Build a PSP-side `ReservationPort` with a fake and a recorded-simulation adapter. No direct DESP types in domain code. |
| Whether cancel is a dedicated verb or still a zero-amount payment | UX and reconciliation | Support both in the port. |
| Whether a reservation can name a payee at create time, or only at settle time | Fraud and mandate binding | Treat payee binding as a conditionality-layer invariant; if the ledger will not store it, we will. |
| Whether one reservation can be split to several payees | Later split-payments extra | Model one reservation → one settle instruction in MVP. |
| Cross-PSP reservation visibility | A payer at bank A, merchant at bank B | MVP: payer PSP always drives the reservation; payee PSP only sees the resulting basic payment. |
| Scheme certification of the conditionality layer | May be “private overlay, no extra cert” or “annual attestation annex” | Assume private overlay plus the existing front-end / back-end / end-to-end wallet certification. |
| Official app extension points for VAS | If we must use the Eurosystem app | Prefer own-app embedding of the Eurosystem SDK. Treat official-app VAS as blocked until documented. |
| Offline reservation or deferred offline-to-online condition | Emergency / poor coverage journeys | Out of MVP. See §10. |
| Reservation vs holding-limit accounting when many small mobility holds are open | User could be “full” of reservations | Product rule: cap concurrent reservations per user; show reserved as unavailable. |
| DESP risk/fraud component features for *reservations* (not just payments) | Holds can be a fraud primitive | Call the payment fraud component at settle time; apply our own velocity rules at create time. |

### 5.4 Data and privacy

- Eurosystem continues to see only pseudonymous identifiers. Condition text, order lines, GPS, tap locations and claim files never go to DESP.
- Conditionality-layer personal data is this PSP’s GDPR responsibility. Lawful basis: contract for the VAS, plus explicit consent where the oracle is richer than payment data (carrier tracking, precise location).
- Minimisation: shopping MVP can run on user-confirm alone. Carrier tracking is optional evidence, not a prerequisite.
- Retention: mandate + evidence kept for the longer of the VAS dispute window and the AML record period that already applies to online payments.
- Loyalty and e-receipts, if added, stay in a store the Eurosystem cannot read.

### 5.5 Non-goals of the technical layer

- No DLT, no on-ledger smart contract, no “programmable token”.
- No new DESP component. We are not a DESP vendor (those lots are awarded).
- No SoftPOS kit (that is the acquiring plan, a different offering).
- No attempt to put condition logic in the official Eurosystem app unless a published SDK hook appears.

---

## 6. Pricing hypotheses

**There is no official VAS fee cap.** Basic individual use is free. The draft Regulation would let PSPs charge merchants for *basic* acquiring under a cap the ECB would later set; that cap, if it ever exists, is **not** a VAS tariff and is **not** used below. All numbers in this section are **HYPOTHESIS**.

### 6.1 Who is charged

| Party | Basic digital euro | This VAS |
|---|---|---|
| Consumer, basic send / receive / fund / defund / P2P / POS / e-com pay-now | Free (official) | Not applicable |
| Consumer, opt-in Hold & Release | Still free for the underlying euro movement | **HYPOTHESIS:** default €0. Charge the merchant / operator. A consumer fee only for a premium extra (for example courier-grade pay-on-delivery or an insurance-claim concierge) and only with a pre-contract disclosure. |
| Merchant / operator | Possible capped MSC on the *basic* payment (draft, not adopted, amount unknown) | **HYPOTHESIS:** separate VAS fee, uncapped by any published official schedule |
| This PSP | Cannot monetise basic consumer use | VAS is the intended private-layer revenue |

### 6.2 Hypothetical tariffs (not offers, not official)

Use these only for internal business-case ranges. They will be replaced after merchant interviews and after the adopted Regulation’s basic-versus-additional annex is known.

| Hypothesis id | Vertical | Suggested chargeable event | Illustrative range | Rationale (hypothesis) |
|---|---|---|---|---|
| H1 | Shopping Hold & Release | Per reservation that is created, billed to the merchant | 0.15–0.40% of reserved amount, floor €0.08, ceiling €1.50 | Sits next to, not inside, any future basic MSC. Merchants already pay for chargeback-like protection. |
| H2 | Shopping, expired / cancelled hold | Per expired reservation | €0.02–0.05 | Covers oracle and reservation chatter; cheap enough not to punish failed conversions. |
| H3 | Mobility | Per settled journey, billed to the operator | €0.005–0.02, or a monthly operator SaaS | High frequency, low value; percentage fees would dominate fares. |
| H4 | Mobility, unused reserved headroom | None | €0 | Charging for headroom would look like rent on the user’s own money. |
| H5 | Consumer premium (optional) | Per shopping hold if the *user* chose courier-grade evidence | €0.10–0.30 disclosed at mandate | Only if the merchant does not sponsor it. |
| H6 | Loyalty / e-receipt (later) | Merchant monthly platform + per issued receipt or cashback funded 1:1 by merchant | SaaS, not a % of the digital euro | Must not look like a surcharge on a basic payment. |
| H7 | Insurance (later) | Per claim file or per automated delay refund, billed to the insurer / operator | €0.20–1.00 per successful automation | Sold as claims-ops cost-out, not as a payment MSC. |

**HYPOTHESIS — what we will not do**

- No consumer fee for declining VAS.
- No “inactivity fee” on reserved funds.
- No interest / remuneration on reserved or available digital euro (holdings are unremunerated by design).
- No blending of VAS fee into a basic-payment price in a way that makes the free service de facto paid.
- No claim that a fee is “the ECB cap” or “the scheme tariff”.

### 6.3 Unit economics (hypothesis only)

A shopping hold that later settles is two DESP interactions (reserve + settle) plus our oracle and support. A mobility day may be one reserve, several updates, one settle. Until DESP processing prices to PSPs are published, treat **gross VAS revenue minus support and oracle cost** as the only modellable margin. Do not assume the Eurosystem charges us per reservation — it has said it would not charge or benefit from digital euro *transaction* fees — but PSP-to-DESP connectivity and scheme participation costs still exist and are **unknown**.

---

## 7. Compliance

### 7.1 Still not programmable money

Controls that must exist before any merchant is live:

- Condition catalogue is allow-listed. New condition types need legal + product sign-off.
- Automated review rejects templates whose effect is “money may only be spent at / on / until …”.
- User mandate always names a *transfer condition*, a *maximum amount*, and a *timeout that returns unrestricted digital euro*.
- Marketing, app store text and sales decks are forbidden from saying “programmable euro”, “purpose-bound CBDC”, “the ECB restricts spending”, or “these digital euro can only be used for X”.
- Loyalty, if added, is a private reward, not a tagged euro.

### 7.2 AML / CFT and sanctions

- Online VAS payments carry the **same** AML/CFT and customer-identification duties as other electronic payments. This PSP remains the obliged entity.
- Reservation create is not a transfer. Treat it as a pre-transfer control point: sanctions screen the payee, apply velocity / mule rules, and record the intended settle.
- Settle is the transferable event for transaction monitoring.
- Cancel / expire is not a transfer; keep it in the audit trail.
- Offline AML stays limited to funding / defunding and to Commission-set offline limits. Because MVP VAS is online-only, do not invent an offline AML path for holds.
- Business merchants: zero holding limit, so incoming releases waterfall out. Apply ordinary merchant KYC / acquiring AML.
- Conditionality-layer data (what was bought, where the scooter went) is **not** sent to the Eurosystem. It *is* in scope for this PSP’s AML if it is needed to understand the transaction.

### 7.3 Consumer protection and disclosure

Every mandate screen, confirmation and monthly statement must state, in plain language:

1. This is an **optional paid extra** (or merchant-sponsored extra). Basic digital euro payment remains available.
2. The amount is **reserved, not spent**, until the named condition is met or the hold expires.
3. The money remains ordinary digital euro. Nothing about the reservation limits later spending.
4. Timeout and dispute rules, including who decides if evidence conflicts.
5. The fee, the payer of the fee, and that there is **no official VAS fee cap**.
6. How to cancel, and whether cancel is free.
7. That the Eurosystem does not operate the condition and cannot see the order details.

Distance-selling, consumer-rights cooling-off, and (for mobility) passenger-rights rules stay with the merchant / operator. This PSP does not become the seller of the goods or the ride. The VAS contract is a payment service on top.

If a consumer fee is ever charged, treat it as a payment-service price under the then-applicable PSD2 / PSR transparency rules, not as a hidden surcharge on legal tender.

### 7.4 Other legal

| Topic | Position |
|---|---|
| Licence | Same PSD2 account-servicing authorisation already required to distribute the wallet. VAS is an additional payment service, not a reason to drop the licence. |
| Scheme | Adhere to the binding rulebook when it exists. Until then, do not claim scheme-certified conditionality. Outsourcing the conditionality layer does not move scheme or AML responsibility. |
| Draft Regulation Annex I / II | Proposed split of basic vs additional services (additional includes conditional payments) is **not law**. Re-map the catalogue the day the Regulation is adopted. |
| GDPR / ePrivacy | Condition oracles that use location or device identifiers need a separate lawful basis. |
| Insurance vertical | Distributing a claim-payment rail is not insurance mediation if we never advise on or underwrite the policy. Re-check before selling to insurers. |
| Crowdfunding / credit-like drip pays | Out of MVP because they can become crowdfunding or consumer-credit products. |
| Sanctions / restrictive measures | Same as basic online payments. A reservation to a newly listed payee is cancelled, not settled. |

---

## 8. Workstreams and dependencies on wallet go-live

VAS is a second product. It does not substitute for the free distributing wallet.

### 8.1 Wallet must already do

| Wallet capability | Why VAS cannot start without it |
|---|---|
| PSD2 account-servicing licence kept current | Legal precondition to be a distributing PSP |
| Scheme adherence, certification (front-end, back-end, end-to-end), annual attestation | No production DESP access otherwise |
| DCA access, funding / defunding, waterfall / reverse waterfall | Reservations and merchant payouts will fail at the holding limit |
| Online P2B, B2P refund, alias lookup | Settle and refund paths |
| KYC / AML for online payments | Same duties attach to VAS settles |
| Own-app + Eurosystem SDK (preferred) or a documented official-app hook | Place to render the mandate |
| Minimum UX and branding for *basic* services | VAS screens must sit beside, not inside, those journeys |
| Acquiring relationship or partner for shopping MVP | Merchant cannot receive the release otherwise |

### 8.2 Workstreams (this offering only)

| ID | Workstream | Owns | Depends on |
|---|---|---|---|
| W1 | Product and condition catalogue | Product | Legal sign-off that no condition is programmable money |
| W2 | Conditionality engine | Engineering | W1; `ReservationPort` contract |
| W3 | DESP / wallet adapter | Engineering | Production or sandbox reservation API (**blocked** until published); wallet back-end |
| W4 | Mandate, SCA, disclosure UX | Design + app | Wallet own-app; consumer-protection copy |
| W5 | Shopping adapter (checkout + acquiring) | Engineering + partnerships | Wallet acquiring path; merchant sandbox |
| W6 | Mobility adapter (tap / fare events) | Engineering + partnerships | Operator API; W2 update/expiry support |
| W7 | Billing and merchant contracts | Commercial + finance | Legal; **HYPOTHESIS** prices until Regulation is adopted |
| W8 | Compliance, AML typology, scheme mapping | Legal / MLRO / scheme office | Binding rulebook; adopted Regulation annexes |
| W9 | Dispute and operations | Ops | Wallet basic dispute team; evidence store |
| W10 | Partner oracles (carriers later; insurers later) | Partnerships | W2 event model |

### 8.3 What can be built before wallet go-live

Allowed now, because it does not implement a frozen rulebook and does not talk to a non-existent production API:

- Domain model, condition catalogue, mandate copy, programmable-money test suite.
- `ReservationPort` + in-memory / recorded-simulation adapter based on the *described* verbs only.
- Partner API shape and a fake merchant / fake operator.
- Disclosure templates and fee-hypothesis calculator (clearly marked).

Not allowed now:

- Coding against invented DESP paths (`POST /desp/v1/reservations` or similar).
- Claiming scheme certification or quoting an official VAS tariff.
- Selling live Hold & Release on legal-tender digital euro.
- Joining or simulating the 2027 closed pilot as if we were a selected PSP.

---

## 9. Phased plan

Dates are relative to **wallet basic-services go-live** (`W0`) and to public legal milestones. They are not a promise of issuance.

| Phase | When | Outcome | Exit criteria |
|---|---|---|---|
| **0 — Align** | Until Regulation adopted and a binding rulebook / sandbox API exist | Catalogue, legal boundary, fake adapter, two design partners (one retailer, one mobility operator). No production money. | Written programmable-money test; `ReservationPort` stable; partners have signed a non-live MoU. |
| **1 — MVP** | After `W0` + production reservation verbs available | Hold & Release live for **shopping delivery-confirm** and **mobility tap-and-go** on legal-tender digital euro, own-app only, online only. | 1 retailer + 1 operator in production; cancel / expire / partial release proven; disclosure review passed; no condition type outside the allow-list. |
| **2 — Official extras** | After Phase 1 is operationally boring | Courier-integrated pay-on-delivery; merchant-funded loyalty; e-receipts; automated returns; insurance adapter if a partner is ready. | Each extra has its own opt-in and fee disclosure. Loyalty cannot restrict digital euro spend. |
| **3 — Adjacent extras** | Only if scheme and APIs support them | Usage-based subscriptions, split payments, rental damage holds. | Split-payee API question answered by a real spec, not a guess. |
| **4 — Out of plan until the scheme moves** | After a future scheme version that includes B2B / cross-currency | B2B milestone, multi-party supplier split, cross-currency conditional chains. | Written Eurosystem / rulebook statement that the first-release restriction is lifted. |

Pilot year (2027) is used only as a **learning window**. Staff may read public pilot findings. They may not treat beta interfaces as production.

---

## 10. Risks, open questions and key decisions

### 10.1 Risks

| Risk | Severity | Mitigation |
|---|---|---|
| Product is described, internally or externally, as programmable money | Existential / political | Catalogue gate, marketing ban-list, legal review of every condition type (§7.1). |
| Regulation or rulebook puts some “conditional” journeys into *basic* (free) services | Commercial | Keep the engine; drop the consumer fee; charge only remaining extras. Re-read Annex I/II on adoption day. |
| Production reservation API is narrower than the simulated pioneer environment | Delivery | Anti-corruption port; Phase 1 scope = whatever verbs actually ship. |
| Functionality roll-out plan delays reservation of funds after first issuance | Timeline | VAS waits. Do not fake holds in the PSP ledger — that would be a private IOU, not digital euro. |
| Holding limit plus many open reservations freezes the user’s available balance | Conduct | Concurrent-reservation cap; always show reserved vs available; mobility headroom sized to a daily cap, not a week of travel. |
| Cross-PSP checkout breaks because only the payer PSP can reserve | Adoption | Launch with this-PSP payers first; acquire merchants that will accept “reserved by payer PSP A”. |
| Merchant treats “reserved” as “paid” and ships into a later cancel | Operations | Status language: **Reserved — not received**. Contractual allocation of cancel risk. |
| Fraud: reservation as a balance-lock attack, or mule merchants | Financial crime | Velocity limits, payee KYC, DESP fraud component at settle, our own rules at create. |
| Offline users are sold a hold that cannot be created | Conduct | Hard refuse VAS offline; offer basic pay. |
| Fee communication looks like a surcharge on legal tender | Conduct | Separate VAS contract; default merchant-pays. |
| Building now against v0.91 | Regulatory | v0.91 is non-binding. No implementation against it. |
| Scope creep into B2B, IoT, children’s controls, energy | Delivery | Explicitly deferred (§2.4, §3, §9). |

### 10.2 Open questions

1. What is the **production** reservation-of-funds API (resources, cancel verb, payee binding, split, webhooks)?
2. Is reservation of funds a **mandatory basic** scheme function or an **optional** one that some PSPs might not implement?
3. Will the binding rulebook define **interoperable condition objects** across PSPs, or is conditionality permanently private?
4. Will the **official Eurosystem app** expose a VAS / mandate extension point?
5. How do **holding-limit accounting** and many concurrent reservations interact in the adopted design?
6. Is any form of **offline or deferred** conditional payment in scope for a later scheme version?
7. After adoption, which conditional journeys (if any) become **basic and free** versus additional and chargeable?
8. What will scheme **certification and annual attestation** require for a private conditionality layer?
9. What will PSPs actually be charged for DESP connectivity and processing? (Eurosystem: no *transaction fee* income to itself; PSP cost still unknown.)
10. When, if ever, will the scheme open **B2B holdings / use cases**?
11. Who, in a payer-PSP ≠ acquiring-PSP checkout, is the **customer** of the VAS and who invoices the merchant?
12. Will Commission implementing acts on **offline AML limits** affect any later offline-adjacent extra?

### 10.3 Key decisions (locked unless new official text forces a change)

| # | Decision |
|---|---|
| D1 | This is a **private-layer VAS**, never programmable money, never a Eurosystem-programmed restriction. |
| D2 | **MVP verticals are online shopping (delivery-confirmed release) and mobility (tap-and-go with fare finalisation).** Insurance is the first expansion. B2B is deferred until the scheme includes it. |
| D3 | **One engine, two adapters.** Do not ship three independently built products. |
| D4 | Conditions and evidence live only in the **PSP conditionality layer**. Settlement layer is reservation + ordinary payment. |
| D5 | **No invented Eurosystem APIs.** Adapter is a port. Unknown verbs are open questions. |
| D6 | **VAS does not ship before wallet basic services and a real reservation capability.** No private-ledger fake digital euro. |
| D7 | **Merchant / operator pays by default.** Consumer fees only for a named premium extra, always disclosed. All prices are **HYPOTHESIS**. No official VAS cap is claimed. |
| D8 | **Own-app** is the UX home. Official-app VAS is blocked until a hook is published. |
| D9 | **Online only** for MVP. Offline remains a basic proximity payment with no hold. |
| D10 | **Do not implement draft rulebook v0.91.** Re-enter Phase 0 when a binding text and sandbox API exist. |
| D11 | **Do not join or shadow the 2027 closed pilot** as a delivery path. |
| D12 | Loyalty and any “purpose” feature must be a **private reward or a transfer rule**, never a tagged, purpose-limited digital euro. |

---

## 11. Module map (this offering only)

These modules are the conditionality product. They sit on the distributing wallet; they are not the wallet, not the acquiring SoftPOS stack, and not a DEaaS offering for other PSPs.

| Module | Responsibility | Depends on | Not responsible for |
|---|---|---|---|
| `vas-catalogue` | Allow-listed condition types, programmable-money tests, disclosure strings | Legal | Inventing new money types |
| `vas-mandate` | Consent, SCA hook, max amount, timeout, fee disclosure, cancel rights | Wallet identity / SCA | Basic wallet onboarding |
| `vas-engine` | State machine: drafted → reserved → updated → released / cancelled / expired / disputed | Catalogue, mandate, reservation port | Ledger balances |
| `reservation-port` | Anti-corruption interface for create / retrieve / update / cancel / settle | Wallet DESP adapter | Guessing unpublished DESP paths |
| `vas-evidence` | Ingest and verify oracle events; store evidence the Eurosystem must not see | Partner adapters | DESP risk component |
| `adapter-shopping` | Checkout request, order id, buyer-confirm, timeout, merchant webhooks | Engine, acquiring payee alias | SoftPOS, shop website |
| `adapter-mobility` | Tap-in / update / tap-out / daily cap events | Engine (must support update) | Transport ticketing itself |
| `adapter-insurance` | Claim-approved / delay-flag events (Phase 2+) | Engine | Underwriting |
| `adapter-pod-courier` | Courier-device handover evidence (Phase 2) | Engine, shopping adapter | Courier hardware certification (unless we issue the device) |
| `vas-loyalty` | Merchant-funded points or cashback as ordinary payments (Phase 2) | Payment reference / e-receipt | Tagging digital euro |
| `vas-receipts` | Encrypted e-receipt archive, buyer/seller only (Phase 2) | Merchant item feed | Eurosystem data store |
| `vas-billing` | Hypothetical then real VAS invoices to merchants / operators / premium users | Contracts | Basic MSC / scheme compensation |
| `vas-dispute` | Condition-level dispute, evidence pack, hand-off to scheme dispute after settle | Ops tooling | Scheme rulebook dispute for basic payments |
| `vas-aml` | Create-time sanctions / velocity; settle-time TM; audit | Existing wallet AML | Offline AML limits (Commission) |
| `vas-ux` | Own-app screens clearly marked as optional extra | Wallet app shell / SDK | Official Eurosystem app chrome |
| `vas-observability` | Reservation vs condition state metrics, holding-limit lockups, oracle lag | All of the above | DESP platform SLOs |

**Explicitly out of this map:** licence application, DCA, basic funding/defunding, offline NFC applet, SoftPOS, Eurosystem app white-label, DEaaS for other PSPs, DLT connectors.

---

## Sources (official, for this offering)

- ECB, *FAQs on the digital euro* (updated 5 March 2026), Q6 (VAS examples), Q14 (not DLT), Q20 (never programmable money; pay-on-delivery example), Q21 (basic use free; paid conditional payments).
- ECB, *ECB presents findings from digital euro innovation platform* (26 September 2025) and *Digital euro innovation platform — Outcome report* (September 2025): reservation of funds; PSP conditionality layer; tested shopping, insurance, mobility, B2B; Box 1 definition versus programmable money.
- ECB, *Preparation phase of a digital euro — Closing report* (October 2025): two-layer set-up; reservation create / retrieve / update / manage; waterfall / reverse waterfall; first-release design; REST / PSD2-style DESP interface; functionality roll-out plan still to be developed.
- ECB, *Digital euro scheme rulebook v0.91* (2 July 2026): draft, non-binding, not for implementation; standardises basic services and leaves room for optional / innovative services.
- European Commission, proposal for a Regulation on the establishment of the digital euro, COM(2023) 369 (28 June 2023): **not adopted**; proposed basic vs additional services and merchant-fee cap remain legislative text only.

---

*This document is a private-layer product plan. It does not implement draft rulebook v0.91, does not create Eurosystem APIs, and does not set official prices.*
