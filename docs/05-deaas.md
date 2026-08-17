# Digital Euro as a Service (DEaaS)

> **Draft.** Planning document. Not legal advice. Not an implementation spec.

Technical outsourcing plan for smaller PSPs making a make-or-buy decision.

**Status.** Planning document. The digital euro is not issued. The Digital Euro Regulation is not adopted. Scheme Rulebook v0.91 (2 July 2026) is non-binding and must not be treated as an implementation specification. This offering is not DLT and does not settle on a blockchain.

**Sister documents.** Licence path (`01`), own-brand wallet (`02`), merchant acquiring (`03`), conditional payments (`04`), and the umbrella architecture/roadmap (`06`). This file covers only the DEaaS product sold to other PSPs.

**Company default:** [00-decisions](00-decisions.md) — this venture is a **licensed dual-role EMI first**. DEaaS is Phase D after our own stack is certified. The “lead with unlicensed TSP” posture in §6 is the playbook only if the venture refuses a licence.

---

## Hard constraints

| Constraint | Implication for this offering |
|---|---|
| A non-PSP may enter as a technical service provider (TSP) with **no direct Eurosystem contract** | We can sell integration, processing, POS, front-end and indirect DESP access without being a scheme participant |
| Scheme participants remain **fully responsible** even when they outsource | Contracts, controls and evidence packs must keep the client PSP scheme-accountable. Outsourcing never transfers scheme liability to the TSP |
| The five DESP platform lots are **already awarded** | DEaaS is the integration and operations layer **around** those lots, not a bid to replace them |
| Target buyers are smaller PSPs making a **make-or-buy** decision | Price, tenancy and two-tier access must beat an in-house build |
| Not DLT. Regulation not adopted. Rulebook v0.91 non-binding | Build against published interfaces as they harden; do not freeze a draft; do not invent a ledger |

**Awarded DESP lots (do not re-implement).** Service requests go first to the first-ranked provider.

| DESP component | First-ranked | Second-ranked (contingency) |
|---|---|---|
| Alias lookup | Sapient GmbH & Tremend Software Consulting | equensWorldline |
| Risk and fraud management | Feedzai | Capgemini Deutschland |
| App and SDK | Almaviva & Fabrick | Sapient & Tremend |
| Offline solution | Giesecke+Devrient | equensWorldline |
| Secure exchange of payment information | Senacor FCS | equensWorldline |

Core settlement and issuance sit inside the Eurosystem (centralised multi-region ledger). Six NCBs were selected for those core components. DEaaS never issues digital euro, never opens an ECB retail account, and never operates that ledger.

---

## 1. Product definition and who can sell it

### What DEaaS is

DEaaS is a **B2B technical service**. A supervised account-servicing PSP (the client) remains the scheme participant and the customer-facing payment-service provider. We supply the stack they would otherwise have to build: DESP connectivity, payment processing, POS/SoftPOS, a wallet front-end or Eurosystem-SDK wrap, certification evidence, and — where the client cannot or will not connect to DESP themselves — two-tier (indirect) DESP access via a licensed intermediary.

The ECB’s October 2025 *Fit of the digital euro in the payment ecosystem* report treats this exact make-or-buy market as necessary to mutualise investment for smaller PSPs, on a **pay-as-you-go** basis, including DESP access “via an intermediary” in the same spirit as indirect TARGET access. The draft rulebook allows intermediaries to engage third-party entities while remaining fully liable; those third parties **are not scheme participants**.

The 2027 closed industry pilot already uses this model: a TSP may develop, integrate, operate or provide payment services; may send and receive **pseudonymised** DESP data on behalf of a PSP; and has **no** contractual relationship with the ECB or Eurosystem. The PSP remains the formal participant.

DEaaS is therefore:

- a **processor / integrator / software vendor** product, not a retail wallet;
- sold to licensed PSPs and designated public bodies, not to consumers;
- compatible with the Eurosystem app **or** the client’s own app (own-app path makes the offline SDK mandatory and the front end must meet minimum UX);
- an operations layer around awarded DESP components, not a competing DESP.

### What DEaaS is not

| Not this | Why |
|---|---|
| A licensed digital-euro wallet of our own | That is the `02` offering. Selling DEaaS does not require us to be the distributing PSP |
| A DESP lot or Eurosystem contractor | Those five lots are awarded. We consume their interfaces |
| A transfer of scheme, AML or DORA accountability | The client PSP stays the obliged entity |
| A DLT / token / crypto rail | Settlement is on the Eurosystem’s centralised ledger over a PSD2-style synchronous REST interface |
| A bid to join the 2027 closed pilot | That cohort is selected. We sell to PSPs that must be ready for scheme adherence after the Regulation |

### Who can sell it

Two legal forms can sell overlapping catalogues. They are not interchangeable.

