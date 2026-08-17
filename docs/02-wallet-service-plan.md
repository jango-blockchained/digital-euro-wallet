# Digital euro consumer wallet — service plan

> **Draft.** Planning document. Not legal advice. Not an implementation spec.

**Offering:** distributing-PSP consumer wallet only.
**Audience:** engineering lead + compliance lead.
**Status:** implementation plan for later scheme participation. Not a live product. Not a 2027 pilot bid.
**Company default:** [00-decisions](00-decisions.md) overrides this file on channel: **Eurosystem app first**; own app + mandatory offline SDK is a later add-on, not the primary first surface.
**Rulebook stance:** draft scheme rulebook v0.91 (2 July 2026) is explicitly non-binding and must not be used as a frozen implementation spec. Treat it as a living input. Freeze interfaces only against published DESP contracts, the adopted Regulation, and the binding rulebook when those exist.
**Date of this plan:** August 2026.

This plan assumes the operator is, or will become, a supervised account-servicing payment service provider (ASPSP) that intends to join the Eurosystem intermediated scheme as a **distributing PSP**. It does not design merchant acquiring, paid value-added services, or “digital euro as a service” for other PSPs.

---

## 0. Binding constraints (do not violate)

| Constraint | Implication for this wallet |
|---|---|
| Digital euro is not issued. No live retail wallet exists. | Build toward readiness. Do not market, onboard the public, or take retail digital-euro balances. |
| You do not open ECB retail accounts. You do not settle on DLT/blockchain. | Customer “wallet” is a PSP-hosted view of a Eurosystem liability. Settlement is on the Eurosystem’s centralised multi-region ledger via DESP. |
| Only a supervised ASPSP (credit institution, payment institution, or e-money institution) that joins the scheme may offer the wallet. | Licence is a go/no-go gate, not a later workstream. |
| The PSP distributes the central bank’s liability, runs the customer interface and KYC/AML, and connects to DESP. | We own UX, identity, AML, funding rails, disputes. Eurosystem owns issuance and settlement. |
| Basic consumer services must be priced at zero. | No fees for open/close, balance, fund/defund, P2P, shop, e-commerce, or offline. Monetisation is out of scope for this offering. |
| Holdings are unremunerated and individually capped. | Holding-limit and waterfall engines are mandatory. Interest logic is forbidden. |
| ECB tested hypothetical limits up to €3,000/person and has **not** set a number. | Treat €3,000 as a test fixture only. Never ship it as the adopted cap. |
| Offline AML holding/transaction limits are set by the Commission and are unpublished. | Parameterise. Do not invent amounts. |
| 2027 pilot is a closed cohort of 36 already-selected PSPs. | This wallet is **not** a bid to join that pilot. |
| Potential first issuance: during 2029, gated on Regulation adoption and a Governing Council decision. | Every go-live date below is a working assumption, not a commitment. |
| Five DESP platform lots are already awarded. | Integrate; do not build competing platform services. |
| Offline = proximity device-to-device NFC via an ECB-provided secure-element applet. | Own-app integration makes the offline SDK mandatory and must meet published minimum UX. |
| Waterfall / reverse waterfall around the holding cap is mandatory. | First-wave scope, not a later enhancement. |
| Eurosystem settles under pseudonymous identifiers and cannot identify individuals. Offline transaction details stay on the device. | Never send civil identity to DESP. Never upload offline txn logs “for convenience”. |
| Do not invent official numbers, licence fees, holding limits, or MSC caps. | Unknowns are listed in §9. |

---

## 1. Product definition and non-goals

### 1.1 What this product is

A **consumer digital-euro wallet** offered by a distributing PSP. The user obtains a digital-euro holding (a Eurosystem liability) through us. We:

- onboard the person and run KYC/AML;
- issue and maintain the local mapping from that person to their digital-euro access number (DEAN) and optional alias;
- present balances, history, and payment UX;
- fund and defund against a linked payment account at this PSP and against cash;
- initiate online P2P, in-shop, and e-commerce payments;
- enable offline proximity NFC payments through the Eurosystem SDK + ECB secure-element applet;
- enforce the individual holding cap via waterfall / reverse waterfall;
- run disputes, customer support, and scheme certification.

The unit of value is the euro. This is not a second currency, not a stablecoin, not a crypto wallet, and not programmable money.

### 1.2 Who it is for (first wave)

| Segment | In first wave? | Notes |
|---|---|---|
| Natural persons resident or established in a euro-area Member State | Yes | Core cohort under the proposed Regulation. |
| Existing customers of this PSP | Yes | Same-PSP linked account is the only funding model we can implement before open-funding rules exist. |
| New customers who open a payment account with this PSP in order to use the wallet | Yes | Account-servicing relationship is required for waterfall. |
| People without any payment account | No (this PSP) | Commission design routes them to a designated public body (e.g. post office). Out of scope unless we **are** that body. |
| Merchants / business end users | No | That is the acquiring role. Payer-side P2B is in scope; merchant acceptance is not. |
| Joint accounts, multiple DEANs per person, non-euro-area residents | No | Pilot is one account per user. Production rules are not final. Track as an open question. |

### 1.3 Must-ship capabilities (basic services, priced at zero)

1. Open, maintain, and close a digital-euro holding.
2. Show online balance, offline device balance, and transaction history that we are allowed to see.
3. Register / deregister one user alias (pilot design: mobile number) mapped to the DEAN via the DESP alias-lookup component.
4. Fund and defund from a linked payment account at this PSP.
5. Fund and defund with cash through a channel we actually operate or contract (branch, ATM, or cash-in partner).
6. Online P2P by alias or DEAN.
7. Online in-shop payment as payer (NFC / CPACE to the merchant’s acceptance device).
8. Online e-commerce / m-commerce as payer (app-to-app overlay or alias/DEAN at the merchant gateway).
9. Receive B2P refunds that belong to the P2B flow.
10. Offline P2P NFC (device-to-device, no internet at tap time).
11. Waterfall (auto-defund excess above the holding cap to the linked account).
12. Reverse waterfall (auto-fund the shortfall from the linked account when the user pays more than the online holding).
13. Dispute intake and scheme-aligned case handling.
14. Front-end, back-end, and end-to-end certification; self-assessment; annual attestation.

### 1.4 Explicit non-goals

| Non-goal | Why it is out |
|---|---|
| Live issuance or public beta that looks like legal-tender digital euro | Not issued. 2027 exercise is a closed beta digital euro for 36 PSPs. |
| Joining the 2027 pilot | Cohort already selected. |
| Opening accounts at the ECB / an NCB for consumers | Intermediated model only. |
| DLT, blockchain, or token ledgers we operate | Settlement is a centralised Eurosystem ledger. |
| Building any of the five awarded DESP lots | Alias lookup, risk/fraud, app/SDK, offline, SEPI are already awarded. |
| Merchant acquiring, SoftPOS kit, e-commerce checkout, MSC pricing | Separate scheme role. Eurosystem will not supply a SoftPOS kit. |
| Paid VAS (conditional payments, loyalty, pay-on-delivery, reservation-of-funds products) | Official private-layer opportunity; not this offering. |
| Digital-euro-as-a-service / TSP product for other PSPs | Adjacent market; not this repo. |
| Remunerating holdings | Forbidden by design. |
| Hard-coding €3,000 or any other unofficial cap | Cap is unset. |
| Uploading offline transaction details to our servers or to DESP | Offline details stay on device. AML is at fund/defund only. |
| Programmable money / purpose-restricted balances | Officially excluded. |
| Open funding from another PSP’s account | Not in the pilot design; production rule is unset. |
| Smart-card / wearable offline form factors as first wave | Researched by the ECB; not a published first-wave obligation. Track, do not build yet. |
| Inventing scheme fees, licence fees, or MSC caps | Unknown. |

