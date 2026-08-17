# Cross-cutting system architecture and 2026–2029 roadmap

> **Draft.** Planning document. Not legal advice. Not an implementation spec.

**Status:** design baseline for a greenfield platform. Not a certified implementation plan.
**Audience:** founders, licence counsel, architects, and engineers scaffolding this monorepo.
**Company defaults:** [00-decisions](00-decisions.md) (EMI, Eurosystem app first, DEaaS is Phase D).
**Sister documents:** [01-licence-and-regulatory-path](01-licence-and-regulatory-path.md) · [02-wallet-service-plan](02-wallet-service-plan.md) · [03-merchant-acquiring](03-merchant-acquiring.md) · [04-conditional-payments](04-conditional-payments.md) · [05-deaas](05-deaas.md)
**Hard facts this document will not re-litigate:** two-tier Eurosystem ledger + five DESP components over PSD2-style synchronous REST; DESP lots already awarded; not DLT; not ECB retail accounts; basic consumer use free; holding cap unpublished; Regulation-gated; rulebook still a draft; functionality roll-out plan for scheme participants is **not** finalised.

---

## 1. Company and platform thesis

### 1.1 What this company is

This is not a crypto wallet, a stablecoin issuer, or a DLT settlement network. A live digital-euro wallet can be offered only by a supervised **account-servicing payment service provider** (credit institution, payment institution, or e-money institution) that joins the Eurosystem’s **intermediated scheme**. The company distributes a central-bank liability, runs the customer interface and KYC/AML, and connects to a centralised multi-region ledger. It does **not** open ECB retail accounts and does **not** settle on DLT.

Four offerings sit on that scheme seat. They are one company, one platform, four commercial faces:

| Offering | Scheme role | Who pays | Why it exists |
|---|---|---|---|
| Consumer / end-user wallet | Distributing PSP | Nobody for basic use | Scheme ticket, user base, legal-tender access |
| Merchant acquiring (SoftPOS + e/m-commerce) | Acquiring PSP | Merchant, via a capped MSC | Designed revenue path; Eurosystem does not ship a turnkey SoftPOS kit |
| Conditional payments and other VAS | Private layer on free basics | Payer, payee, or merchant | Official chargeable extras (reservation of funds, pay-on-delivery, loyalty) |
| Digital euro as a service (DEaaS) | Technical service provider to other PSPs | Client PSP | Make-or-buy for smaller PSPs; no direct Eurosystem contract |

The official 2027 exercise is a **closed** 12-month pilot with 36 already-selected euro-area PSPs. A new firm is building toward **post-Regulation scheme participation** and a possible 2029 issuance — not bidding for that pilot.

### 1.2 Default company shape (recommendation)

**Default: one licensed dual-role ASPSP (distributing + acquiring), with DEaaS and paid VAS as later layers on the same certified stack.**

Stage the legal and product surface; do not stage four separate companies.

| Stage | Legal posture | What ships | What does not |
|---|---|---|---|
| **A — Licence and adapters** (now → Regulation) | ASPSP application in flight; no scheme adherence yet | Compliance OS, DESP/ledger **adapters + mocks**, UX prototypes against published min UX, holding-cap engine with a configurable limit | Live wallet, live acquiring, production DESP clients, certification evidence against draft v0.91 |
| **B — Dual-role scheme build** (Regulation adopted → first issuance window) | Licensed ASPSP; dedicated-cash-account access; rulebook adherence started | Certified distributing + acquiring back-ends; Eurosystem-app distribution first; SoftPOS + e-commerce acceptance | Own-app as the primary consumer channel; DEaaS sold as production; programmable-money features |
| **C — Issuance and VAS** (readiness / possible 2029 issuance) | Dual-role participant in good standing | Basic wallet at zero consumer price; merchant MSC; first paid conditional-payment products | Anything that makes the digital euro programmable money |
| **D — Optional DEaaS** (only after own stack is certified in production) | Same entity, or a tightly ring-fenced TSP affiliate | Pay-as-you-go adapters, processing, POS, front-end, and **indirect** DESP access for client PSPs | A non-PSP pretending it has a Eurosystem contract |

**Why this default, not “DEaaS-first” or “wallet-app-first”.**

- The scheme seat is the scarce asset. DEaaS without a licence is a consultancy that must rent DESP access from someone else. That is a valid adjacent market (see [05-deaas](05-deaas.md)), but it is a weaker opening move: no MSC, no end-user franchise, and a single-counterparty dependency.
- Acquiring is the designed revenue path because basic consumer services must be free and the Eurosystem bears scheme/processing costs. Wallet-only is a cost centre until merchants pay.
- Dual-role is the only posture that covers all four prioritised use cases (P2P send/receive, P2B SoftPOS, P2B e/m-commerce). Role-split PSPs do not.
- Own-app embedding the official Android/iOS SDK makes the **offline SDK mandatory** and binds the front end to published minimum UX plus device/app certification. That is a later differentiator, not a day-one critical path.

### 1.3 What not to build first

Do **not** start with any of the following. They either contradict the official design, spend the licence clock, or freeze a draft.

1. **A DLT / blockchain ledger, token, or “ECB-account” product.** Wrong two-tier model.
2. **A consumer crypto-style app that pretends to hold digital euro.** No licence, no scheme role, no issuance.
3. **Production clients generated from draft rulebook v0.91** as if they were the DESP contract. The draft is explicitly not for pilot or implementation.
4. **Own-app + offline NFC/SE stack as the first engineering milestone** before the licence path and adapter boundaries exist.
5. **DEaaS sold as if this company were a DESP lot winner.** Alias lookup, risk/fraud, app/SDK, offline, and SEPI are already awarded (Sapient/Tremend, Feedzai, Almaviva/Fabrick, Giesecke+Devrient, Senacor FCS). Service requests go first to the first-ranked provider.
6. **A bid to join the 2027 closed pilot.** Eligibility closed; participation is unpaid; interfaces may change before legal-tender issuance.
7. **Programmable money, on-chain conditions, or “smart-contract digital euro”.** Conditional payments are a **PSP-side** extra layer on reservation-of-funds, not Eurosystem-programmed money.
8. **Pricing basic consumer access, P2P, or holding.** Basic use is free. Monetise merchants and VAS.
9. **Hard-coding a €3,000 holding cap or any offline AML amount.** Those numbers are unpublished. €3,000 was a hypothetical used in calibration tests.
10. **Four uncoordinated products** (wallet repo, acquiring repo, VAS repo, DEaaS repo) that each invent their own DESP client, KYC store, and audit log.

### 1.4 How the four offerings share one platform