| | Unlicensed TSP (this plan’s default) | Licensed PSP selling DEaaS |
|---|---|---|
| Authorisation | No PI / EMI / credit-institution licence required to sell **technical** services | Must already be an authorised account-servicing PSP under PSD2 and keep that authorisation |
| Eurosystem contract | **None.** Client PSP holds the scheme / NCB relationship | Client or the selling PSP is the scheme participant |
| What it may supply | Integration, processing, POS/SoftPOS, front-end/SDK wrap, KYC/AML **tooling**, certification support, DESP messaging **on behalf of** the client | All of the TSP catalogue, **plus** it can be the two-tier sponsor that holds the DESP dedicated cash account (DCA) and on-boards smaller PSPs behind it |
| What it may not do | Hold end-user digital-euro balances, perform regulated KYC/AML as the obliged entity, be a scheme participant, open a DESP DCA in its own name | Present the TSP layer as if scheme liability had moved |
| Regulatory perimeter | EBA outsourcing guidelines (as applied by the client), DORA ICT-third-party rules, GDPR processor, NIS2 where applicable, contractual scheme-flow-down | Same, plus its own scheme adherence, PSD2/PSR, AMLR and DCA duties |
| Commercial role | “We run your digital-euro stack” | “We sponsor your DESP access and/or process for you” |

**Decision.** Enter first as an **unlicensed TSP**. Do not apply for a PI/EMI licence in order to sell DEaaS. Add a licensed **sponsor PSP** (partner or later own entity) only if we sell Mode B two-tier access (section 3). The TSP entity never claims to be a digital-euro intermediary.

### Two delivery modes

```
Mode A — TSP agent (default)
  End user ↔ Client PSP (scheme participant, KYC/AML, T&Cs, branding)
                    ↕
              DEaaS TSP (this product)
                    ↕  (on the client’s DESP credentials)
              DESP + Eurosystem ledger

Mode B — two-tier / sponsored access
  End user ↔ Client PSP (still the scheme-accountable distributor)
                    ↕
              DEaaS TSP
                    ↕
         Sponsor PSP (scheme participant, holds DESP DCA)
                    ↕
              DESP + Eurosystem ledger
```

In both modes the **client PSP** remains fully responsible to the scheme, to its supervisor, and to its end users. Mode B does not move that liability to the sponsor or to us; it only mutualises connectivity and DCA operations. The sponsor’s own scheme duties are additional, not a substitute.

---

## 2. Buyer personas

The addressable buyer is a supervised account-servicing PSP — or a designated public body such as a post office — that must distribute or acquire digital euro and cannot justify a full in-house build. Large banking groups with shared IT factories are not the primary target; they already mutualise internally.

| Persona | Typical buyer | Pain | What they buy | What they keep in-house | Deal shape |
|---|---|---|---|---|---|
| **Small PI / EMI** | Licensed payment or e-money institution, often pan-EU passport, thin IT, no card-processor heritage | Cannot staff DESP, offline SDK, certification and 24×7 ops for a free basic service | Full stack, Mode A or B; SoftPOS if they acquire; KYC tooling plugged into their existing CDD | Licence, customer contract, KYC decisioning, complaints, scheme attestation sign-off | Pay-as-you-go, multi-tenant, 6–12 month integration |
| **Regional / savings / cooperative bank** | Mid-tier credit institution, existing core banking and card processor, national brand | Must offer digital euro to keep the customer interface; IT budget is already committed; DORA concentration risk is a board topic | DESP gateway + processing + SDK wrap inside their banking app; optional dedicated tenancy; certification pack | Brand, app shell, KYC/AML, linked-account waterfall against their own current accounts, service desk | 24–36 month MSA, dedicated or isolated-tenant, processor-style volume fees |
| **Post-office-style public body** | Designated public intermediary (post, national savings network) used for cash-in / cash-out and inclusion | Must serve unbanked / cash-preferring users; branches and cash desks matter; procurement is public | Front-end + cash funding/defunding flows + branch/agent POS + high-assurance tenancy + audit pack | Public mandate, branch staff, cash handling, inclusion policy, scheme role | Public tender, dedicated EU-resident estate, long attestation trail |

### Shared buyer constraints

- Basic **consumer** digital-euro services are designed to be free. The buyer cannot recover DEaaS cost on a consumer interchange-like fee. They recover it from merchant acquiring (capped MSC, once the Regulation sets the model), from paid value-added services, or from avoided build cost.
- The buyer must **certify** front-end, back-end and end-to-end solutions, complete self-assessments, and file an annual compliance attestation. Non-adherence can bring remediation, fines, suspension or termination — of the **buyer**, not of us.
- The 2027 pilot is closed. These buyers are preparing for scheme adherence after the Regulation and for a possible first issuance during 2029.

### Qualification screen (do not sell if any fail)

1. Buyer is (or will be by go-live) an authorised account-servicing PSP, or a designated public body eligible under the eventual Regulation / rulebook.
2. Buyer accepts in writing that it remains fully scheme-liable and that we are a TSP, not a participant.
3. Buyer can appoint a named accountable executive for outsourcing, DORA ICT-third-party, and annual attestation.
4. Buyer has a path to a DESP DCA — own (Mode A) or via an agreed sponsor (Mode B).

---