### 1.5 Commercial stance for *this* offering

Basic consumer services are free. This wallet is a scheme-mandated distribution surface, not a revenue product. Group-level economics (acquiring MSC, later VAS, deposit cannibalisation from the holding cap) live outside this plan. Engineering must still cost the build, because the operator bears its own integration cost and the Eurosystem does not subsidise PSPs.

---

## 2. Scheme role and eligibility

### 2.1 Role we take

**Distributing PSP.** We enable individual end users to use digital euro: access, liquidity, and transaction management, through our front end.

We do **not** take the acquiring role in this offering. As a distributing PSP we still implement the *payer* side of P2B (shop NFC and e-commerce) and we must accept inbound B2P refunds.

| Role | This offering | First-wave duty |
|---|---|---|
| Distributing PSP | Yes | Onboard consumers; access / liquidity / txn management; online + offline P2P; payer-side P2B; waterfall; disputes |
| Acquiring PSP | No | SoftPOS, merchant e-comm, merchant onboarding — out of repo |
| Dual role | No | Do not quietly add merchant code to this codebase |
| Technical service provider | Optional subcontractor only | Any TSP we hire has no Eurosystem contract. We remain fully responsible (EBA outsourcing guidelines) |

### 2.2 Eligibility gates (all must be true before scheme application)

| # | Gate | Evidence | Owner |
|---|---|---|---|
| E1 | Authorised ASPSP under PSD2 / successor law: credit institution, payment institution, or e-money institution | Valid licence; no material restriction on payment-account servicing | Legal / licensing |
| E2 | Licence remains in force for the life of scheme participation | Ongoing licence monitoring | Compliance |
| E3 | Direct or indirect access to a DESP dedicated cash account (DCA) | NCB / Eurosystem onboarding confirmation | Treasury + legal |
| E4 | Ability to hold and move commercial-bank-money (or PI/EMI safeguarded) customer funds for the linked account | Existing account-servicing stack | Product + ops |
| E5 | Ability to perform KYC/AML on natural persons under AMLR / national law | Approved AML programme | MLRO |
| E6 | DORA / operational-resilience posture sufficient to connect to a 24/7/365 market infrastructure | ICT risk file, incident process | CISO / DORA |
| E7 | Scheme adherence when the binding rulebook exists, including when we outsource | Signed adherence + outsourcing register | Legal |
| E8 | Front-end, back-end, and end-to-end certification; self-assessment; annual attestation | Certification pack | QA / compliance |

If E1 or E3 cannot be met, stop. A software wallet without an ASPSP and a DCA is not a legal digital-euro wallet.

### 2.3 What “distribute the liability” means in the books

When the user funds digital euro from the linked account, the funds leave **our** balance sheet and become a Eurosystem liability. When the user defunds, they return. We never book customer digital-euro holdings as our deposit. We do book:

- the linked payment account (our liability);
- our DCA position at the Eurosystem (our asset / settlement account);
- receivables/payables from in-flight funding, cash-in, and offline clearance.

Accounting policy must be written with Finance before any sandbox money moves. The beta-digital-euro treatment used in the 2027 pilot is **not** automatically the legal-tender treatment; confirm against the adopted Regulation.

### 2.4 How we join (after Regulation, not via the closed pilot)

1. Keep the ASPSP licence.
2. Watch the binding rulebook and the (still unfinalised) functionality roll-out plan.
3. Apply for scheme participation in the window the Eurosystem opens for non-pilot PSPs. **That window is not published.** Do not assume 2027 access.
4. Sign the then-current participation / adherence agreement with the relevant NCB.
5. Onboard to DESP (connectivity + identities + DCA).
6. Certify FE / BE / E2E.
7. File self-assessment and first annual attestation.
8. Go live only after (a) Regulation adopted, (b) Governing Council issuance decision, (c) our certifications current.

The 2027 pilot uses a **beta** digital euro that the ECB distinguishes from the legal-tender instrument. Pilot interfaces are intended to be reusable but **may change**. We reuse patterns; we do not treat pilot artefacts as production contracts.

---

## 3. User journeys (must-ship first)

All journeys below are first-wave. Conditional payments, recurring mandates beyond basic transfers, multi-alias, open funding, and card form-factors are not.

Identifiers used in the journeys:

- **Customer-id** — our internal person key. Never sent to DESP.
- **DEAN** — digital-euro access number created at onboarding with DESP. Identifies the holding in the PSP/DESP domain.
- **Alias** — optional, user-facing. Pilot design supports one alias, type = mobile number, resolved by the DESP alias-lookup lot (first-ranked: Sapient/Tremend). Production alias types are unset; keep the type field extensible.
- **Pseudonymous settlement-id** — what the Eurosystem ledger sees. No civil identity.

### 3.1 Onboard

**Actor:** new or existing customer of this PSP.
**Precondition:** KYC complete to the standard we use for a payment account. Digital-euro onboarding is not a lighter KYC path.

| Step | What happens | System |
|---|---|---|
| 1 | User requests a digital-euro holding in our app (or assisted in branch). | Own app / branch tool |
| 2 | We reuse the existing KYC file or run CDD/EDD. No anonymous wallet. | `kyc-aml` |
| 3 | User accepts our T&Cs for digital-euro distribution (we draft them; Eurosystem does not). T&Cs state: free basic services, unremunerated, capped, waterfall on/off is a user switch, offline AML limits will apply once published. | Legal + app |
| 4 | User links **one** payment account at this PSP. Same-PSP link is the only model we implement until open funding is specified. | `accounts` + `waterfall` |
| 5 | We call DESP to create the holding and receive the DEAN. We store customer-id ↔ DEAN locally. We send DESP only what the interface requires — not name, address, or ID document. | `desp-adapter` |
| 6 | User may register one alias (mobile number). We register it with the alias-lookup component. | `alias-client` |
| 7 | If the device is eligible, we install / personalise the ECB secure-element applet via the offline SDK and bind it to this DEAN / distributing PSP. | `offline-sdk` |
| 8 | User sees online balance = 0, offline balance = 0, holding cap = *parameter*, waterfall default = on (user may disable). | Own app |

**Failure modes to design now:** KYC fail; device has no eligible SE (eSE / eSIM / integrated SE); user refuses linked account (then no waterfall — they can still hold up to the cap if they fund by cash, but large payments fail; UX must say so); alias already taken.

**Inclusion:** in-person assisted onboarding at our branches if we have them. We do not operate a public-body channel unless we are designated as one.