```mermaid
flowchart LR
  subgraph company [One licensed ASPSP]
    W[Wallet / distributing]
    A[Acquiring]
    V[VAS / conditional payments]
    D[DEaaS tenant layer]
  end
  W --> Shared
  A --> Shared
  V --> Shared
  D --> Shared
  subgraph Shared [Shared platform]
    C[Compliance OS]
    L[Ledger adapter]
    P[DESP adapters]
    H[Holding-cap / waterfall]
    I[Identity / pseudonym map]
  end
  P --> DESP[Five DESP lots]
  L --> LED[Eurosystem multi-region ledger]
```

Wallet and acquiring are **scheme roles**. VAS is a private product on top of scheme primitives. DEaaS is a tenancy and packaging layer over the same adapters. Nothing in DEaaS is allowed to bypass the compliance OS or to mint a second ledger client.

Detail for each offering lives in the sister documents. This file owns the seams.

---

## 2. System context

Actors and systems the company must treat as real, even while several of the right-hand boxes are not yet production-final.

```mermaid
C4Context
    title Digital euro platform — system context

    Person(enduser, "End user", "Natural person or eligible end user")
    Person(merchant, "Merchant", "Shop, e-commerce, or SoftPOS acceptor")
    Person(ops, "PSP operations / MLRO", "KYC, disputes, attestations")
    Person(clientpsp, "Client PSP", "Smaller ASPSP buying DEaaS")

    System(platform, "This company — dual-role PSP platform", "Wallet BFF, acquiring, VAS, DEaaS, compliance OS")

    System_Ext(euApp, "Eurosystem digital euro app", "Official consumer app — default distribution channel")
    System_Ext(sdk, "Official Android / iOS SDK + offline SDK", "Almaviva/Fabrick; offline SDK mandatory if own-app")
    System_Ext(ownApp, "Optional own app", "Embeds official SDK; must meet min UX")
    System_Ext(se, "ECB secure-element applet", "On-device offline value; G+D offline lot")
    System_Ext(device, "User / merchant device", "NFC, SE, online connectivity")

    System_Ext(alias, "DESP alias lookup", "Sapient / Tremend")
    System_Ext(risk, "DESP risk / fraud", "Feedzai")
    System_Ext(sepi, "DESP SEPI", "Senacor FCS — secure exchange of payment info")
    System_Ext(offlineLot, "DESP offline component", "Giesecke+Devrient")
    System_Ext(appLot, "DESP app / SDK component", "Almaviva / Fabrick")
    System_Ext(ledger, "Eurosystem core ledger", "Centralised multi-region issuance and settlement — not DLT")
    System_Ext(dca, "DESP dedicated cash account", "Direct or indirect access required by draft scheme")
    System_Ext(bank, "Linked ASPSP account", "Funding, defunding, waterfall, reverse waterfall")
    System_Ext(cash, "Cash in / cash out", "Designated public body or cash agent, if used")
    System_Ext(nca, "NCA / FIU / NCB", "Licence, AML, scheme participation agreement")

    Rel(enduser, euApp, "Uses")
    Rel(enduser, ownApp, "Uses later")
    Rel(enduser, device, "Holds SE / NFC")
    Rel(merchant, platform, "Accepts via SoftPOS / e-com")
    Rel(ops, platform, "Operates")
    Rel(clientpsp, platform, "Consumes DEaaS")

    Rel(euApp, appLot, "Hosted / issued by")
    Rel(ownApp, sdk, "Embeds")
    Rel(sdk, platform, "PSP back-end sessions")
    Rel(euApp, platform, "PSP back-end sessions")
    Rel(device, se, "Hosts applet")
    Rel(se, offlineLot, "Provision / sync")
    Rel(device, device, "Offline NFC P2P / P2B")

    Rel(platform, alias, "PSD2-style sync REST")
    Rel(platform, risk, "PSD2-style sync REST")
    Rel(platform, sepi, "PSD2-style sync REST")
    Rel(platform, appLot, "PSD2-style sync REST")
    Rel(platform, offlineLot, "PSD2-style sync REST")
    Rel(platform, ledger, "Issuance / settlement REST")
    Rel(platform, dca, "Liquidity")
    Rel(platform, bank, "AIS/PIS or account-servicing link")
    Rel(platform, cash, "Fund / defund")
    Rel(platform, nca, "Licence, SAR, attestations")
```

### 2.1 Context notes that affect design

- **Two tiers, one liability.** The Eurosystem issues and settles. The PSP is the customer interface. Holdings on the ledger are the Eurosystem’s liability, addressed by **pseudonymous identifiers**, not by legal names.
- **Five DESP lots are not a market we enter.** We integrate. First-ranked contractors receive service requests first. Second-ranked exist for fallback, not as an alternative product strategy.
- **Channel choice is a certification choice.** Eurosystem app → we still run the back-end, KYC, liquidity, waterfall, disputes. Own-app → we additionally take the official SDK, the **mandatory offline SDK**, min UX, and a larger front-end certification surface.
- **Offline is proximity NFC**, device-to-device, using an ECB-provided SE applet. The PSP runs a **distribution component** for fund/defund and must make reasonable efforts to **clear offline balances**. The Eurosystem still hosts issuance.
- **Linked account is mandatory infrastructure**, not a nice-to-have. Funding, defunding, waterfall, and reverse waterfall all depend on it.
- **Client PSPs** appear only in Stage D. Until then the right-hand edge of the diagram is DESP + ledger + banks + authorities.

---

## 3. Logical architecture (bounded contexts)

Hexagonal / ports-and-adapters. Every arrow that leaves the company toward DESP, the ledger, a bank, or a device OS goes through a port. Domain models do not import vendor SDKs.

```mermaid
flowchart TB
  subgraph channels [Channels]
    EU[Eurosystem app host]
    OA[Own-app BFF]
    POS[SoftPOS / merchant SDK]
    EC[E-commerce / m-commerce API]
    TEN[DEaaS tenant API]
    OPS[Ops / MLRO console]
  end

  subgraph domains [Bounded contexts]
    WAL[Wallet]
    ACQ[Acquiring]
    VAS[VAS / conditional payments]
    DEA[DEaaS tenancy]
    CMP[Compliance OS]
    ID[Identity and pseudonyms]
    CAP[Holding-cap and waterfall]
    OFF[Offline distribution]
    DSP[Disputes and scheme ops]
  end

  subgraph adapters [Anti-corruption adapters]
    A1[Alias port]
    A2[Risk / fraud port]
    A3[App / SDK port]
    A4[Offline / SE port]
    A5[SEPI port]
    A6[Ledger port]
    A7[DCA / liquidity port]
    A8[Linked-account port]
  end

  channels --> WAL
  channels --> ACQ
  TEN --> DEA
  OPS --> CMP
  OPS --> DSP

  WAL --> ID
  WAL --> CAP
  WAL --> OFF
  WAL --> CMP
  ACQ --> CMP
  ACQ --> ID
  VAS --> WAL
  VAS --> ACQ
  DEA --> WAL
  DEA --> ACQ
  DEA --> VAS

  WAL --> A1
  WAL --> A3
  WAL --> A5
  WAL --> A6
  ACQ --> A5
  ACQ --> A2
  CAP --> A6
  CAP --> A8
  OFF --> A4
  OFF --> A6
  CMP --> A2
  ID --> A1
  DSP --> A5
```