## 3. Catalogue

Sell modules, not a monolith. Every module is optional except the DESP gateway (Mode A) or the two-tier access module (Mode B). The Eurosystem app is a valid front-end; we do not force a proprietary wallet UI.

### 3.1 Module list

| ID | Module | What the client gets | What the client still owns | Depends on awarded DESP lot |
|---|---|---|---|---|
| **M1** | DESP integration | PSD2-style REST connector, mTLS, idempotency, retry, correlation IDs, sandbox and production routing, alias/DEAN operations, balance and history queries, payment initiation and status | Scheme participation, DESP onboarding identity (Mode A), business approvals | All five lots, via published PSP interfaces — we do not call the lot vendors as if we were the Eurosystem |
| **M2** | Processing | Orchestration of online P2P, P2B, B2P refunds, waterfall / reverse waterfall against the linked account, holding-cap enforcement hooks, offline funding/defunding via the distribution component | Linked commercial-bank-money account, holding-limit policy once set, end-user T&Cs | Settlement/issuance (Eurosystem); fraud signals from Feedzai’s central mechanism as exposed to PSPs |
| **M3** | POS / SoftPOS | SoftPOS app on COTS Android (NFC, **CPACE**), optional Android dedicated POS, existing-protocol adapters (e.g. ZVT/Nexo) to the client acquirer host, merchant onboarding APIs | Acquiring licence / scheme acquiring role, merchant contract, MSC pricing, PCI/acceptance policy | Not a Eurosystem SoftPOS kit — none will be provided. SEPI (Senacor) for secure payment-information exchange |
| **M4** | Wallet front-end / SDK wrap | Embed of the Eurosystem Android/iOS SDK; reference UI that meets **minimum UX**; branding kit so the client’s colours, name and support channels show; Eurosystem-app handover where the client does not ship its own app | Brand, customer communications, app-store listing if own-app, choice of Eurosystem app vs own app | App/SDK lot (Almaviva/Fabrick). Offline SDK is **mandatory** on the own-app path |
| **M5** | Offline distribution wrap | Hosted **distribution component** (funding/defunding bridge to the Eurosystem issuance component), SE applet lifecycle as specified, “reasonable efforts” clearance playbooks (notifications, defund channels, timeouts) | Offline AML limits (Commission implementing act, not yet set), device eligibility, end-user education | Offline lot (G+D applet and issuance). We do **not** write a competing secure-element applet |
| **M6** | KYC / AML tooling | Case management connectors, identity-vendor adapters, transaction-monitoring rules packs aligned to online = full CDD / offline = funding-defunding only, SAR/STR export, audit log | **The obliged-entity decision.** CDD outcome, SAR filing, risk appetite, MLRO | Feedzai central fraud is Eurosystem-side and pseudonymous. It does not replace the PSP’s AML |
| **M7** | Certification support | Evidence locker, control mapping to draft rulebook chapters, front/back/E2E test packs, self-assessment questionnaires, annual attestation dossier, scheme-change impact notes | Signature of the attestation, relationship with the NCB / scheme manager, any exemption request | All lots, as their interface changes land |
| **M8** | Two-tier DESP access | Indirect DESP and DCA access via a licensed sponsor PSP; per-client logical isolation; liquidity instructions; operational reporting as if the client had its own connection | Client remains a scheme participant (or the role the final rulebook requires for indirect access). Sponsor holds the DCA | Same as M1, plus a sponsor that is itself a participant |

### 3.2 Bundles

| Bundle | Modules | Aimed at | Comment |
|---|---|---|---|
| **Connect** | M1 + M7 | Banks that will process in-house | Thinnest offer. We are the certified DESP adapter and the attestation factory |
| **Operate** | M1 + M2 + M4 + M5 + M7 | Distributing PI/EMI and regional banks | Default distributing stack. Front-end may be Eurosystem app (drop M4 UI, keep SDK obligations if own-app later) |
| **Accept** | M3 + M2 (acquiring flows) + M7 | Acquiring PI and bank acquirers | SoftPOS + e/m-commerce acceptance. Complements, does not replace, `03` if we also acquire in our own name |
| **Include** | Operate + M3 cash-desk profile + M6 + dedicated tenancy | Post-office-style public body | Cash fund/defund, branch SoftPOS, high-assurance isolation |
| **Sponsor** | M8 + Operate (shared) | Smallest PIs that cannot hold a DCA operationally | Requires a licensed sponsor. Sold only after Mode B legal review (section 8) |

### 3.3 Explicit non-catalogue

- Re-implementation of alias lookup, central fraud, official app/SDK, offline applet, or SEPI.
- End-user KYC **decisions**, SAR filing, or acting as MLRO.
- Holding end-user digital euro or operating a DESP DCA in the TSP’s name.
- Consumer pricing, consumer T&Cs, or scheme branding as if we were the intermediary.
- Programmable money, smart-contract escrow, or any DLT rail.
- A promise that certification of **our** software certifies the **client**. The client certifies the end-to-end solution that includes our software.

---