### 3.2 Fund / defund — linked account

Same-PSP only. Instant-payment rails inside our stack are the preferred internal movement; DESP DCA is how digital euro is issued/redeemed.

**Fund (account → online holding)**

1. User enters amount.
2. We check: amount + current online holding + current offline holding ≤ individual cap. If not, reject or offer to fund only the residual. (Offline and online share the *individual* cap; exact netting rules are an open question — implement as a single remaining-capacity figure the moment the rulebook states it.)
3. Debit linked account. Implementation of a pre-block on the account is **our** choice; it is not a published scheme mandate. Prefer a hold-then-capture so we cannot issue digital euro we cannot debit.
4. Instruct DESP issuance against our DCA. Treasury must have DCA liquidity.
5. Credit user’s online holding. Show instant confirmation.

**Defund (online holding → account)**

1. User enters amount ≤ online holding (offline must be moved online first — see §3.5).
2. Instruct DESP redemption; credit linked account; DCA liquidity returns.

**Accounting:** funding reduces our customer-deposit liability and our DCA cash; the user’s digital-euro holding is *not* our liability.

### 3.3 Fund / defund — cash

Official journeys include cash in and cash out. This is a **distribution** duty, not optional branding.

| If we are… | Cash channel we ship | If we cannot operate it |
|---|---|---|
| Credit institution with branches / ATMs | Branch cash-in to wallet; ATM cash-out from wallet where the device and scheme ATM specs allow | Do not advertise cash journeys we cannot complete |
| PI / EMI without a cash network | Contract a cash-in/out partner (retail cash, post, or a CI) **before** claiming the journey | Mark cash as blocked in the app; this is a scheme-coverage gap we must disclose internally |
| Designated public body | Counter cash is the primary fund path for unbanked users | Out of scope for this repo unless that is our licence posture |

AML on cash fund/defund is the same family of controls we use for cash deposit/withdrawal today. Offline loading from cash still goes through us (device must be online to load). We never see subsequent offline spends.

### 3.4 Online P2P

1. Payer enters payee alias or DEAN and amount.
2. If alias: `alias-client` → DESP lookup → DEAN.
3. SCA on the payer (PSD2/PSR-grade; reuse our existing SCA).
4. `risk-client` consults the DESP risk/fraud component (Feedzai first-ranked) **and** our own transaction-monitoring rules. Either side may decline.
5. If amount > online holding and reverse waterfall is on: pull the shortfall from the linked account (see §3.6). If off and funds insufficient: fail.
6. If the payment would leave the *payee* above the cap, waterfall on the payee side (their PSP) must absorb it. We only implement the payee-side waterfall for *our* users.
7. Submit to DESP over the synchronous REST settlement interface. Result is final and instant.
8. Both parties see a confirmation in-app. We store the payment in our history against customer-id. DESP stores it against pseudonymous ids.

No internet on the payer device ⇒ this is not an online P2P; send the user to offline NFC if they are in proximity, otherwise queue-is-not-allowed (online P2P completes only when connected).

### 3.5 Online shop (P2B at POS, payer side)

1. Merchant SoftPOS (built by an *acquiring* PSP, not us) shows an amount and waits for NFC.
2. User authenticates in our app / device biometrics as required by minimum UX.
3. Devices tap. Transaction data is exchanged over NFC using CPACE. The Eurosystem SDK / SEPI path carries the secure payment information. We do not invent a private tap protocol.
4. Both devices are online; we submit the payer authorisation to DESP. Reverse waterfall may fire.
5. User sees success/fail. Merchant confirmation is the acquirer’s problem.

We ship the **payer instrument** (SDK feature that allows the user to pay with NFC). We do not ship SoftPOS.

### 3.6 Online e-commerce / m-commerce (payer side)

Two initiation paths; support both:

| Path | Flow |
|---|---|
| Default-app overlay | User picks “digital euro” at merchant checkout → OS opens our app (or the Eurosystem app if that were the surface) → user verifies payee + amount → SCA → we pay via DESP → merchant page updates |
| Alias / DEAN at gateway | User types alias or DEAN in the merchant gateway → is prompted to open the payment app → same confirm / SCA / pay |

Refunds (B2P) arrive as inbound payments to the DEAN. Show them as refunds when the scheme message says so. Do not require the user to share extra personal data with the merchant beyond what the scheme initiation message already contains.

### 3.7 Offline NFC (P2P first; proximity only)

Architecture we must implement, not invent:

| Domain | Component | Who supplies it | What we write |
|---|---|---|---|
| User | Mobile app + offline SDK talking to the phone SE | App: us. SDK: Eurosystem (Almaviva/Fabrick first-ranked). Applet: ECB (G+D first-ranked offline lot) | App UX that meets minimum UX; SDK wiring; no custom SE code |
| PSP | **Distribution component** | ECB publishes spec + reference implementation | Production-grade service on our premises: fund/defund relay, business checks, AML on load/unload |
| Eurosystem | Offline **issuance** component | Eurosystem | Nothing. We call it through the distribution component |

**Load offline (online holding or linked account → device)**

1. Device must be online.
2. User chooses amount ≤ remaining individual cap **and** ≤ Commission offline holding limit (parameter, unpublished).
3. Distribution component applies AML on the load (this is a cash-like withdrawal).
4. Issuance component funds the applet. Online holding and/or linked account is debited.
5. Device can now spend with no network.

**Spend offline**

1. Payer enters amount in our app. Neither device needs internet.
2. Tap. Applet prevents double-spend. Settlement is on-device, instant.
3. Payee can re-spend offline without reconnecting.
4. We see nothing. DESP sees nothing. Do not attempt to sync a txn list.

**Unload offline (device → online holding or linked account)**

1. Device comes online and contacts **our** distribution component.
2. We AML-check the unload (cash-like deposit).
3. Issuance component defunds the applet; we credit online holding or the linked account; DCA is updated.

**Clearance (“reasonable efforts”)**

We must have a written plan to clear offline balances in good time: in-app reminders, push, email/SMS, branch script, and a support path when the device is lost, broken, or the user is offboarded. Exact legal fate of uncleared offline value after death / device destruction is an **open question** — do not invent a forfeiture rule.

Lost-device stance we *can* take now: online holding is recoverable via the PSP (Eurosystem design even allows a *new* PSP to restore access without learning identity, using proof of identity + passkey). Offline value on a lost SE is treated like lost cash until the scheme says otherwise. UX must say this before first load.

### 3.8 Waterfall / reverse waterfall

Mandatory. User may enable or disable. User may **not** set a custom threshold. Triggers are system-defined.

| Function | Trigger | Action |
|---|---|---|
| Waterfall | Online credit (P2P in, refund, cash-in, offline unload) would take the user’s total holding above the individual cap | Auto-defund the excess to the linked account |
| Reverse waterfall | User initiates an online payment larger than the online holding | Auto-fund the shortfall from the linked account, then pay |

Rules we implement:

- Linked account must be at **this** PSP until open funding exists.
- If the linked account cannot supply the shortfall, the payment fails. No silent partial pay.
- If waterfall is off and an inbound payment would breach the cap, reject or refuse the credit per the then-current rulebook — **do not guess**. Build a single policy module that can switch behaviour when the binding rule arrives.
- Waterfall movements are basic services and are free.
- Every waterfall event is visible in history and is AML-visible to us (it is a fund/defund).

Cap engine:

```
remaining = individual_cap - online_holding - offline_holding
```

`individual_cap` is a remote-config parameter with no default that looks official. Test fixtures may use 500 / 1500 / 3000 **labelled as hypotheticals**.

### 3.9 Disputes

We own the customer relationship. The draft rulebook contains a dispute-management framework; the binding version is not frozen. Build a case system that can absorb scheme SLAs later.

| Case type | First-wave handling |
|---|---|
| Unauthorised online payment | PSD2/PSR refund clock. We investigate with our SCA logs + DESP payment reference. |
| Incorrect amount / wrong payee (online P2P) | User-initiated case. Recall only if the scheme provides a recall primitive; otherwise commercial goodwill is our decision and must not break settlement finality. |
| Merchant goods not received (e-comm) | Payer-side case; we pass through to the acquiring PSP / scheme dispute flow. We do not become the merchant’s acquirer. |
| Refund not received | Trace by DEAN + scheme txn id. |
| Offline tap disputed | We have **no** txn detail. Support script: offline is cash-like; we can only confirm loads/unloads. Do not pretend we can reverse an offline tap. |
| Failed waterfall / DCA lack of liquidity | Ops incident, not a “user made a mistake”. Compensate if we failed a published duty. |
| Identity / privacy complaint | GDPR process. Demonstrate that DESP never received civil identity. |

Minimum ops: in-app dispute button, case id, written SLA at least as long as our current payment-complaint desk, and a scheme-export package (txn reference, timestamps, SCA result, alias lookup id — never offline payload).

---

## 4. Front-end choice

### 4.1 The two legal options

A distributing PSP may:

1. offer the wallet through the **Eurosystem digital euro app**, or
2. embed the **Eurosystem Android/iOS SDK** in its own app.

Own-app integration **makes the offline SDK mandatory**. Either path must meet the published minimum UX. Either path uses the same ECB SE applet. PSPs may reuse existing mobile-banking components.

### 4.2 Decision

**Primary surface: our own consumer app, embedding the Eurosystem online SDK and the mandatory offline SDK.**

If this PSP already has a retail banking / payments app, the wallet is a certified module inside that app — not a second consumer brand. If it does not, this repository *is* that app.

**Do not** ship the standalone Eurosystem app as the primary product. Keep it as a **contingency only** (SDK late, FE certification fail, or a later binding rule that forces an official-app channel).

### 4.3 Decision table

| Criterion | Eurosystem app | Own app + SDKs | Weight for this offering | Winner |
|---|---|---|---|---|
| Scheme legality | Allowed | Allowed | Must pass | Tie |
| Offline | Via official app | Offline SDK **mandatory** | Must-ship journey | Own app (we have to own the tap UX anyway) |
| Waterfall / fund from *our* linked account | Extra hop; user leaves our banking UX | Native: same session as the payment account, SCA, and AML | High — same-PSP funding is the only first-wave model | Own app |
| KYC / SCA reuse | Parallel surface | Existing session, device binding, step-up | High | Own app |
| Minimum UX / accessibility (EAA) | Eurosystem-owned | We must meet it and certify it | Medium | Eurosystem app (less work) |
| FE certification burden | Smaller (we certify integration, not the whole UI) | Full FE + E2E | Medium | Eurosystem app |
| Brand / support / disputes | Split-brain: “the ECB app” vs our desk | One surface, one case system | High | Own app |
| Time-to-sandbox | Faster | Slower (app + SDK + SE personalisation) | Medium | Eurosystem app |
| Device coverage if our app is not installed | Better | Worse | Low in first wave (existing customers) | Eurosystem app |
| Risk of building a second unofficial protocol | Low | Low if we refuse to wrap the SDK | High if we cheat | Discipline, not a surface choice |
| Fit to *this* repo | We would be a thin BFF | This repo is the product | High | Own app |

**Rationale.** This offering is a wallet, not a compliance checkbox beside an official app. The journeys that are hard — reverse waterfall at tap time, cash-in status, offline load/unload, dispute entry, SCA — all sit on the customer interface **we** are required to run. Putting those in a surface we do not ship produces a worse first-wave product and a messier annual attestation. We accept a heavier FE certification bill.

**Contingency trigger:** if the Almaviva/Fabrick SDK (or its successor under the framework agreement) is not available to non-pilot PSPs in time for our certification window, we certify the Eurosystem app path for online-only, and we **do not** claim offline until the SDK is in our build.

### 4.4 Front-end implementation rules

- No parallel “our protocol” for NFC, alias, or payment initiation.
- Minimum UX document is a test oracle, not inspiration.
- European Accessibility Act compliance on our app, including cognitive accessibility.
- Offline SDK is the only code that talks to the SE applet.
- Default-app registration for e-commerce overlay is a first-wave story.
- Feature flags: `online_p2p`, `pos_nfc`, `ecommerce`, `offline_nfc`, `cash_in`, `cash_out`, `waterfall`. Ship disabled until each is certified.
- Do not put VAS, loyalty, or acquiring UI in this app.

---

## 5. Back-end integration

### 5.1 Two-tier architecture we plug into

```
                    ┌──────────────────────────────────────────┐
                    │ Eurosystem domain                        │
                    │  • Centralised multi-region ledger       │
                    │  • Issuance / settlement (NCB consortium)│
                    │  • Offline issuance component            │
                    │  • Five DESP lots (awarded)              │
                    └──────────────▲───────────────────────────┘
                                   │ PSD2-style synchronous REST
                                   │ VPN or dedicated line
┌──────────────────────────────────┴───────────────────────────┐
│ PSP domain (this repo + existing ASPSP stack)                │
│  wallet-api · desp-adapter · distribution · waterfall        │
│  kyc-aml · identity map · dca-liquidity · disputes           │
│  risk (local TM + Feedzai client)                            │
└──────────────▲───────────────────────────────────────────────┘
               │
┌──────────────┴──────────────┐
│ User domain                 │
│  Own iOS/Android app        │
│  Eurosystem SDK + offline   │
│  ECB SE applet              │
└─────────────────────────────┘
```

We do not run a retail ledger of record. Our database is a **projection** plus the identity map the Eurosystem is not allowed to have.

### 5.2 Five DESP components (integrate, do not rebuild)

Service requests go to the **first-ranked** provider. Second-ranked is fallback for the Eurosystem, not a vendor we select. Framework agreements do not yet authorise production build-out; adapters must tolerate late or modular delivery.