### 3.1 Bounded contexts

| Context | Responsibility | Owns data | Must not own |
|---|---|---|---|
| **Wallet** | Onboarding journeys, access, liquidity instructions, P2P, payer-side P2B, balances as *projections* of ledger + offline | PSP-side wallet records, linked-account refs, device bindings | Legal identity documents; raw DESP payloads; merchant MSC pricing |
| **Acquiring** | Merchant onboarding, SoftPOS and e/m-commerce acceptance, authorisation, capture-like completion, MSC invoicing | Merchant master, terminals, acceptance contracts, fee schedules | End-user KYC store; ledger accounts |
| **VAS / conditional payments** | Reservation of funds, condition graphs (delivery, time, claim), paid extras | VAS agreements, condition state, fee events | Core settlement; any “programming” of the digital euro itself |
| **DEaaS tenancy** | Tenant isolation, entitlements, metering, indirect DESP access, white-label config | Tenant contracts, API keys, usage | A second DESP connection; a bypass of Compliance OS |
| **Compliance OS** | KYC/KYB, AML/CFT for online payments, sanctions, case management, record-keeping, annual attestation evidence, outsourcing register | Legal-identity store, cases, SARs, policies | Ledger balances; offline transaction payloads (PSP must not see them) |
| **Identity and pseudonyms** | 1:1 map of legal customer → scheme pseudonym(s); alias registration; device identity | Pseudonym map, alias handles | Transaction history as a surveillance store |
| **Holding-cap and waterfall** | Configurable individual cap, waterfall off to linked account, reverse waterfall in, unremunerated holdings | Cap policy, waterfall instructions, exceptions | The official cap number (it is an input) |
| **Offline distribution** | Fund/defund the SE applet, reconcile when online, clear stale offline balances, enforce Commission offline limits once published | Distribution sessions, last-known offline balance *hints*, device SE state | Offline P2P/P2B payloads (those stay on devices) |
| **Disputes and scheme ops** | Scheme dispute process, branding compliance, self-assessments, certification evidence pack | Cases, evidence, attestations | Re-implementation of DESP risk |

### 3.2 Shared kernel (deliberately small)

Only these types cross context boundaries as published contracts:

- `PartyId` (internal), `SchemePseudonym`, `WalletId`, `MerchantId`, `TenantId`
- `Amount` (EUR minor units + explicit currency = EUR)
- `PaymentRef`, `ReservationId`, `DisputeId`
- `Channel` = `eurosystem_app | own_app | softpos | ecommerce | offline_nfc | deaas`
- `SchemeRole` = `distributing | acquiring | dual`
- Domain events listed in §4.1

No shared “User” god-object. Compliance sees legal persons. Wallet sees pseudonyms. Acquiring sees merchants. DEaaS sees tenants.

### 3.3 Runtime view (target, not day one)

```mermaid
flowchart LR
  subgraph edge [Edge]
    APIGW[API gateway / mTLS]
  end
  subgraph core [PSP control plane]
    WALAPI[wallet-api]
    ACQAPI[acquiring-api]
    VASAPI[vas-api]
    DEAAPI[deaas-gateway]
    CMPAPI[compliance-os]
    CAPENG[holding-cap engine]
    OFFSVC[offline-distribution]
    WF[workflow / saga runner]
  end
  subgraph data [PSP data]
    PG[(PostgreSQL — operational)]
    KYC[(KYC vault — separate)]
    EVT[(event log / audit)]
  end
  APIGW --> WALAPI
  APIGW --> ACQAPI
  APIGW --> VASAPI
  APIGW --> DEAAPI
  WALAPI --> CAPENG
  WALAPI --> OFFSVC
  WALAPI --> WF
  ACQAPI --> WF
  VASAPI --> WF
  WALAPI --> PG
  ACQAPI --> PG
  CMPAPI --> KYC
  WALAPI --> EVT
  CMPAPI --> EVT
```

Day one implements **in-process ports + mocks**, not this topology. The topology is the target the package boundaries must already respect.

---

## 4. Integration contracts: specify now vs hide behind adapters

Draft rulebook v0.91 (2 July 2026) is **not** an implementation contract. Framework agreements with DESP vendors do **not** authorise a production build-out. The functionality roll-out plan for scheme participants is **not** finalised. Therefore the platform distinguishes **owned contracts** from **foreign contracts**.

### 4.1 Specify now (owned; versioned in this repo)

These are stable enough to write OpenAPI / CloudEvents / JSON Schema for in the first scaffolding PRs.

| Contract | Owner | Why it is safe now |
|---|---|---|
| Internal domain events (`WalletApplicationStarted`, `PartyKyced`, `PseudonymIssued`, `WalletOpened`, `FundingRequested`, `FundingSettled`, `PaymentInitiated`, `PaymentSettled`, `WaterfallExecuted`, `OfflineFunded`, `OfflineDefunded`, `OfflineBalanceCleared`, `MerchantOnboarded`, `AcceptanceCompleted`, `ReservationPlaced`, `ReservationReleased`, `ConditionSatisfied`, `DisputeOpened`, `AttestationFiled`) | `packages/contracts` | Entirely ours |
| Compliance case model (KYC, KYB, TM alert, SAR, retention clock) | Compliance OS | Driven by existing PSD2 / AMLD / GDPR, not by DESP |
| Holding-cap policy API (`limit`, `used`, `headroom`, `waterfall_target`, `reverse_waterfall_source`) | Holding-cap engine | Limit is an injected parameter; the algorithm is ours |
| Merchant and MSC invoice model | Acquiring | MSC *cap* is regulation-gated; the invoice shape is ours |
| VAS reservation / condition graph | VAS | PSP-side extra layer; do not wait for a Eurosystem “smart contract” |
| DEaaS tenant, entitlement, and metering model | DEaaS | No DESP dependency to define tenancy |
| Audit / evidence envelope (who, what, when, purpose, legal basis, artefact hash) | Compliance OS | Needed for annual attestation regardless of DESP shape |
| Min-UX journey maps as **prototype** fixtures (onboarding, fund, pay P2P, pay in-shop, pay online, pay offline, waterfall) | `apps/ux-prototypes` | Annex B1 is published; we prototype against it, we do not certify against it |
| Adapter *interfaces* for the six foreign systems in §4.2 | `packages/desp-client`, `packages/ledger-client` | The **port** is ours even when the **HTTP** is not |

### 4.2 Hide behind adapters (foreign; no production client from the draft)

Treat every field name, status code, and idempotency rule from the current draft as **fixture data for mocks**, not as a frozen SDK.