## 4. Operating model

### 4.1 Commercial: pay-as-you-go

Mutualising capex is the point of the product. Prefer usage over licence.

| Charge | Unit | Applies to | Notes |
|---|---|---|---|
| Platform subscription | € / client / month | All | Covers tenant, sandbox, security baseline, rulebook-watch |
| Environment | € / env / month | Sandbox (low), pre-prod, prod | Dedicated tenancy priced as its own env set |
| Active wallet | € / funded DEAN / month | M2, M4, M5 | Stops when the wallet is closed. No consumer pass-through |
| Processed payment | € / settled tx | M2 | Separate online vs offline rates. Refunds counted |
| Acceptance | € / acquired tx + optional terminal SaaS | M3 | Distinct from any MSC the **client** charges its merchant |
| Two-tier access | € / month + € / tx + liquidity ops | M8 | Includes sponsor pass-through at cost-plus |
| Certification pack | Fixed per scheme-cycle + T&M for deltas | M7 | Annual attestation included in subscription above a floor |
| Professional services | T&M or fixed integration | All | Mapping to core banking, AML vendor, app store |

No charge to **end users** originates here. If the client’s supervisor or the eventual Regulation treats any of these as relevant to the MSC cap or to “basic services”, we re-price rather than invent a consumer fee.

Working commercial guardrails (to be validated; not a price list):

- A 50k-wallet PI should see year-1 TCO (us + their staff) **well below** a four-person standing digital-euro team plus a one-off systems integrator.
- Regional-bank dedicated tenancy is priced as a **processor** contract, not a SaaS sticker, so it survives procurement comparison with their card processor.
- Public-body bids publish a rate card and a cap on change-request rates tied to rulebook versions.

### 4.2 SLAs (production, indicative)

| Service | Target | Remedy |
|---|---|---|
| DESP gateway availability (ex-DESP) | 99.9% monthly | Service credits; DESP itself is 24×7 by design |
| Payment orchestration p99 (our hop) | ≤ 150 ms added latency | Credits + RCA |
| SoftPOS authorisation path (our hop) | ≤ 300 ms added | Credits |
| Severity-1 incident response | 15 min, 24×7 | Escalation to named exec |
| Severity-1 restore | 4 h | Credits; customer comms pack within 30 min |
| Sandbox availability | 99.0% business hours | No credits; best effort |
| Scheme-change notice | 10 business days after we ingest a published delta | If we miss, client may freeze the related module fee |

**Carve-outs.** DESP, NCB, official SDK/applet, device OEM, mobile OS, and the client’s own core banking or AML vendor. Multi-party incidents follow the pilot pattern that will likely survive into the scheme: each contract governs its pair; the **PSP remains fully responsible to the NCB / scheme** regardless of subcontracting. We supply a joint RCA and a customer-facing timeline the PSP can reuse.

Support hours for the **PSP service desk** are the client’s. Our platform desk is 24×7 for Sev-1/2 on Operate / Accept / Include / Sponsor; business-hours for Connect. Minimum alignment: TARGET working days 09:00–17:00 CET/CEST, matching DESP Level-0.

### 4.3 Data residency and data roles

| Topic | Rule |
|---|---|
| Residency | Production and backups in the EU/EEA. Default regions: one primary and one alternate euro-area region. No transfers outside the EEA without an explicit client DPIA and a lawful-transfer mechanism |
| Roles | Client PSP is **controller** for end-user personal data. DEaaS is **processor**. Sponsor PSP (Mode B) is a separate controller or joint controller only for the data it must process to run the DCA — documented in a tripartite agreement |
| What we may see | Operational metadata, pseudonymous DESP identifiers (DEAN, aliases as presented to DESP), technical logs. We design **not** to hold civil identity by default. M6 may process identity data only inside a client-controlled tenancy or via the client’s KYC vendor |
| What DESP sees | Pseudonymous identifiers. The Eurosystem is specified not to identify individuals |
| Offline | Transaction details stay on devices. We see funding/defunding and clearance events, not the offline hop |
| Retention | Client-configurable, floored at the client’s PSD2/AMLR/national retention duties. We do not set a shorter period “for privacy” that would break the PSP’s legal retention |

### 4.4 Audit, DORA and EBA outsourcing

The client must be able to treat us as a critical or important ICT third-party (likely, given payment processing). We pre-build the file their supervisor will ask for.

| Artefact | Cadence | Who signs |
|---|---|---|
| Outsourcing / ICT-service agreement with audit, access, step-in, exit and subcontracting clauses | At contract | Both. Client’s legal / outsourcing officer |
| DORA register fields (function, locations, provider, substitutability, reintegration) | At onboarding + on change | We populate; client files |
| ISAE 3000 / SOC 2 type II or equivalent + ISO 27001 | Annual | Our auditor |
| Penetration test and threat-led (TIBER-style) scope for the shared platform | Annual; client-specific add-on for dedicated | Joint |
| Subprocessor list | Live | Us; client right to object for critical functions |
| Annual scheme-attestation evidence pack (M7) | Annual | We draft; **client accountable executive signs** |
| Exit pack (data, config, interface mocks, runbooks, 90-day assisted run-off) | On notice | Both |