| Lot | First-ranked | Second-ranked | What we call it for | Our module |
|---|---|---|---|---|
| Alias lookup | Sapient GmbH & Tremend | equensWorldline | Register / deregister alias; resolve alias → DEAN at pay time | `alias-client` |
| Risk and fraud | Feedzai | Capgemini Deutschland | Additional fraud signal on online payments (pseudonymised) | `risk-client` |
| App and SDK | Almaviva SpA & Fabrick SpA | Sapient & Tremend | Embeddable online + offline mobile SDK, official app (contingency) | consumed by `apps/mobile-*` |
| Offline solution | Giesecke+Devrient | equensWorldline | SE applet, offline engineering; our distribution component talks to their issuance path | `distribution`, `offline-clearing` |
| Secure exchange of payment information | Senacor FCS | equensWorldline | Protect amount / instrument data in initiation (POS, e-comm) | `sepi-client` |

Plus, not a “lot” but mandatory:

| Component | Operator | Our module |
|---|---|---|
| Core settlement / issuance | Eurosystem (six NCBs selected July 2025: IT, ES, FR, DE, LT, AT) | `desp-adapter` settlement API |
| DESP dedicated cash account | Eurosystem / NCB | `dca-liquidity` |
| Network connectivity | Eurosystem NSP procurement (separate) | `infra/connectivity` |

### 5.3 Interface style

- **Synchronous REST**, designed with industry input to resemble PSD2/open-banking APIs.
- Balance-based resources (holdings, not UTXOs).
- Low latency; online payments are instant and 24/7/365.
- AuthN/AuthZ, mTLS, and message IDs will be in the unpublished interface spec. Implement a single `desp-adapter` so those details live in one place.
- Idempotency keys on every issuance, redemption, and payment POST.
- Correlation id from app → BFF → adapter → DESP for disputes.

Until the production OpenAPI (or equivalent) is issued to scheme participants, we keep a **vendor-neutral** adapter and contract tests against a mock. We do not scrape the v0.91 rulebook PDF into types and call it done.

### 5.4 Connectivity

Pilot options, expected to be the production pattern: **VPN via a network service provider**, or **dedicated line**. Choose:

| Mode | When to use |
|---|---|
| VPN | Sandbox, certification, early production if volumes are low |
| Dedicated line | Production once we have 24/7 SLA and cannot accept internet-path variance |

DESP L0 service desk in the pilot is 09:00–17:00 CET on TARGET days; DESP itself is 24/7. Our service desk for customers must be at least at parity with our other payment products, and not shorter than that L0 window. Build to 24/7 anyway — e-commerce does not sleep.

### 5.5 Dedicated cash account (DCA)

The DCA is our settlement account in central-bank money for digital-euro issuance and redemption.

| Topic | First-wave rule we adopt | Unknown |
|---|---|---|
| Access | Direct if we can; otherwise indirect via a correspondent that already has a DCA | Indirect-access contract terms |
| Liquidity in the 2027 pilot | **Manual** fund/defund; no floor/ceiling automation | Whether production gets automated floor/ceiling |
| Our production stance | Build `dca-liquidity` with **automated** floor/ceiling *internally* even if DESP still wants manual wires. Treasury on-call cannot be the reverse-waterfall bottleneck | Min balance — do not invent a figure |
| Intraday | Size the floor to expected reverse-waterfall + cash-in peaks on salary days | Peak model needs the holding cap (unset) |
| Failure | If DCA is dry, **fail** user funding and reverse waterfall loudly; do not create unbacked digital euro | Penalty / scheme incident class |

### 5.6 Distribution component (funding / defunding, especially offline)

This is **our** process, on **our** premises. The ECB will provide a technical specification and a reference implementation. We productise it; we do not leave the reference implementation running in prod.

Responsibilities:

- Relay device requests for offline load/unload to the Eurosystem issuance component.
- Apply business logic: linked-account debit/credit, remaining-cap check, Commission offline-limit check, AML on load/unload, customer status (frozen, offboarded, SCA needed).
- Be the only server the SE/SDK trusts besides Eurosystem issuance.
- Expose an internal API to `wallet-api` for “move €X online → offline”.

### 5.7 Offline balance clearing

Module `offline-clearing`:

- Detect devices that have been offline longer than a configurable period **or** users in offboarding / death / sanction flows.
- Notify (push, email, SMS, letter).
- Support-agent playbook.
- Metrics: unpaid-offline-EUR, aged-device count, notify-to-clear time.
- Never silently reconstruct offline spends from the device.

“Reasonable efforts” in the pilot agreement means: a plan, notifications, clear instructions, time to respond. We adopt that as the production floor until the binding rulebook says more.

### 5.8 Local services that are *not* DESP

| Service | Why it is ours |
|---|---|
| Identity map (customer-id ↔ DEAN ↔ alias ↔ device SE ids) | Eurosystem must not see the person |
| KYC documents, CDD, SAR filing | AML law |
| Linked-account ledger and SCA | Account-servicing licence |
| Customer-visible history of *online* txns and fund/defund | Support + PSD2 account information |
| Case management | Disputes |
| Holding-cap parameter and waterfall policy | Will change without a code release |
| Our own transaction monitoring | DESP risk is additional, not a substitute |
| Privacy / records retention | GDPR + AML retention (they conflict; legal must write the matrix) |

### 5.9 Data that must never cross to DESP

- Name, address, date of birth, ID document, tax id, photo.
- Device contacts, GPS, merchant basket, offline tap history.
- Our customer-id in the clear (if a technical reference is required, use a pairwise opaque id that cannot be reversed without our HSM).

DESP risk/fraud sees **pseudonymised** payment data. Our local TM sees the person. Keep the two stores access-controlled and purpose-limited.

---

## 6. Compliance

### 6.1 Split of duties

| Duty | Online | Offline | Who |
|---|---|---|---|
| Customer identification / KYC | Full CDD before first holding | Same person; no anonymous offline-only product | Us |
| Payment AML / CFT | Same as other electronic payments (AMLR, Transfer of Funds, our TM + DESP risk) | **Not** on individual taps. Risk is capped by Commission holding and transaction limits (unpublished) | Us on fund/defund only |
| Fraud | Our TM + Feedzai component | SE applet (double-spend). We cannot fraud-score a tap we cannot see | Shared |
| Privacy vs Eurosystem | Pseudonymous settlement ids | No settlement message at all | Architecture |
| Privacy vs us | We see payer, payee (if ours), amount, timestamps of *online* txns | We see load/unload only | Data-minimisation in `wallet-api` |
| SCA | Required | Device-local per minimum UX / applet; not an online SCA | App + SDK |
| Sanctions / PEP | At onboarding and periodic review; freeze online holding | Cannot freeze value already on SE until the device reconnects — treat as a residual-risk item | MLRO |
| GDPR | We are controller for customer data. Eurosystem is not our processor for civil identity because they never get it | Same | DPO |
| DORA | DESP is a critical ICT dependency | SDK/applet is a critical ICT dependency | CISO |

### 6.2 KYC / AML operating model

**Onboarding**

- Reuse the ASPSP KYC. Digital euro is not a reason to lower CDD.
- One natural person → one first-wave DEAN (pilot rule). If the adopted Regulation allows several accounts, the **individual** cap applies across them — we will need a person-level cap registry. Design the identity map for that, even if we only issue one DEAN.
- No onboarding of customers we cannot identify.

**Online payments**