| Foreign system | Contractor (1st / 2nd) | Port we own | Why it stays behind an adapter |
|---|---|---|---|
| Alias lookup | Sapient/Tremend / equensWorldline | `AliasPort` | REST resource model not production-final |
| Risk / fraud | Feedzai / Capgemini | `RiskPort` | Scoring, hold, and case-handoff shapes will move; privacy constraints are strict |
| App / SDK | Almaviva/Fabrick / Sapient-Tremend | `AppSdkPort` | Session, device binding, push, and min-UX hooks ship with the official SDK, not with us |
| Offline solution | Giesecke+Devrient / equensWorldline | `OfflinePort` | SE applet, personalisation, fund/defund, and clear-balance APIs are vendor + ECB |
| SEPI (secure exchange of payment information) | Senacor FCS / equensWorldline | `SepiPort` | Payer/payee payment-info exchange; likely the most volatile payload |
| Core ledger (issuance, settlement, status) | Eurosystem | `LedgerPort` | Centralised multi-region REST exists in draft form; rulebook says do not implement the draft |
| Dedicated cash account | Eurosystem / NCB path | `LiquidityPort` | Direct vs indirect access is a licence/participation decision, not a code decision |
| Linked bank account | Our ASPSP or partner AIS/PIS | `LinkedAccountPort` | Account-servicing vs third-party AIS/PIS changes the legal basis |
| Scheme disputes / branding / certification evidence | Scheme manager | `SchemeOpsPort` | Placeholders remain in the draft (liability, exemptions, some timelines) |

**Adapter law:**

1. Domain code depends on the port. Only the adapter package depends on a vendor SDK or a generated OpenAPI client.
2. Every adapter has a **mock**, a **recorded-fixture** implementation, and a later **live** implementation. Tests default to mock.
3. Regenerating a client from a newer rulebook/DESP spec is a single PR in the adapter package. It must not rewrite wallet or acquiring.
4. No adapter leaks a vendor type into an event payload.
5. We do **not** vendor-lock the domain to Feedzai, G+D, or Almaviva types. Those firms run DESP. They are not our product.

### 4.3 What “PSD2-style synchronous REST” means for us

Until the production spec is issued, assume Berlin-Group-like conventions (OAuth2/mTLS, idempotency keys, explicit status resources, problem+json) and encode those assumptions as **adapter middleware**, not as domain logic:

- one request → one synchronous decision or a `202` + status poll
- idempotency key on every fund, defund, pay, reserve, waterfall
- correlation id from edge to audit log
- no asynchronous “eventual settlement” story that implies DLT finality

If the live DESP diverges, only middleware changes.

---

## 5. Data, identity, privacy, holding-cap / waterfall

### 5.1 Two identities, one person

The Eurosystem settles under **pseudonymous identifiers** and must not be able to identify individuals. The PSP is the customer interface and **does** identify them. Offline transaction details stay on devices.

```mermaid
flowchart LR
  LEGAL[Legal identity — KYC vault] -->|restricted map| PSEUDO[Scheme pseudonym]
  LEGAL -.->|never| LED[Eurosystem ledger]
  PSEUDO --> LED
  LEGAL --> AML[Online AML / TM]
  FUND[Fund / defund metadata] --> AML
  OFFTX[Offline tx details] -->|stay on device| DEV[SE / device]
  DEV -.->|PSP does not receive| AML
```

| Store | Contents | Access | Retention |
|---|---|---|---|
| **KYC vault** | Legal name, DoB, address, ID document hashes, video-ident artefacts, UBO for merchants | Compliance OS + MLRO; not readable by wallet-api or DEaaS tenants | AML statutory clock; separate encryption keys |
| **Pseudonym map** | `PartyId ↔ SchemePseudonym` (+ alias handles) | Identity context only; dual-control to export | Life of the wallet + statutory |
| **Operational DB** | Wallet projections, payments we are a party to, merchant data, VAS state | Need-to-know per service | Business + scheme |
| **Audit / evidence** | Immutable envelopes | Append-only; WORM or equivalent | Attestation + supervisory |
| **Device / SE** | Offline balances and offline tx | User device; PSP sees fund/defund and last-clear state | Device + Commission offline rules |

GDPR posture: we are controller for KYC and online payments; the Eurosystem is not our sub-processor for identity because it never receives identity. Purpose limitation is enforced by the split stores, not by a policy PDF.

### 5.2 Online vs offline AML

- **Online payments:** same AML/CFT and customer-identification duties as other electronic payments. Transaction monitoring lives in Compliance OS and may consult `RiskPort` (Feedzai lot) without sending unnecessary identity attributes.
- **Offline:** the PSP sees **funding and defunding** only. AML/CFT risk is capped by **Commission** holding and transaction limits (implementing act, unpublished). Do not invent those limits. Put them in the same config surface as the online holding cap.

### 5.3 Holding-cap and waterfall engine

Holdings are **unremunerated** and **individually capped** to moderate store-of-value use. The number is unknown. Payments above the cap use the linked-account **waterfall**. **Reverse waterfall** pulls from the linked account so a payment can complete when the wallet headroom is insufficient. Offline balances must be included in the PSP’s “reasonable efforts to clear” duty; they must not be an untracked second pocket that breaks the cap.

Engine rules (implement now, numbers later):

1. `online_cap`, `offline_hold_limit`, `offline_tx_limit` are configuration, each independently `unknown | {amount, source, as_of}`.
2. If a limit is `unknown`, the engine can still run in `shadow` (compute what it *would* do) and in `enforce` it must fail closed for any flow that *requires* a published limit (do not ship live enforcement of a guessed €3,000).
3. Waterfall: `wallet_balance + incoming > online_cap` → push excess to `LinkedAccountPort`.
4. Reverse waterfall: `wallet_headroom < debit` and linked account can supply → pull, then debit, never exceeding cap.
5. Offline fund is refused if it would break the (once published) offline hold limit or the online cap policy the PSP is required to apply.
6. No interest, no rewards that are economically remuneration of the holding.
7. Every decision emits `WaterfallExecuted` / `ReverseWaterfallExecuted` with the policy version.

```mermaid
sequenceDiagram
    actor User
    participant Wallet
    participant Cap as Holding-cap engine
    participant Ledger as LedgerPort
    participant Bank as LinkedAccountPort

    User->>Wallet: Pay 80 (wallet 20, cap 50, unknown remainder)
    Wallet->>Cap: Authorise debit 80
    Cap->>Cap: headroom = cap - balance
    alt reverse waterfall needed and linked account available
        Cap->>Bank: Pull 30 (example)
        Bank-->>Cap: Pulled
        Cap->>Ledger: Credit wallet 30 then debit 80
    else would exceed cap and no linked account
        Cap-->>Wallet: Decline — cap policy
    end
    Ledger-->>Wallet: Settled
```

The amounts in the sequence are illustrative. Tests use fixtures, never a hard-coded official cap.

---

## 6. Offline architecture