Flow-down that every contract repeats, verbatim in substance:

1. We are not a digital-euro scheme participant.
2. The client remains fully liable to the scheme, its NCB, its supervisor and its end users.
3. Our breach is a **service** breach, not a transfer of PAR / adherence duties.
4. The client may audit, and may grant its supervisor and (if the final rulebook so requires) the scheme manager, access to relevant controls.
5. We implement scheme, security and UX changes the client is required to implement, on a published lag after the binding text exists.

### 4.5 How the PSP stays scheme-accountable

This is the product’s trust design, not a legal footnote.

| Scheme duty (draft v0.91 direction) | Stays with client PSP | What DEaaS supplies |
|---|---|---|
| Adherence at all times, including when outsourcing | Yes | Contractual flow-down, control mapping, change pipeline |
| Access, liquidity and transaction management | Yes (business rules, DCA funding in Mode A, customer service) | M1/M2/M8 execution |
| Minimum UX, branding | Yes (brand, complaints, language) | M4 reference UI and UX checklist |
| Dispute management | Yes | Case APIs, evidence export, timeline |
| Device / app / back-end / E2E certification | Yes (the certified entity is the participant’s solution) | M7 packs, test environments |
| Self-assessment and annual attestation | Yes (signature) | M7 dossier |
| KYC/AML/CFT | Yes (obliged entity) | M6 tooling only |
| Offline clearance “reasonable efforts” | Yes | M5 playbooks and jobs the client switches on |
| End-user T&Cs and fee policy | Yes | None. We never draft consumer T&Cs as if we were the PSP |

If a supervisor or the scheme manager asks “who is responsible?”, the only correct public answer is the **client PSP**. Our runbooks, status pages and sales material use that sentence.

---

## 5. Security, isolation, multi-tenant vs dedicated

### 5.1 Isolation model

Three tenancy grades. Same codebase, different blast-radius.

| Grade | Isolation | Who gets it | Notes |
|---|---|---|---|
| **Shared** | Logical: per-client keys, schemas, log streams, rate limits, fraud-rule namespaces | Small PI/EMI, Connect/Operate on pay-as-you-go | Default. Cheapest. DORA substitutability story is “re-home to dedicated or to another TSP” |
| **Isolated** | Separate cluster namespace / account inside the shared EU estate; dedicated encryption keys and HSM partition; no noisy-neighbour compute | Larger PIs, regional banks that will not accept shared data planes | Default upsell |
| **Dedicated** | Separate account/subscription, optional separate region pair, customer-managed keys, private connectivity (VPN or dedicated line, matching DESP options) | Regional banks with concentration concerns; public bodies | Priced as processor MSA |

Network path to DESP follows the published options: **VPN** (default, lower cost) or **dedicated line** (strict performance). In Mode A the DESP connection is in the **client’s** name. In Mode B it is in the **sponsor’s** name, with our platform as the technical operator.

### 5.2 Security baseline

- mTLS both to DESP and to the client; no shared long-lived static secrets in application config.
- Per-tenant HSM-backed keys. We cannot decrypt client data stores with a global key.
- Least-privilege break-glass; dual control for production changes that touch more than one tenant.
- Pseudonymous identifiers only on the DESP hop, consistent with Q30 of the pilot FAQ and with the Eurosystem’s “cannot identify individuals” design.
- No civil-identity data in M1–M5/M8. M6 is an optional, separately scoped processing activity.
- Offline: we never handle the G+D secure-element applet internals. Double-spend protection stays in the ECB-provided SE software.
- SoftPOS: CPACE for the NFC hop; PAN-like data is digital-euro payment information handled under SEPI rules, not a card PAN. PCI scope is assessed per client (SoftPOS on COTS is not automatically out of scope for whatever instrument the client also accepts).
- SDLC: SBOM, signed releases, client-selectable release trains (fast / scheme-aligned).
- DORA ICT incident reporting support: we detect, the **client** notifies its authority. We give them the report pack inside the statutory clock.

### 5.3 Multi-tenant vs dedicated — decision rule

| If the buyer… | Recommend |
|---|---|
| Has < ~100k expected wallets and no public-procurement constraint | Shared |
| Is a bank whose card processor is already “critical” and whose board will ask about concentration | Isolated, with a contractual right to split to Dedicated in 90 days |
| Is a designated public body, or processes cash-desk identity data on our estate | Dedicated, EU-resident, customer-managed keys |
| Wants Mode B two-tier | Isolated **or** Dedicated — never Shared with other Mode B clients on the same DCA mapping table without hardware-backed separation |

Concentration risk is a **client** DORA topic. We publish a live tenant-count and geography report so their register is honest. We will not take a market share that makes us unsustainable as a single point of failure without an executable reintegration plan (M7 exit pack + a second-source adapter interface).

---

## 6. Go-to-market vs building a licensed wallet