- Transaction monitoring on every online credit/debit, including waterfall.
- DESP risk component is consulted; our rules can still decline.
- Travel-rule / transfer-of-funds obligations: apply the then-current law. Do not assume the Eurosystem does this for us.
- SARs stay in our MLRO process. Never put a SAR on a DESP ticket.

**Offline**

- Load and unload are AML events, analogous to ATM withdrawal / cash deposit.
- Enforce Commission offline holding limit and offline transaction limit as soon as the implementing act exists. Until then, offline stays **feature-flagged off** in any environment that could be mistaken for production.
- Do not log inferred spends (e.g. by differencing device balances at each reconnect) into TM in a way that reconstructs the offline shopper graph. Differencing for *cap enforcement* and *clearance* is allowed; building a shadow spend ledger is not.

### 6.3 Privacy design (non-negotiable tests)

A privacy review fails the release if any of these are true:

1. A DESP request contains a field that can directly identify the customer.
2. An offline tap is uploaded.
3. A support agent can see another customer’s civil identity next to a Eurosystem settlement id without a four-eyes break-glass.
4. Analytics vendors receive DEAN + name.
5. The official app contingency path phones home to us with more data than the own-app path.

EDPS oversight is part of the official design story. Our DPO treats digital-euro data as high-risk processing and runs a DPIA before first DESP call that uses real customer identifiers — including sandbox if those identifiers are real.

### 6.4 Certification, self-assessment, annual attestation

Draft rulebook v0.91 sketches FE / BE / E2E certification, device/app certification, self-assessment, and annual compliance attestation. It is **not** the frozen lab list. We still staff the work now, because it is on the critical path.

| Artefact | Scope | Cadence | Owner |
|---|---|---|---|
| Front-end certification | Own iOS + Android app, SDK version pin, minimum UX, accessibility, NFC, SCA | Each release that touches payment UX; and on SDK major | Mobile + QA |
| Back-end certification | `desp-adapter`, distribution, DCA ops, security, resiliency | Each adapter major; annual | Platform + security |
| End-to-end certification | Onboard → fund → each use case → defund → offboard, plus failure paths | Before go-live and after material scheme change | QA |
| Device / SE eligibility matrix | Phones we claim to support (eSE / eSIM / integrated SE) | Quarterly | Mobile + offline |
| Self-assessment | Scheme checklist against the *binding* rulebook | Before adherence and on each rulebook version | Compliance |
| Annual attestation | Signed statement we still adhere, including outsourced bits | Annual | CEO / CCO |
| Outsourcing register | Every TSP that touches DESP data or the app | Live | Legal |

Non-adherence risk the draft already flags: remediation orders, fines, suspension, termination. Build a rulebook-change process (legal watch → gap analysis → ticket → recertify) rather than a one-off project.

### 6.5 Other law that applies even before the Digital Euro Regulation exists

We are already a PSP. Digital-euro work does not sit in a law-free sandbox:

- PSD2 / upcoming PSR and PSD3 as applicable
- AMLR 2024/1624 and national AML
- GDPR
- DORA
- European Accessibility Act
- EBA outsourcing guidelines
- Consumer-protection / distance-marketing rules for our T&Cs

The 2027 pilot explicitly keeps PSPs under this existing law. Our pre-issuance sandboxes will do the same.

---

## 7. Workstreams, teams, deliverables, dependencies

Assume a single programme. Headcount is indicative for a mid-size PI/EMI or a bank side-car team; a large CI will fold several streams into existing platforms.

| ID | Workstream | Core team | First deliverables | Depends on |
|---|---|---|---|---|
| W1 | Licence & scheme | Legal, licensing, NCB relationship | Written confirmation we are an ASPSP that can join; DCA access path (direct/indirect); rulebook-watch memo each quarter | External: Regulation, NCB |
| W2 | Product / UX | Product, design | Journey specs in §3 as testable acceptance criteria; minimum-UX traceability matrix; feature flags | Published min UX; SDK |
| W3 | Mobile | iOS, Android | App shells; SDK integration spikes; NFC payer; accessibility | W2, Eurosystem SDK |
| W4 | Offline | Mobile + platform | Distribution component from ECB reference impl; SE personalisation; clearance jobs; lost-device script | Offline spec, G+D applet, W3, W8 |
| W5 | DESP adapter | Platform | Mock REST client; mTLS; idempotency; settlement + alias + risk + SEPI clients | Interface spec (not yet public to us) |
| W6 | Waterfall & accounts | Payments + core banking | Same-PSP link; cap engine; reverse waterfall in the payment path | Holding-cap parameter; W5; W8 |
| W7 | Cash | Ops + partners | Decision: operate or contract; if contract, signed partner | W1, W6 |
| W8 | DCA & treasury | Treasury, Finance | DCA runbook; manual + automated liquidity; accounting policy | E3; Finance sign-off |
| W9 | KYC/AML & privacy | MLRO, DPO, TM | DPIA; TM rules for fund/defund + online; offline-limit parameters; no-identity-to-DESP tests | AMLR; Commission offline act |
| W10 | Risk / fraud | Fraud + W5 | Feedzai client; decline-reason mapping; dual-control with local TM | Risk-component API |
| W11 | Disputes & care | Ops, CX, legal | Case system; scripts including “we cannot see offline taps”; desk hours | W2, scheme dispute annex |
| W12 | Security & DORA | CISO | Threat model; SE/SDK SBOM; incident comms with NCB; red-team of adapter | W4, W5 |
| W13 | Certification & QA | QA, compliance | FE/BE/E2E evidence pack; contract tests; attestation calendar | All of the above |
| W14 | Programme control | Eng lead + compliance lead | This plan; kill-criteria review each quarter; dependency radar on Regulation / rulebook / DESP | — |

**Critical external dependencies (we cannot code around them)**

1. Adoption of the Digital Euro Regulation.
2. Binding scheme rulebook and the missing functionality roll-out plan.
3. DESP interface specifications issued to non-pilot PSPs.
4. SDK + offline applet availability outside the 36-PSP cohort.
5. Individual holding-limit decision.
6. Commission implementing act on offline AML limits.
7. DCA eligibility for our licence type.
8. Scheme participation window for new distributors.

---

## 8. Phased 2026–2029 milestone plan

All dates are **working assumptions**. Issuance during 2029 assumes Regulation adoption in 2026 and a later Governing Council decision. If either slips, the whole right-hand side of this table slides. We do not staff a public launch date.