Offline is a **scheme feature**, not a side app. Own-app distribution makes the official offline SDK **mandatory**. Even if Stage B ships the Eurosystem app first, the PSP back-end must still run the distribution component, because funding, defunding, and clearing are PSP duties.

```mermaid
flowchart TB
  subgraph device [User or merchant device]
    APP[Official app or official SDK]
    OSDK[Offline SDK — mandatory for own-app]
    SE[ECB SE applet]
    NFC[NFC controller]
  end
  subgraph psp [PSP offline-distribution context]
    DIST[Distribution component]
    CLEAR[Clear-balance worker]
    RECON[Online reconciliation]
  end
  subgraph euro [Eurosystem]
    OLOT[DESP offline lot — G+D]
    LED[Core ledger issuance]
  end

  APP --> OSDK
  OSDK --> SE
  SE <--> NFC
  NFC -.->|proximity P2P / P2B| PEER[Counterparty device]
  DIST --> OLOT
  DIST --> SE
  DIST --> LED
  CLEAR --> DIST
  RECON --> LED
  RECON --> DIST
```

### 6.1 Duties we must implement

| Duty | Where | Notes |
|---|---|---|
| Personalise / bind SE applet | `OfflinePort` + official SDK | We do not write the applet |
| Fund offline from online holding | Distribution component | Ledger debit ↔ SE credit; atomic saga |
| Defund offline back to online | Distribution component | Reverse saga; fail closed if SE cannot prove balance |
| Proximity pay | Devices only | NFC; no PSP, no ledger, no DESP in the path |
| Make reasonable efforts to clear offline balances | Clear-balance worker | Prompt user when online; escalate stale devices |
| Enforce Commission offline limits | Holding-cap engine + distribution | Limits unpublished; config-driven |
| AML view | Fund/defund metadata only | Do not attempt to reconstruct offline tx graphs |

### 6.2 Design constraints

- **No “offline ledger” in our cloud.** Inventing a PSP-side offline double-entry book that claims to see P2P hops would violate the privacy model and would be wrong.
- **Last-known-balance is a hint**, not truth. Truth is the SE, then the ledger after defund.
- **Lost / broken device** is an operations playbook plus scheme liability (still a draft placeholder). Do not code a “restore offline cash from backup seed” feature. That is not how an SE applet works.
- **Merchant SoftPOS offline** is an acquiring problem (see [03-merchant-acquiring](03-merchant-acquiring.md)): the merchant device must also host the official stack. We do not ship a home-grown NFC protocol.
- **Certification** covers applet provisioning, SDK version pinning, and the distribution component. That is why offline is not a 90-day build target.

---

## 7. Security, certification, environments

### 7.1 Why we cannot certify against a frozen draft

Rulebook v0.91 is a consultation / interim draft. Several adherence items (liability regime, exemption process, some timelines) remain placeholders. DESP framework agreements are modular and contingent on later Governing Council decisions and the final statute. **Certification evidence produced against v0.91 is not reusable as go-live evidence.** We still build the *machine* that will produce evidence.

Participants will have to:

- adhere at all times, including when outsourcing (this is why DEaaS tenants cannot get a raw DESP socket)
- certify **front-end, back-end, and end-to-end** solutions
- complete self-assessments
- file an **annual compliance attestation**
- accept remediation, fines, suspension, or termination for non-adherence

### 7.2 Security baseline (build now)

| Control | Implementation |
|---|---|
| mTLS + OAuth2 (or successor) at every external port | Gateway + adapter middleware |
| Separate keys for KYC vault vs operational DB vs audit | KMS; no shared data-class keys |
| Dual-control for pseudonym export, limit changes, tenant DESP entitlements | Compliance OS |
| Idempotency and exactly-once *effects* on money movements | LedgerPort + workflow runner |
| SBOM, signed artefacts, reproducible builds | CI, from PR-00 |
| Secret-free fixtures in git | Mocks only |
| Threat model: impersonation, cap bypass, waterfall drain, offline overfund, tenant cross-talk, DESP credential theft | Living document under `docs/` once scaffolding lands — not a second architecture file in this PR |
| No DLT keys, no coin-type backups, no seed phrases | Product constraint |

### 7.3 Environments

```mermaid
flowchart LR
  L[local + mock DESP] --> I[integration / recorded fixtures]
  I --> S[Eurosystem sandbox — when offered]
  S --> C[pre-prod / certification]
  C --> P[production]
```

| Environment | DESP / ledger | Certification? | When |
|---|---|---|---|
| `local` | Mocks | No | Day one |
| `integration` | Recorded fixtures from published drafts, refreshed deliberately | No — contract tests only | Day one |
| `sandbox` | Official, if/when provided after Regulation / scheme onboarding | No | Blocked on Eurosystem |
| `cert` | Official certification rails | Yes — front, back, E2E | Blocked on final rulebook + functionality roll-out plan |
| `prod` | Live DESP first-ranked + ledger | Must stay certified | Blocked on issuance decision |

**Rule:** a draft-spec bump updates `integration` fixtures. It never “promotes” a build to `cert`.

### 7.4 Outsourcing and DEaaS

If Stage D happens, client PSPs remain **fully responsible** under payment, data-protection, and AML law, and must adhere when outsourcing. Our DEaaS contracts and technical controls have to make that true: we are a processor / technical acquirer of their traffic, not their MLRO, and not a hidden second scheme participant.

---

## 8. Suggested monorepo layout

The repo is empty. Layout is chosen so all four offerings can share adapters and compliance without becoming a monolith. Language recommendation: **TypeScript (Node 22) for control-plane services and adapters**, **PostgreSQL**, **pnpm + Turborepo**. Native apps are **not** started in the first 90 days; if Stage B+ chooses own-app, they live under `apps/` and only talk to `AppSdkPort`.

```text
digital-euro-wallet/
├── docs/
│   ├── 01-licence-and-regulatory-path.md
│   ├── 02-wallet-service-plan.md
│   ├── 03-merchant-acquiring.md
│   ├── 04-conditional-payments.md
│   ├── 05-deaas.md
│   └── 06-architecture-and-roadmap.md          ← this file
├── apps/
│   ├── ux-prototypes/                          # min-UX click-throughs only
│   ├── ops-console/                            # MLRO / scheme ops (later)
│   ├── merchant-softpos/                       # later; wraps official stack
│   └── own-app-{android,ios}/                  # later; official SDK + offline SDK
├── services/
│   ├── wallet-api/
│   ├── acquiring-api/
│   ├── vas-api/
│   ├── deaas-gateway/                          # Stage D; stub only until then
│   ├── compliance-os/
│   ├── holding-cap/
│   ├── offline-distribution/
│   └── workflow-runner/
├── packages/
│   ├── contracts/                              # OpenAPI, events, JSON Schema
│   ├── domain-kernel/                          # Amount, ids, Channel, errors
│   ├── desp-client/                            # ports + mocks + (later) live
│   │   ├── alias/
│   │   ├── risk/
│   │   ├── app-sdk/
│   │   ├── offline/
│   │   └── sepi/
│   ├── ledger-client/                          # LedgerPort + LiquidityPort
│   ├── linked-account-client/
│   ├── identity/                               # pseudonym map
│   ├── config-limits/                          # unknown|amount policy objects
│   └── testkit/                                # fixtures, pact-like helpers
├── infra/
│   ├── terraform/
│   ├── k8s/
│   └── environments/{local,integration,sandbox,cert,prod}/
├── tests/
│   ├── contract/                               # adapter fixtures
│   ├── journeys/                               # min-UX + scheme journeys
│   └── certification/                          # empty harness until rails exist
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
└── README.md
```