DEaaS and an own-brand licensed wallet (`02`) are different businesses that can share engineering. They should not be sold as the same product.

| | Sell DEaaS (this file) | Build our own licensed wallet (`02`) |
|---|---|---|
| Licence | Not required for the TSP | Required (CI / PI / EMI) and must be kept |
| Eurosystem relationship | None | Scheme participant; NCB agreement; DCA |
| Revenue | B2B, pay-as-you-go, from PSPs | No consumer fee on basic services; MSC and VAS only |
| Liability | Service liability to the PSP | Scheme + PSD2/PSR + AML + end-user liability |
| Time-to-revenue | Starts when the **client** is allowed to go live | Starts when **we** are allowed to go live |
| Competition | Card processors, core-banking vendors, bank-owned IT factories | Other distributing PSPs, Eurosystem app as fallback |
| Why a buyer chooses it | Avoids capex, scarce specialists, certification staff | They want the customer interface and any future VAS |

### Recommended company posture

1. **Lead with DEaaS.** It is the path a non-PSP can take immediately, it matches an official ECB make-or-buy gap, and it does not wait on our own licence.
2. **Do not** use DEaaS sales to imply we will become the client’s digital-euro issuer or take their scheme role.
3. **Share** M1–M5/M7 engineering with any future own-wallet, but keep data planes, keys, logs and legal entities separate the day an own-wallet exists. A supervisor will ask.
4. **Partner** for Mode B rather than licence a PSP solely to hold a DCA, until there is proven demand from buyers who fail the Mode A qualification screen.
5. **Do not** chase the closed 2027 pilot as a TSP-of-record for the 36. Offer sandbox-grade Connect/Operate to **non-selected** PSPs that still have to prepare, using only **public** specifications. Do not claim pilot privilege.

### Competitive set

| Competitor type | How we differ |
|---|---|
| National bank-owned IT factory | We are independent; portable across countries; no member-bank politics |
| Card processor adding a digital-euro adapter | We treat DESP + offline SDK + scheme attestation as the core, not a card sideline |
| Big-tech wallet / X-Pay | They are potential **front-ends** a PSP might also use. We refuse to be a front-end that dumps KYC/fraud cost on European PSPs while we skim the interface — the “same rights, same obligations” point in the Fit report |
| In-house build | We win on mutualised certification and rulebook-change labour, not on vanity UI |

### Sales motion

- Land: Connect (M1+M7) during rulebook hardening — low commitment, puts us inside the buyer’s outsourcing register.
- Expand: Operate once interfaces are stable enough for processing.
- Attach: Accept for clients that also acquire; Include for public bodies; Sponsor only with a named licensed partner.
- Channel: existing AML vendors, core-banking vendors, and national banking associations. Not app-store consumer marketing.

---

## 7. Workstreams, phased plan, module map

### 7.1 Workstreams (this offering only)

| ID | Workstream | Outcome |
|---|---|---|
| **W1 Product / legal** | TSP vs PSP perimeter, Mode A/B contracts, DORA/EBA pack, processor DPA, scheme flow-down language | Signable MSA + module order form |
| **W2 DESP adapter** | REST client, auth, idempotency, sandbox, contract tests against published OpenAPI-style specs as they appear | M1 |
| **W3 Processing** | Online journeys, waterfall hooks, refunds, reconciliation against client core | M2 |
| **W4 Front-end** | SDK wrap, minimum-UX reference, branding, Eurosystem-app handover | M4 |
| **W5 Offline** | Distribution-component hosting, SE lifecycle as specified, clearance jobs | M5 |
| **W6 Acceptance** | SoftPOS CPACE, e/m-commerce redirect/overlay, merchant APIs | M3 |
| **W7 Trust tooling** | KYC/AML adapters (no decisioning), evidence locker, attestation dossier | M6, M7 |
| **W8 Tenancy / security** | Shared / isolated / dedicated, EU residency, HSM, observability, exit pack | Platform |
| **W9 Two-tier** | Sponsor operating model, DCA mapping, legal review against the **binding** rulebook | M8 — not built on v0.91 alone |
| **W10 GTM** | Persona playbooks, TCO calculator, processor-style MSA, public-tender kit | Pipeline |

### 7.2 Phased plan

Phases are gated on **legislation and binding scheme text**, not on a frozen draft. Dates are working assumptions from the official timeline (Regulation expected 2026; closed pilot H2 2027 for 12 months; possible first issuance during 2029). Slip the Regulation, slip us.