| Phase | Calendar (working assumption) | We do | We do **not** do |
|---|---|---|---|
| **P0 — Constrain** | 2026 Q3–Q4 | Confirm ASPSP licence and DCA path. Stand up the repo (§11). Write T&C outline, DPIA draft, accounting policy draft. Build `desp-adapter` against a **mock**. Parameterise cap + offline limits. Quarterly rulebook-watch (v0.91 is input, not spec). Board approves this plan and the kill-criteria. | Implement frozen v0.91 messages. Bid for the closed pilot. Market a wallet. Hard-code €3,000. |
| **P1 — Skeleton** | 2027 H1 | Own-app skeleton + feature flags. Distribution-component spike from the reference impl (if published to non-pilot parties). Identity map. Waterfall state machine on fake balances. Cash-channel make-or-buy decision. | Connect to production DESP. Onboard real consumers. Claim interoperability with the 36 pilot PSPs. |
| **P2 — Watch the pilot, do not join it** | 2027 H2 – 2028 H1 (pilot ops: 12 months from second half of 2027, extendable by 6 months) | Read public pilot feedback. Reuse only *stable* interface ideas. If the Eurosystem opens a non-pilot sandbox, enter it. If it does not, stay on mocks + any public specs. Hire/train certification. Treasury dry-run of manual DCA funding. | Pretend we are a pilot PSP. Use beta-digital-euro legal treatment as if it were legal tender. |
| **P3 — Integrate** | 2028 | Real DESP sandbox (when offered). Alias, risk, SEPI, settlement. Offline load/spend/unload on lab devices. Reverse waterfall against a test payment account. FE/BE certification dry-runs. Dispute desk rehearsal. | Public waitlist that implies a date. VAS. Acquiring. |
| **P4 — Certify** | 2028 H2 – 2029 H1 | E2E certification. Self-assessment against the **binding** rulebook. First annual attestation pack ready. Device matrix signed. Liquidity floor approved by ALCO. Go/no-go under §9. | Go-live because “2029” was in a slide. |
| **P5 — Scheme join & issuance-gated launch** | During 2029, **only if** Regulation is adopted **and** Governing Council decides to issue **and** we are certified | Adherence signature. Production DESP + DCA. Staffed desk. Enable flags in this order: onboard → account fund/defund → online P2P → e-comm → shop NFC → cash → waterfall → offline. | Enable offline before the Commission limits exist. Enable cash before a channel exists. |

**Internal launch order** (production flags)

1. Onboard + linked-account fund/defund (no P2P).
2. Online P2P (alias + DEAN).
3. E-commerce payer.
4. Shop NFC payer.
5. Waterfall / reverse waterfall (may be technically live from step 1, but only advertised once certified).
6. Cash in/out.
7. Offline load / P2P tap / unload.

Each step has its own certification evidence. Skipping ahead to offline because it is “the interesting part” is a kill-criterion breach.

---

## 9. Risks, kill-criteria, open questions

### 9.1 Risks

| Risk | Effect | Mitigation |
|---|---|---|
| Regulation slips past 2026 or fails | 2029 issuance vanishes; spend is stranded | Modular build (P0–P1 are reusable PSP plumbing). Quarterly kill review. |
| v0.91 treated as spec by engineers | Rework when the binding book lands | Written ban in CONTRIBUTING; adapter stays mock-first. |
| No DESP access for non-pilot PSPs until late 2028 | Compression of P3–P5 | Keep mocks honest; do not staff a 40-person integration team in 2027. |
| Holding cap set very low | Reverse waterfall becomes the product; DCA liquidity risk jumps | Cap engine is parametric; ALCO scenario-tests several hypotheticals (including the published test band up to €3,000) without adopting any. |
| Commission offline limits very low | Offline UX is pointless; SE work stranded | Feature-flag offline; do not market it until numbers exist. |
| Eligible SE not present on enough customer devices | Offline cohort too small | Device matrix; honest UX; no fake-software-wallet fallback. |
| DCA indirect access expensive or refused | We cannot distribute | E3 is a kill gate, not a hope. |
| Identity leak to DESP | Legal + political incident | Contract tests in CI; privacy kill-switch. |
| SDK licence / export / security terms block our app store build | Own-app path dies | Contingency: Eurosystem app for online only. |
| Cash partner missing (PI/EMI) | Scheme journey gap | Make-or-buy in P1; if buy fails, document a scheme exception request — do not invent one. |
| Deposit outflow / ALM (if we are a CI) | Bank-level issue, not a wallet bug | Holding cap is the official mitigator; out of this repo but on the CFO risk log. |
| Scope creep into acquiring or VAS | Certification and this plan collapse | Repo boundary in §11. |
| Staff treat 2027 pilot comms as our launch | Mis-selling | Comms rule: we are not in the 36. |

### 9.2 Kill-criteria (any one is enough to stop build)

Stop or freeze spend and escalate to the board if:

1. We lose, or fail to obtain, the ASPSP licence (E1).
2. We cannot obtain direct or indirect DCA access (E3).
3. The adopted Regulation forbids our licence type from distributing.
4. The binding rulebook makes a distributing-only consumer wallet impossible without also becoming an acquirer, and the firm refuses that role.
5. Offline is declared mandatory for adherence **and** the SE applet is not licensable to us.
6. A privacy or security assessment shows we cannot connect to DESP without sending civil identity.
7. Regulation is not adopted by a board-set review date (propose **end-2027** as the first formal kill/recast review, given 2029 readiness depends on a 2026 working assumption that will already be late).
8. The firm decides it will not price basic services at zero (that is a scheme breach, not a pricing tweak).

A slipped SDK or a late sandbox is a **delay**, not an automatic kill. Inventing a private ledger “until DESP is ready” *is* a kill.

### 9.3 Open questions (do not fill with guesses)

| # | Question | Who must answer | Until then |
|---|---|---|---|
| Q1 | What is the individual holding limit? | ECB / co-legislators | Parameter; hypotheticals only in tests |
| Q2 | What are the offline holding and transaction AML limits? | Commission implementing act | Offline flag off in anything resembling prod |
| Q3 | When can a non-pilot PSP adhere and get DESP credentials? | Eurosystem | Assume “after pilot learning, before issuance”, not a date |
| Q4 | What is the functionality roll-out plan for scheme participants? | Eurosystem / RDG | Our internal order in §8; rewind if they mandate a different order |
| Q5 | Will production require open funding (linked account at another PSP)? | Binding rulebook / Regulation | Same-PSP only |
| Q6 | Multiple digital-euro accounts or joint accounts? | Regulation (proposal allows them; pilot does not) | One DEAN per person |
| Q7 | Exact netting of online + offline against one cap | Scheme / ECB | Sum both; single remaining-capacity |
| Q8 | Production DCA: automated floor/ceiling or still manual? | Eurosystem | Automate *our* side |
| Q9 | Certification labs, fee, and evidence format | Binding rulebook | Follow draft structure, no lab contracts yet |
| Q10 | Scheme / DESP participation fees payable by PSPs | Not published | Do not budget a made-up number; budget *our* build cost only |
| Q11 | Legal fate of offline value on a dead / destroyed device | Regulation + scheme | Treat as cash-like; legal memo in P1 |
| Q12 | Whether a card / wearable offline form factor is first-wave | ECB + manufacturers | Phones only |
| Q13 | Alias types after the pilot (email, IBAN, EUDI wallet?) | Scheme | Type field extensible; ship mobile number first |
| Q14 | How EU Digital Identity Wallet stores or presents digital euro | Commission / ECB | Watch; do not build a second wallet |
| Q15 | Beta-to-legal-tender migration of any data model | Eurosystem | Irrelevant to us (we are not in the pilot); still watch breakages |
| Q16 | Merchant refund primitives and dispute SLAs | Binding dispute annex | Generic case system |
| Q17 | Indirect DCA: who is allowed to sponsor a PI/EMI | NCB practice | Legal workstream E3 |
| Q18 | Whether the official app becomes mandatory for inclusion | Regulation / rulebook | Own-app primary; official app contingency |