### 8.1 Dependency direction (enforced in CI)

```text
apps → services → packages/identity|config-limits|contracts
services ↛ other services' internals   (only contracts / events)
services → packages/desp-client|ledger-client   (ports only)
packages/desp-client live/*  ↛  services
deaas-gateway → wallet-api/acquiring-api/vas-api via published APIs only
```

`deaas-gateway` is a tenant façade. It is forbidden from importing `desp-client` live adapters directly. That is the technical expression of “no raw DESP socket for tenants”.

### 8.2 What each offering uses

| Offering | Services | Shared packages |
|---|---|---|
| Wallet | `wallet-api`, `holding-cap`, `offline-distribution`, `compliance-os` | contracts, desp-client, ledger-client, identity |
| Acquiring | `acquiring-api`, `compliance-os` | contracts, desp-client (SEPI, risk), identity |
| VAS | `vas-api`, `wallet-api`, `acquiring-api` | contracts, domain-kernel |
| DEaaS | `deaas-gateway` | contracts + the published APIs of the three above |

---

## 9. Roadmap 2026–2029

Official spine (external, not ours to accelerate):

| External phase | When | Meaning for us |
|---|---|---|
| Preparation closed | Nov 2023 – Oct 2025 | Done |
| Technical-readiness phase | After 29–30 Oct 2025 GC | DESP lots awarded; modular, contingent build |
| Regulation | Working assumption 2026; still incomplete as of July 2026 | **Hard gate** for issuance and for treating the rulebook as binding |
| Draft rulebook | v0.91 on 2 July 2026 | Watch only; not an implementation spec |
| Functionality roll-out plan | **Not finalised** | Hard gate for sequencing scheme features |
| Closed pilot | Mid / H2 2027, 12 months, 36 PSPs | We are **not** in it; we study public artefacts only |
| Eurosystem readiness / possible first issuance | During 2029 | First moment a legal-tender wallet can exist |

Our phases sit **beside** that spine. They do not assume we can pull issuance forward.

```mermaid
gantt
    title Company phases vs official gates
    dateFormat  YYYY-MM
    axisFormat  %Y-%m

    section Official
    Regulation unknown           :milestone, m1, 2026-12, 0d
    Closed pilot (not us)        :crit, 2027-07, 2028-07
    Possible issuance            :milestone, m2, 2029-06, 0d

    section Company
    A Licence + adapters         :a, 2026-08, 2027-06
    B Dual-role scheme build     :b, 2027-01, 2029-03
    C Issuance + first VAS       :c, 2029-01, 2029-12
    D Optional DEaaS             :d, 2029-07, 2029-12
```

Dates for A–D are planning envelopes, not commitments. B cannot enter `cert` before the Regulation and a usable official sandbox. C cannot take end-user funds before issuance. D cannot start before our own production attestation.

### 9.1 Phase A — Licence and adapters (now → Regulation)

**Intent:** become the kind of firm that *may* adhere, without implementing the draft as if it were law.

| Workstream | Outcome | Sister doc |
|---|---|---|
| ASPSP licence path (PI or EMI, account-servicing) | Application complete or materially advanced; safeguarding and governance designed | 01 |
| Dedicated-cash-account access plan | Direct vs indirect choice documented; no code dependency on the choice | 01 |
| Compliance OS | KYC/KYB, TM design, record-keeping, outsourcing register | 01, 02 |
| Adapter ports + mocks | All six foreign ports compile, tested on fixtures | this file |
| Holding-cap engine | Configurable, fail-closed if limit unknown in `enforce` | 02 |
| UX prototypes | Public min-UX journeys only | 02 |
| Acquiring thesis | SoftPOS make/buy, MSC model under a *future* cap | 03 |
| VAS thesis | Reservation-of-funds product sketch, no Eurosystem programming | 04 |
| DEaaS thesis | Explicitly parked; tenancy model sketched so we do not paint into a corner | 05 |

**Exit criteria**

- Licence application filed or a dated decision to acquire an existing ASPSP.
- Architecture CI enforces package direction and adapter law.
- Compliance OS can open a KYC case and emit an attestation-shaped evidence envelope (against current AML law, not against the draft scheme).
- Journey prototypes reviewable next to Annex B1.
- Written decision: **Eurosystem app first**, own-app later (the default).

**Blocked on Regulation / rulebook / DESP:** live integration, certification, scheme participation agreement, official limit values, pilot interfaces.

### 9.2 Phase B — Dual-role scheme build (Regulation adopted → issuance window)

**Intent:** become a certifiable distributing + acquiring participant. Default consumer channel is the **Eurosystem app**. Own-app is a gated add-on.

| Workstream | Outcome |
|---|---|
| Rulebook adherence programme | Living mapping of PAR.* duties to services; annual attestation rehearsal |
| Live adapters against official sandbox | Generated clients isolated in `desp-client` / `ledger-client` |
| Wallet back-end | Access, liquidity, transaction management, P2P, payer P2B |
| Acquiring back-end | Merchant onboarding, SoftPOS NFC, e/m-commerce |
| Offline distribution | Fund/defund + clear-balance against G+D component |
| Linked account | Waterfall / reverse waterfall in sandbox |
| Front-end | Eurosystem app integration first; own-app only if product insists **and** offline SDK is in scope |
| Certification harness | Front / back / E2E evidence pack against the **then-current** official rails |

**Exit criteria**

- Sandbox end-to-end: onboard, fund, P2P, SoftPOS, e-com, waterfall, offline fund/defund.
- Self-assessment drafts complete for both roles.
- MSC and consumer-zero pricing implemented as policy, not as a slide.
- Functionality roll-out plan (once published) mapped to a release train. Until it exists, we do not invent our own “v1 scheme scope” and call it official.

**Blocked on:** adopted Regulation; production-intent DESP APIs; unpublished limits; the missing functionality roll-out plan; NCB participation agreement; certification rails.

### 9.3 Phase C — Issuance and VAS (readiness / possible 2029)

**Intent:** operate. Charge merchants. Sell the first conditional-payment product on **reservation of funds**.

| Workstream | Outcome |
|---|---|
| Production go-live | Dual-role, certified, attested |
| Basic consumer services | Free |
| Acquiring | Capped MSC; support load |
| VAS v1 | Conditional payments for one vertical (e.g. pay-on-delivery or mobility hold) |
| Offline in production | Clear-balance ops staffed |