| Phase | Window (working assumption) | Gate to enter | What we build | What we sell | What we refuse |
|---|---|---|---|---|---|
| **P0 Shape** | Now → Regulation adopted | None | W1 contracts, W8 landing-zone, adapter **stubs**, TCO model, buyer interviews | Nothing production. Thought-leadership and NDAs | Implementing Rulebook v0.91 “for real”; any DLT prototype presented as digital euro |
| **P1 Adapter** | Regulation adopted → first **binding** PSP interface package | Binding or officially “for implementation” specs; client data-residency decision | M1 against sandbox; M7 evidence model; shared tenancy | Connect to design partners (paid integration, no production SLA) | Production payments; Mode B |
| **P2 Operate beta** | Interface-stable → client certification window | Client is eligible to adhere; our ISAE/ISO baseline live | M2, M4, M5 on isolated tenancy; SoftPOS spike (M3) | Operate to 2–3 design partners in their pre-prod | Consumer marketing; “certified for the scheme” claims about the client |
| **P3 Production-ready** | Client certified → possible issuance | Client attestation signed **by the client**; DESP prod credentials in **their** (or sponsor’s) name | SLA desk, dedicated grade, M3 GA, M6 adapters | Operate / Accept / Include | Holding balances; signing their attestation |
| **P4 Two-tier** | After the binding rulebook defines indirect DESP/DCA access | Written scheme/NCB position that two-tier is permitted in the form we designed | M8 with one sponsor | Sponsor bundle | Selling M8 as if it removed the client’s scheme role |
| **P5 Scale** | Post-issuance | Incident history, substitutability drill passed | Multi-region active, second-source runbook | Rate-card GTM, public tenders | Exclusive lock-in that would fail a DORA concentration test |

The official functionality roll-out plan for scheme participants is **not yet final**. Our module flags follow whatever staggered use-case order the scheme publishes (P2P, POS, e-commerce, offline). We do not invent a private sequence.

### 7.3 Module map (this offering)

Logical components. Names are repo-facing; they are not DESP lot names.

```
                        ┌──────────────────────────────────────────┐
                        │  Client PSP (scheme participant)         │
                        │  licence · KYC/AML decisions · T&Cs      │
                        │  attestation · service desk · brand      │
                        └───────────────┬──────────────────────────┘
                                        │
          ┌─────────────────────────────┼─────────────────────────────┐
          │                    DEaaS platform                          │
          │  dea-tenancy   isolation, keys, residency, DORA register   │
          │  dea-ops       SLA, incidents, audit export, exit pack     │
          │  dea-cert (M7) evidence locker, self-assessment, attestation│
          │                                                            │
          │  dea-gateway (M1) ── PSD2-style REST, mTLS, idempotency    │
          │  dea-proc    (M2) ── journeys, waterfall, refunds          │
          │  dea-fe      (M4) ── official SDK wrap, min UX, branding   │
          │  dea-offline (M5) ── distribution component only           │
          │  dea-pos     (M3) ── SoftPOS CPACE, e/m-com, host adapters │
          │  dea-kyc     (M6) ── tooling / adapters, not the MLRO      │
          │  dea-twotier (M8) ── sponsor routing, DCA map (P4 only)    │
          └───────────────┬──────────────────────────┬─────────────────┘
                          │                          │
                          ▼                          ▼
                 DESP PSP APIs                 Sponsor PSP (Mode B)
                 (not the five lot
                  internals)
                          │
                          ▼
                 Eurosystem ledger
                 (centralised, not DLT)
```

| Component | Maps to catalogue | Talks to | Must not contain |
|---|---|---|---|
| `dea-gateway` | M1 | DESP PSP REST, client core | Lot-vendor privileged APIs; civil identity |
| `dea-proc` | M2 | gateway, client ledger/core, `dea-offline` | Holding-limit **policy** (client-owned); DLT |
| `dea-fe` | M4 | Official Android/iOS SDK, client app | A fork of the official SDK; a competing applet |
| `dea-offline` | M5 | Official distribution-component spec, Eurosystem issuance | A G+D-replacement SE applet |
| `dea-pos` | M3 | Merchant app, acquirer host, SEPI as exposed | A claim that the Eurosystem supplied a SoftPOS kit |
| `dea-kyc` | M6 | Client CDD vendor, TM vendor | Final CDD/SAR decisions |
| `dea-cert` | M7 | All modules | A signature block for the client’s attestation |
| `dea-twotier` | M8 | Sponsor, gateway | A shared DCA mapping table without HSM separation |
| `dea-tenancy` / `dea-ops` | Platform | All | Production access without dual control |

Shared libraries with `02`/`03`/`04` are allowed for SDK wrap and gateway **code**. They are not allowed to share tenant keys, logs, or legal commitments.

---

## 8. Risks, open questions, key decisions

### 8.1 Risks