---

## 10. Key decisions

| # | Decision | Rationale |
|---|---|---|
| D1 | Offering = distributing-PSP **consumer wallet only** | Matches the licence we can hold, the journeys we must ship, and the boundary of this repo. Acquiring, VAS, and DEaaS are separate products. |
| D2 | Do not apply to the 2027 pilot | The 36 PSPs are already selected. A new wallet is a build toward later scheme participation. |
| D3 | Primary front end = **own app + Eurosystem SDK + mandatory offline SDK** | We already owe the customer interface, KYC session, linked-account waterfall, and offline tap UX. One certified surface. Official app is contingency only. |
| D4 | Same-PSP linked account only, until open funding is specified | That is the only specified funding model. Building cross-PSP now is invention. |
| D5 | Mock-first `desp-adapter`; no freeze on rulebook v0.91 | v0.91 is non-binding and “should not be used for pilot or implementation purposes”. |
| D6 | Holding cap and offline AML limits are **parameters**, never constants that look official | No adopted numbers exist. €3,000 is a published hypothetical only. |
| D7 | Offline stays feature-flagged off until the Commission limits exist **and** the applet/SDK are certified on our device matrix | Otherwise we either invent AML limits or ship an empty SE. |
| D8 | Productise the ECB distribution-component reference implementation; do not run the sample in production | It is the official bridge for fund/defund of the applet; it will contain our AML and account logic. |
| D9 | Never send civil identity to DESP; never upload offline taps | Official privacy design. Also a release-fail test. |
| D10 | Basic services = zero price. No VAS in this codebase | Scheme / proposed Regulation. Monetisation is someone else’s plan. |
| D11 | Launch gated on Regulation + Governing Council issuance + our FE/BE/E2E attestation | 2029 is a readiness target, not a promise. |
| D12 | Cash journey is in scope only if we operate or contract a real channel by P1 | Official journey. A button without a till is a compliance incident. |
| D13 | Internal production flag order: fund → P2P → e-comm → shop → cash → waterfall-visible → offline | Matches dependency on DESP, then NFC, then Commission offline act. |
| D14 | Any TSP is our subcontractor; they do not get a Eurosystem contract | Official outsourcing model. We attest for them. |

---

## 11. Suggested repo / module map (this wallet only)

Greenfield layout for `/home/jango/Git/digital-euro-wallet`. Do not add acquiring, VAS, or a DEaaS control plane here.

```
digital-euro-wallet/
├── docs/
│   └── 02-wallet-service-plan.md          # this file
├── apps/
│   ├── mobile-android/                    # own app; embeds Eurosystem + offline SDKs
│   ├── mobile-ios/
│   └── branch-assist/                     # optional assisted-onboarding UI for staff
├── services/
│   ├── wallet-api/                        # customer BFF: sessions, flags, history
│   ├── desp-adapter/                      # single mTLS REST client (settlement + common errors)
│   ├── alias-client/                      # lot: Sapient/Tremend
│   ├── risk-client/                       # lot: Feedzai
│   ├── sepi-client/                       # lot: Senacor FCS
│   ├── distribution/                      # offline/online fund-defund bridge (PSP domain)
│   ├── offline-clearing/                  # reasonable-efforts clearance
│   ├── waterfall/                         # cap engine + linked-account pulls/pushes
│   ├── dca-liquidity/                     # DCA floor/ceiling, treasury API
│   ├── kyc-aml/                           # CDD hooks, TM for online + fund/defund
│   ├── identity/                          # customer-id ↔ DEAN ↔ alias ↔ SE id (never to DESP)
│   ├── disputes/                          # cases, scheme export package
│   └── config/                            # holding_cap, offline_limits, feature flags
├── packages/
│   ├── desp-contracts/                    # OpenAPI/mocks; no v0.91 PDF scraped types
│   ├── ux-minima/                         # traceability of screens → minimum UX rules
│   └── privacy-tests/                     # CI that fails identity leakage
├── infra/
│   ├── connectivity/                      # VPN / dedicated-line as-code
│   ├── secrets/                           # mTLS material, SE personalisation keys
│   └── observability/                     # traces with correlation id; no PII in logs
└── certification/
    ├── fe/                                # evidence pack
    ├── be/
    ├── e2e/                               # journey tests from §3
    ├── self-assessment/
    └── attestation/                       # annual
```

**Module rules**

- `desp-adapter` is the only process allowed to open a socket to DESP.
- `identity` is the only process allowed to join customer-id to DEAN. `desp-adapter` receives opaque pairwise ids.
- `apps/*` talk only to `wallet-api` and to the Eurosystem SDKs.
- No `acquiring/`, `softpos/`, `conditional-payments/`, or `deaas/` directories.
- `config` values that look like money limits must carry a source tag: `hypothetical_test` | `commission_act` | `ecb_decision` | `unset`.
- Mocks live in `packages/desp-contracts` and are what P0–P2 run against.

**What we consume as binaries / vendor SDKs (not rewritten)**

- Eurosystem Android/iOS SDK (Almaviva/Fabrick, unless the Eurosystem redirects the framework).
- Offline SDK + SE applet (G+D path).
- Optional official app (contingency artefact, not a module we fork).

---

## 12. Immediate next actions (engineering + compliance leads)

1. Confirm E1–E3 in writing (licence, account-servicing scope, DCA path).
2. Adopt D1–D14 in the programme mandate.
3. Scaffold the repo map in §11 and the mock adapter — nothing that calls a real DESP host.
4. Start the DPIA and the accounting-policy memo before the first sandbox identity is minted.
5. Put rulebook v0.91 in a **read-only** legal library, not in `desp-contracts`.
6. Schedule the first kill-criteria review for the quarter after the Regulation’s next public milestone.

That is the whole first offering: a free, capped, unremunerated consumer wallet, distributed by a supervised ASPSP, settled by the Eurosystem, offline only as NFC cash on an ECB applet. Everything else is a different product.

---

## Sources (constraints, not a second FAQ)

Official material this plan is bound by. Read them when they change; do not re-derive design from press quotes.

- ECB, *FAQs on the digital euro* (updated 5 March 2026)
- ECB, *How would the digital euro work?*
- ECB, *FAQs on the digital euro pilot* (updated 14 July 2026) — use-case and technical detail; **pilot ≠ production**
- ECB, *Preparation phase of a digital euro – Closing report* (October 2025) — architecture, REST, DESP lots, rulebook status
- ECB, *ECB selects digital euro service providers* (2/15 October 2025)
- ECB press, 14 July 2026 — 36 PSPs selected; closed pilot
- ECB, *Digital euro scheme rulebook* v0.91 (2 July 2026) — **non-binding**
- European Commission, *FAQs on the digital euro and the legal tender of cash* — privacy split, cash funding, offline AML limits via implementing act
- Commission proposal COM(2023) 369 — not adopted at the time of this plan