**Exit criteria**

- Live legal-tender payments in at least one national market we are passporting or licensed in.
- No basic-use consumer fee.
- One paid VAS with its own terms, built only on PSP-side reservation, never on programmable money.
- Annual attestation filed.

**Blocked on:** Governing Council issuance decision; final limits; production DESP capacity.

### 9.4 Phase D — Optional DEaaS (after our own production is boring)

**Intent:** sell the certified stack to smaller PSPs as technical outsourcing (integration, processing, POS, front-end, indirect DESP access).

**Exit criteria:** first client PSP live on `deaas-gateway` without a second DESP credential owned by us on their behalf in a way that breaks adherence; outsourcing register complete; their MLRO still theirs.

**Do not pull DEaaS earlier** to “find revenue while we wait”. Acquiring is the revenue path that does not require giving other firms our scheme seat.

### 9.5 Gate table (keep this on the wall)

| Item | State (2026-08) | Blocks |
|---|---|---|
| Digital euro Regulation | Not adopted | Issuance, binding scheme duties, fee-cap finality, legal tender |
| Holding cap number | Unpublished (€3,000 hypothetical only) | Enforce-mode cap, product copy that quotes a number |
| Offline AML limits | Commission implementing act unpublished | Offline fund/defund enforcement |
| Rulebook | Draft v0.91, not for implementation | Certification, liability, some timelines |
| Functionality roll-out plan | Not finalised | Scheme feature sequencing |
| DESP production APIs | Lots awarded; build contingent | Live adapters, sandbox, cert, prod |
| 2027 pilot | Closed 36-PSP cohort | Nothing we should be waiting to “join” |
| Own-app + offline SDK | Official components not ours to schedule | Own-app go-live |
| Dedicated cash account | Access rules in draft | LiquidityPort live |

---

## 10. First 90 days (not blocked)

Work that does **not** require the Regulation, a final rulebook, DESP credentials, or a holding-cap number. This is the only work authorised before Phase A exit.

### Days 0–30 — Legal spine and repo physics

- Instruct payments counsel on PI vs EMI vs acquiring-an-ASPSP (see [01](01-licence-and-regulatory-path.md)). Open the safeguarding, governance, and programme-of-operations drafts.
- Decide default channel: **Eurosystem app first**. Write that decision down in the licence file, not only here.
- Land scaffolding PRs 00–05 in §12 (toolchain, contracts, adapter ports, mocks, CI direction rules).
- Stand up `config-limits` with `unknown` as a first-class value.
- Start the outsourcing register and processing-activity register (GDPR + future scheme adherence).
- Rulebook / Regulation watch: one owner, change-log in `docs/` only when a **new official text** ships. No “implementation” of rumour.

### Days 31–60 — Compliance OS and UX truth

- KYC/KYB vendor shortlist (video-ident, PEP/sanctions). Sign nothing that assumes we already issue digital euro.
- `compliance-os` vertical slice: open case → collect artefacts → decision → evidence envelope.
- Identity context: `PartyId` issuance + empty `SchemePseudonym` slot (do not mint fake Eurosystem IDs that could leak to a future live adapter).
- `apps/ux-prototypes`: onboarding, fund, P2P, in-shop, e-com, offline-proximity, waterfall — labelled **prototype against published min UX**, not a product.
- Holding-cap engine in `shadow` mode with property tests.
- Acquiring: merchant data model + MSC invoice model with a **configurable cap**. No SoftPOS hardware R&D.

### Days 61–90 — Journeys on mocks, and a hard stop

- Wallet-api + acquiring-api happy paths on **mock DESP / mock ledger** for the four prioritised use cases (P2P send, P2P receive, SoftPOS, e/m-commerce). Dual-role in-process. No live network.
- Offline-distribution **saga sketches** (fund, defund, clear) on mocks. No applet, no NFC.
- VAS: reservation-of-funds state machine on internal balances (mocks). No merchant sales.
- DEaaS: tenant table and “no direct DESP import” lint rule only.
- Table-top: annual attestation rehearsal with empty scheme annexes, to see what evidence we still lack.
- **Hard stop:** no generated production client from v0.91, no app-store build, no “beta digital euro” branding, no attempt to contact DESP first-ranked vendors as if we were the Eurosystem.

### 90-day exit checklist

- [ ] Licence path has a named counsel, entity, and target authorisation.
- [ ] Monorepo builds; adapter law enforced in CI.
- [ ] Min-UX prototypes reviewable.
- [ ] Compliance OS records a real (staff) KYC case in a non-prod vault.
- [ ] Cap engine refuses `enforce` when limits are `unknown`.
- [ ] Written list of foreign contracts still mocked (§4.2).
- [ ] Explicit non-goals reconfirmed: no DLT, no ECB accounts, no pilot bid, no DEaaS sale, no own-app build.

---

## 11. Decisions, open questions, risks

### 11.1 Decisions (this document)

| ID | Decision | Rationale |
|---|---|---|
| D1 | One company, dual-role ASPSP target | Scheme seat + MSC; covers all four use cases |
| D2 | DEaaS and paid VAS are later layers, not the opening product | DEaaS needs a certified stack; VAS needs reservation primitives |
| D3 | Eurosystem app first; own-app is opt-in later | Own-app forces offline SDK + heavier certification |
| D4 | Ports-and-adapters around all DESP + ledger + SEPI + linked account | Draft APIs are not implementable as frozen |
| D5 | Split KYC vault vs pseudonym map vs operational DB | Eurosystem must not identify; we must |
| D6 | Limits are configuration; `unknown` is a valid state; `enforce` fails closed | No official numbers |
| D7 | No DLT, no ECB retail accounts, no programmable money | Official design |
| D8 | Basic consumer use is priced at zero in every environment, including mocks | Avoid “we will just charge for the wallet” drift |
| D9 | TypeScript monorepo as in §8 | Fast adapter iteration; native apps deferred |
| D10 | We do not join or shadow-join the 2027 closed pilot | Cohort is selected; unpaid; interfaces may change |
| D11 | `deaas-gateway` must not import live DESP adapters | Outsourcing / adherence |
| D12 | Certification harness exists empty until official rails exist | Cannot certify a draft |

### 11.2 Open questions (owned by sister docs or counsel)