| Risk | Likelihood / impact | Mitigation |
|---|---|---|
| Regulation delayed or issuance never decided | High / existential for production revenue | P0–P1 stay cheap; no production opex until the Regulation exists; contracts are terminate-for-scheme-abandonment |
| Rulebook v0.91 changes under the client after we built | High / high | P0 explicitly refuses to implement the draft; change pipeline is a billed module (M7) |
| Client (or market) treats us as the scheme party after an incident | Medium / high | Contract, runbooks, sales language, status page — always “PSP remains responsible” |
| Two-tier access is narrowed or forbidden in the binding rulebook | Medium / high for M8 | M8 is P4-gated. Mode A does not depend on it |
| DORA concentration / “critical TSP” designation | Medium / medium | Three tenancy grades, exit pack, no exclusive lock-in, published substitutability |
| We accidentally process CDD data and become a de-facto obliged entity | Medium / high | M6 is opt-in, isolated, and contractually “tooling only” |
| DESP interface instability or lot-vendor defects | Medium / medium | Idempotent adapter; carve-out SLAs; we do not pretend to operate Feedzai/G+D/etc. |
| Pilot-era habits (manual DCA liquidity, one alias type, same-PSP waterfall) are mistaken for the live scheme | Medium / medium | Catalogue flags “pilot-only” vs “scheme-target”; no product promise on open funding until the Regulation settles it |
| Public-body procurement timeline vs issuance date | Medium / medium | Include bundle has a tender kit in P1, not in P3 |
| Own-wallet (`02`) contaminates the TSP entity | Low / high | Separate legal entity or at minimum separate data plane the day `02` is licensed |
| Building a DLT side-car “because CBDC” | Low / fatal to credibility | Hard constraint. No exception |

### 8.2 Open questions

These are not ours to invent. Track them; do not guess in code.

1. **Binding two-tier model.** The Fit report supports DESP access via an intermediary, analogous to indirect TARGET access. The binding rulebook must say who is the participant, who may hold the DCA, and what the indirect PSP must still certify.
2. **Final Regulation** on legal tender, fee caps, basic vs additional services, open funding, and designated public bodies.
3. **Holding limits** (ECB methodology exists; no adopted number; €3,000 was only a hypothetical test) and **Commission offline AML limits** (implementing act, unspecified).
4. **Functionality roll-out plan** for scheme participants — not yet finalised.
5. **Whether a TSP can remain unlicensed** while operating Mode B messaging that a supervisor might re-characterise as providing a payment service. P4 legal opinion is a gate.
6. **DESP production commercials** toward PSPs (the Eurosystem is specified to bear scheme/processing costs; that is not a DEaaS price).
7. **Certification lab and mark** — who certifies front/back/E2E, and whether a TSP component can be pre-certified for reuse across clients.
8. **Pilot → scheme reuse** of interfaces (official intent is reuse; not a guarantee).
9. **Demand and willingness to pay**, which official sources do not quantify.
10. **National outsourcing / public-procurement overlays** for post-office-style buyers.

### 8.3 Key decisions (locked for this plan)

| # | Decision | Rationale |
|---|---|---|
| D1 | Enter as an **unlicensed TSP**. Do not take a PI/EMI licence in order to sell DEaaS | Official path for a non-PSP; no Eurosystem contract; matches buyer make-or-buy |
| D2 | Default delivery is **Mode A** (client is the participant; we are their technical agent) | Matches pilot Q28–Q30 and draft rulebook outsourcing language; keeps liability where the scheme puts it |
| D3 | **Mode B** (two-tier via a licensed sponsor) is a later, gated module (P4), sold only with a named sponsor and a binding-text legal opinion | ECB and ERPB called this beneficial for smaller PSPs; the legal shape is not final |
| D4 | **Do not re-implement** the five awarded DESP lots. Integrate around them | Lots are awarded; service requests go first-ranked; they are not an adjacent market |
| D5 | **Not DLT.** Centralised Eurosystem ledger, PSD2-style REST only | Official architecture |
| D6 | **Do not implement Rulebook v0.91** as if it were binding. Build stubs and contract tests; production follows implementation-grade text | Rulebook itself says it should not be used for pilot or implementation |
| D7 | KYC/AML is **tooling**. The client remains the obliged entity and signs the attestation | Outsourcing does not transfer scheme or AML liability |
| D8 | Commercial model is **pay-as-you-go** (subscription + per-wallet + per-tx + packs). No consumer fees originate here | Matches the official “pay as you go” make-or-buy framing and free basic consumer use |
| D9 | Tenancy default is **shared**; isolated and dedicated are first-class SKUs for banks and public bodies | DORA concentration and public-procurement reality |
| D10 | Lead GTM with DEaaS, not with an own licensed wallet. Share code, never share keys, logs or legal entity duties with `02` | Different licence, liability and buyer |
| D11 | Do not bid the TSP into the **closed 2027 pilot**. Sell preparation-grade Connect to non-selected PSPs on public specs only | Pilot cohort is selected and unpaid |
| D12 | Every customer-facing artefact states that **the participant remains fully responsible under the scheme** | Non-negotiable scheme principle |

---

## One-page summary

DEaaS is the integration and operations layer around an already-awarded Eurosystem platform. We sell it as an unlicensed technical service provider, on a pay-as-you-go basis, to smaller PIs/EMIs, regional banks and post-office-style public bodies that must distribute or acquire digital euro and should not each build DESP, offline, SoftPOS and certification themselves.

The client PSP stays the scheme participant, the AML obliged entity, and the signer of the annual attestation. We never take that role, never hold a DESP lot, never settle on DLT, and never treat draft Rulebook v0.91 as an implementation spec. Two-tier DESP access is a real, officially encouraged option for the smallest buyers; we will productise it only after the binding rulebook says how.