| ID | Question | Blocks | Owner |
|---|---|---|---|
| Q1 | Home NCA, and whether to apply vs acquire an existing ASPSP? (Licence **type** default is EMI — see [00](00-decisions.md).) | Licence clock | 01 |
| Q2 | Direct or indirect dedicated-cash-account access? | LiquidityPort live | 01 |
| Q3 | Home-market launch vs multi-country passport day one? | Entity and AML operating model | 01 |
| Q4 | Confirm Eurosystem-app-first after product sees Annex B1 prototypes | Front-end certification scope | 02 |
| Q5 | SoftPOS: wrap official stack vs commercial SoftPOS vendor (still scheme-certified)? | Acquiring capex | 03 |
| Q6 | First VAS vertical once reservation exists? | Phase C scope | 04 |
| Q7 | DEaaS as same entity or ring-fenced TSP? | Phase D legal | 05, 01 |
| Q8 | Linked-account strategy: we are the ASPSP of the fiat account, or we PIS/AIS into a third-party bank? | Waterfall reliability | 01, 02 |
| Q9 | What does “reasonable efforts to clear offline balances” mean in the final rulebook? | Ops staffing | 02 |
| Q10 | Final consumer holding cap and Commission offline limits | Enforce mode, UX copy | External |
| Q11 | Functionality roll-out plan contents | Phase B release train | External |
| Q12 | Liability / dispute placeholders in the draft | Scheme ops, capital | External + 01 |

### 11.3 Risks

| Risk | Severity | Mitigation |
|---|---|---|
| Regulation slips past 2026; 2029 issuance slips | High | Phase A work remains valuable (licence, AML, adapters). Do not pre-spend certification. |
| We implement v0.91 and have to throw it away | High | Adapter law, fixture-only draft clients, D12 |
| Holding cap or fee-cap comes out hostile to the MSC plan | High | Configurable policy; do not underwrite the firm on a guessed MSC |
| Own-app temptation burns a year on NFC/SE | High | D3; offline distribution back-end only, no applet work in 90 days |
| DEaaS-first “revenue” becomes unlicensed DESP resale | High | D2, D11 |
| Privacy incident: ledger or DESP receives legal identity | Critical | Split stores; contract tests that fail if KYC fields appear on LedgerPort |
| Cap bypass via offline pocket | High | Fund/defund as the only cloud path; clear-balance worker; fail closed on unknown offline limits |
| Vendor concentration (single first-ranked DESP per lot) | Medium | Ports; second-ranked is a Eurosystem problem first, but our adapters must not assume one vendor forever |
| Certification pile-up in 2028–29 | High | Evidence envelope from day one; empty harness; no last-minute own-app |
| Building four products, finishing none | High | Dual-role MVP on mocks in 90 days; VAS/DEaaS stay stubs |
| Staff treat the beta/pilot digital euro as the product | Medium | D10; language in UX prototypes: “scheme journey prototype”, not “digital euro wallet beta” |

---

## 12. PR / implementation plan (repo scaffolding)

Engineers start **after** this design lands. PRs are ordered; each must stay green alone. No PR in this list talks to a real DESP.

| PR | Title | Components | Depends on |
|---|---|---|---|
| **00** | `chore: bootstrap pnpm workspace, Turborepo, CI, licence headers` | Root `package.json`, `pnpm-workspace.yaml`, `turbo.json`, GitHub Actions (or equivalent), Node 22, ESLint, TypeScript project references, `CODEOWNERS` | — |
| **01** | `feat(contracts): domain kernel and CloudEvents skeletons` | `packages/domain-kernel`, `packages/contracts` (events in §4.1, `Amount`, ids, `Channel`, problem+json) | 00 |
| **02** | `feat(config): limit policy with unknown \| amount` | `packages/config-limits`, property tests | 01 |
| **03** | `feat(desp): ports and mocks for five DESP lots` | `packages/desp-client/{alias,risk,app-sdk,offline,sepi}` — interfaces + mock + recorded-fixture loader; **no** generated live client | 01 |
| **04** | `feat(ledger): LedgerPort, LiquidityPort, LinkedAccountPort mocks` | `packages/ledger-client`, `packages/linked-account-client` | 01 |
| **05** | `ci: enforce adapter law and package direction` | dependency-cruiser (or skott) rules from §8.1; fail if services import a live `*` client; fail if `deaas-gateway` imports `desp-client` internals | 03, 04 |
| **06** | `feat(identity): PartyId and empty pseudonym map` | `packages/identity`, vault interface, **no** synthetic Eurosystem IDs | 01 |
| **07** | `feat(compliance-os): KYC case vertical slice + evidence envelope` | `services/compliance-os`, separate schema for KYC vault | 06 |
| **08** | `feat(holding-cap): shadow and fail-closed enforce` | `services/holding-cap` | 02, 04 |
| **09** | `feat(wallet-api): onboarding and funding against mocks` | `services/wallet-api` | 03, 04, 06, 07, 08 |
| **10** | `feat(offline-distribution): fund/defund/clear sagas on mocks` | `services/offline-distribution`, `services/workflow-runner` | 03, 04, 08, 09 |
| **11** | `feat(acquiring-api): merchant + SoftPOS/e-com happy paths on mocks` | `services/acquiring-api` | 03, 07 |
| **12** | `feat(vas-api): reservation-of-funds state machine (stub product)` | `services/vas-api` | 09, 11 |
| **13** | `feat(deaas-gateway): tenant table and metering stub` | `services/deaas-gateway` — façade only | 05, 09, 11, 12 |
| **14** | `feat(ux): min-UX prototypes for seven published journeys` | `apps/ux-prototypes` (static or Next.js), copy that does not claim issuance | 01 |
| **15** | `test(journeys): dual-role in-process four use cases` | `tests/journeys` using `packages/testkit` | 09, 10, 11 |
| **16** | `chore(infra): local compose + environment folders` | `infra/environments/local`, `integration`; empty `sandbox`, `cert`, `prod` | 00 |
| **17** | `docs: README points at docs/01–06 and non-goals` | Root README only — do not fork this architecture into a second essay | 00 |

**Explicitly out of the first PR train**

- Generated OpenAPI clients from rulebook v0.91 checked in as “the” SDK
- Android / iOS apps
- Feedzai / G+D / Almaviva vendor SDKs
- Terraform for production
- Anything named `pilot`, `beta-digital-euro`, or `token`

After PR 17 the repo is a **licence-ready adapter platform** with dual-role journeys on mocks. That is the correct amount of software to have before the Regulation exists.

---

## 13. How to read this with the sister documents

| If you are deciding… | Read first | Then |
|---|---|---|
| Entity, NCA, PI vs EMI, DCA access, AML programme | 01 | §1, §7, §9.1, §10 of this file |
| Consumer journeys, app vs SDK, offline duties | 02 | §3 Wallet, §5, §6 |
| SoftPOS, e-com, MSC | 03 | §3 Acquiring, D1, D8 |
| Reservation, pay-on-delivery, loyalty | 04 | §3 VAS, D7 |
| Selling the stack to other PSPs | 05 | D2, D11, Phase D |
| What to build this quarter | this file §10–§12 | Stop when the 90-day hard stop says stop |

The company is a **licensed dual-role intermediary** on a two-tier centralised ledger. The platform is the adapters, the compliance OS, and the holding-cap engine that make that role real. Everything else is a channel or a later product. Do not invert that order.
