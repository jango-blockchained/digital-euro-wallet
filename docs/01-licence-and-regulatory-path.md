# Digital euro: licence and regulatory path

> **Draft.** Planning document. Not legal advice. Not an implementation spec.

**Company default:** [00-decisions](00-decisions.md) — EMI as ASPSP, euro-area home state, indirect DCA, dual-role, Eurosystem app first.
**Status:** planning document, not legal advice.
**As of:** sources inspected through July 2026. Later official European Parliament or final-adoption text of the Digital Euro Regulation was **not** inspected.
**How to read this:** live-wallet licensing and distribution duties are **not yet binding law**. Everything below is a planning assumption until the Regulation is adopted, the ECB decides whether to issue, and the scheme rulebook is finalised.

---

## 0. One-page path

A digital euro wallet is **not** a standalone crypto-style app and **not** an ECB retail account. It is a **licensed scheme role**: an authorised account-servicing payment service provider (ASPSP) under PSD2 that joins the Eurosystem’s intermediated scheme, runs the customer interface and AML/KYC, and connects to a centralised ledger. The Eurosystem issues and settles the liability.

| Gate | What must be true | Binding today? |
|---|---|---|
| 1. Entity | Hold and keep an ASPSP authorisation: credit institution (CI), payment institution (PI), or e-money institution (EMI). | **Yes** (PSD2 / CRD / EMD2). This is the only currently binding licence gate. |
| 2. Scheme eligibility | Meet draft rulebook PAR.01: ASPSP status **plus** direct or indirect access to a DESP dedicated cash account (DCA). | **No.** Rulebook v0.91 is non-binding. |
| 3. Regulation | Digital Euro Regulation adopted by Parliament and Council. | **No.** COM(2023) 369 of 28 June 2023 is still a proposal. |
| 4. Issuance | ECB Governing Council decides to issue. | **No.** Explicitly deferred until the Regulation is adopted. |
| 5. Production scheme | Final rulebook, FE/BE/E2E certification, self-assessment, annual attestation, SGA approval. | **No.** Liability regime, exemption process and some timelines are still placeholders. |

**Default for a new wallet venture (planning assumption):** incorporate in a euro-area Member State, obtain an **EMI** authorisation as an ASPSP, arrange **indirect DESP DCA** access through a TARGET-participant sponsor, track the rulebook rather than implement v0.91 as frozen code, and build toward **voluntary scheme participation after the Regulation and an issuance decision**. Do **not** bid for the 2027 closed pilot (36 PSPs already selected). Do **not** treat a 2029 first issuance as a commitment.

**Key decisions this document forces:** licence type (EMI / PI / CI); home-state supervisor; distributing vs acquiring vs dual role; direct vs indirect DCA; whether to proceed, wait, or kill at each 2026–2029 trigger.

---

## 1. Current legal status vs what becomes binding only after the Regulation

### 1.1 What is already law

These apply today to anyone preparing a wallet, including any later scheme role:

| Instrument | Why it already matters |
|---|---|
| PSD2 (Directive (EU) 2015/2366) | Only an authorised ASPSP may become a distributing or acquiring wallet provider. Authorisation must be **kept**. Strong customer authentication, safeguarding (for PI/EMI), complaints, and payment-service liability already apply to any payment service you offer while waiting. |
| EMD2 (Directive 2009/110/EC) | If the venture is an EMI: e-money issuance, redemption at par, safeguarding. The digital euro itself is **not** e-money; EMD2 is the wrapper for the linked stored-value account, not for the CBDC. |
| CRD/CRR | If the venture is a credit institution. |
| GDPR (Regulation (EU) 2016/679) | The PSP, not the ECB, is the customer-facing controller. DPIA, lawful basis, minimisation and processor contracts apply to any build that processes identity or payment data. |
| AML package, including AMLR (Regulation (EU) 2024/1624) | Customer identification, ongoing monitoring and reporting already apply to payment accounts and to any “beta” or live electronic payment. The 2027 pilot FAQ already cites AMLR as applicable law. |
| DORA (Regulation (EU) 2022/2554) | Digital operational resilience for ICT, third-party risk and incident reporting. The draft rulebook already lists DORA as a referenced instrument. |
| Instant Payments Regulation | Relevant to funding/defunding from a linked payment account once that rail is used. |
| EBA Guidelines on outsourcing | The PSP remains fully responsible if it uses technical service providers. Confirmed for both the draft scheme (PAR.20) and the 2027 pilot. |

### 1.2 What is still only a proposal or a draft

| Instrument | Status (inspected sources) | What it would change |
|---|---|---|
| COM(2023) 369 — Regulation on the establishment of the digital euro (28 June 2023) | **Proposal.** Council negotiating position 19 December 2025. Cipollone (19 February 2026) expected a European Parliament position in May 2026. Later official Parliament or final-adoption text was **not** inspected. **Do not claim the Regulation is adopted.** | Legal tender; mandatory distribution and acceptance; free basic consumer services; merchant fee cap; holding-limit mandate; online vs offline AML split; non-euro-area access conditions; essential technical features (online, offline, conditional payments). **Enabling**, not an issuance order. |
| COM(2023) 368 — digital euro services by PSPs in non-euro Member States | Proposal, same package. | Extra regime if the home state is not in the euro area. |
| Legal-tender-of-cash proposal (Single Currency Package) | Proposal. | Cash remains legal tender alongside a future digital euro. |
| Digital euro scheme rulebook v0.91 (2 July 2026) | **Draft, explicitly non-binding.** Cover notice: *“should not be used for pilot or implementation purposes.”* Yellow text marks placeholders. | Eligibility (PAR.01), onboarding, FE/BE/E2E certification, self-assessment, annual attestation, outsourcing, penalties, suspension, termination. **Liability regime (s. 2.3) is a placeholder. Exemptions (s. 2.5) and several timelines are unfinished.** Functionality roll-out plan for scheme participants is not finalised. |
| PSR / PSD3 | Provisional political agreement 27 November 2025. Rulebook v0.91 states the measures **must still be formally adopted** before they enter into force. The rulebook will be updated accordingly. | Successor ASPSP perimeter, fraud, transparency, and (in PSD3) the PI/EMI authorisation regime that will replace parts of PSD2/EMD2. |
| Commission implementing act on offline AML limits | Not published. | Offline holding and transaction limits. |
| ECB holding-limit decision | Not taken. Methodology published; hypotheticals up to €3,000 per person tested at co-legislators’ request. **No official number.** | Individual holding cap; waterfall / reverse waterfall calibration. |
| ECB issuance decision | Explicitly **will not** be taken until the Regulation is adopted. Working assumption in ECB FAQ (updated 5 March 2026): potential first issuance **during 2029**, if the Regulation is adopted in the course of 2026. That 2026 adoption date is a **working assumption**, not a fact. | Whether a live wallet may exist at all. |

### 1.3 What the wallet is, legally

Planning description, not a statutory definition:

- A **digital form of cash**: central-bank money, complementary to banknotes and coins, not a second currency, not programmable money, not a crypto-asset, not DLT-settled.
- Issued and settled by the Eurosystem on a **centralised** multi-region ledger.
- **Intermediated:** users obtain a wallet through a bank, other supervised PSP, or a designated public body (for example a post office). They do **not** open an ECB retail account.
- Holdings would be **unremunerated** and **individually capped**. Amounts above the cap move automatically to or from a linked non-digital-euro payment account (waterfall / reverse waterfall).
- The Eurosystem settles under **pseudonymous identifiers** and cannot identify individuals. Offline transaction details stay on the device.

### 1.4 Two roles, one licence class

The draft scheme and the 2027 pilot both distinguish:

| Role | What you do | Who must do it under the *proposal* |
|---|---|---|
| **Distributing PSP** | Consumer wallet: access, liquidity and transaction management; P2P; payer side of P2B. | Draft Art. 14: specified credit institutions, at the client’s request. Other ASPSPs may join **voluntarily** if they meet PAR.01. |
| **Acquiring PSP** | Merchant acceptance: SoftPOS / e-commerce / m-commerce; access, liquidity and transaction management for business users. | Not supplied as a Eurosystem turnkey product. Each acquiring PSP defines its own acceptance solution. |
| **Commercial-bank-money PSP** | Linked account for funding/defunding (draft Art. 13). | Specified account-servicing PSPs, at the client’s request. |
| **Technical service provider** | Integration, processing, POS, front end, indirect DESP access. **No** direct Eurosystem contract. | Not a scheme participant. The PSP remains solely responsible. |

A new venture can be distributing-only, acquiring-only, or dual-role. Dual-role firms certify more surface area. Single-role firms do not have to cover the other role’s use cases.

---

## 2. Entity strategy: which licence to hold

There is **no** digital-euro-specific licence. The binding ticket is an **ASPSP authorisation that you keep**. The 5 March 2026 call for expression of interest states the same perimeter used by draft PAR.01: credit institution, payment institution, or electronic money institution authorised to provide account-servicing payment services under PSD2.

The digital euro is a **Eurosystem liability**. You distribute it; you do not issue it. Choosing CI vs PI vs EMI is therefore a choice of **wrapper**, **funding rail**, **capital**, and **time-to-authorisation** — not a choice of who creates the digital euro.

### 2.1 Decision table

| Dimension | Credit institution (CI) | Payment institution (PI) | E-money institution (EMI) |
|---|---|---|---|
| Legal basis | CRD/CRR + PSD2 payment services | PSD2 | EMD2 + PSD2 payment services |
| Can be an ASPSP? | Yes | Yes, if authorised for payment accounts | Yes, if authorised for payment accounts |
| Draft scheme PAR.01 | Eligible | Eligible | Eligible |
| What you may hold for the customer | Deposits (own balance-sheet liability) | Safeguarded client funds only; **cannot** issue e-money | E-money (your liability, safeguarded); **cannot** take deposits |
| Fit to waterfall / reverse waterfall | Natural: linked current account is yours | Weak unless a partner bank supplies the linked account, or open funding exists | Natural: linked e-money account is yours |
| Direct DESP DCA / TARGET | Most natural path to **own** a DCA | Typically **indirect** via a sponsor CI | Typically **indirect** via a sponsor CI |
| Capital and prudential load | Highest (CRR, SREP, recovery) | Lowest of the three | Higher than PI, far below CI |
| Time and cost to authorise (order of magnitude, planning) | Multi-year; banking-licence economics | Months to ~18 months, supervisor-dependent | Typically longer and heavier than PI, still far shorter than CI |
| What you can sell besides the wallet | Credit, deposits, full bank stack | Payment services only | Wallet / stored-value plus payment services |
| Passporting | Freedom of establishment / services as a bank | PSD2 passport | EMD2/PSD2 passport |
| Mandatory-distribution hook (proposal Art. 14) | Specified CIs would **have** to offer basic digital euro services on request | Voluntary join | Voluntary join |
| Main regulatory extras | CRR, large-exposure, deposit guarantee, SSM if significant | Safeguarding, PII, limited activity | Safeguarding, redeemability at par, own-funds for e-money |
| Main commercial risk | Over-capitalised for a wallet-only firm; deposit-outflow narrative if you also take deposits | You do not control the funding account; open funding is **not** in the 2027 pilot | You still cannot take deposits; e-money is not the digital euro and must not be marketed as such |
| Best when | Existing bank, or you need credit + deposits + own TARGET access | Acquiring-only, or a thin rail that never holds stored value | New consumer wallet that must own the linked funding account |

### 2.2 Default recommendation for a new wallet venture

**Default: EMI, authorised as an ASPSP, euro-area home state.**

Reasons (planning, not a legal conclusion):

1. **The licence matches the product shape.** Users will need a linked payment account because digital euro holdings would be capped and unremunerated. An EMI can provide that linked account as e-money. A PI cannot, except by depending on someone else’s account.
2. **It is the standard European “wallet” wrapper.** Supervisors, investors and counterparties already understand an EMI that runs a stored-value account plus payment services. You are not pretending the digital euro is e-money; you are using the EMI to hold the *commercial-bank-money / e-money* leg of funding and defunding.
3. **It is eligible.** CEI section 4 and draft PAR.01 treat EMI, PI and CI as the same scheme-eligibility class, provided the firm is account-servicing.
4. **It is cheaper and faster than a bank licence**, and does not force you into CRR, deposit-taking, or the political “disintermediation” debate as a deposit-taker.
5. **Passporting is enough for a euro-area-only product** (see section 3).
6. **Indirect DCA is allowed.** Draft PAR.01(3) says a participant is **not** required to own or directly instruct a DESP DCA — only to be able to be debited and credited as part of funding/defunding. An EMI can therefore start on a sponsor model.

Label the e-money balance and the digital euro balance as **different liabilities**. Marketing that blurs “your EMI balance” with “central-bank money” is a conduct and legal-tender risk even at proposal stage.

### 2.3 When to choose the others

**Choose PI instead of EMI when:**

- the firm will be **acquiring-only** (merchant SoftPOS / e-commerce) and will not hold consumer stored value;
- a bank or EMI partner will always supply the linked funding account, and you accept that open funding (other-PSP linked account) is **not** proven — it is out of scope of the 2027 pilot;
- capital and time are the binding constraints and the product is a thin payment rail, not a wallet brand.

**Choose CI instead of EMI when:**

- you already are a bank, or you need to take **deposits** and grant **credit**;
- you want to **own** a DESP DCA / TARGET participation rather than rent it;
- your commercial plan is “we already have the current account, so we are the mandated distributor under draft Art. 14 and the waterfall is in-house”;
- investors will not fund a non-bank because of perceived scheme or DCA access risk.

**Do not choose “unlicensed technical provider only” if you want to be the wallet brand.** A TSP can enter the adjacent “digital euro as a service” market with no Eurosystem contract, but it cannot be the distributing or acquiring scheme participant. The licensed PSP remains the customer-facing firm, the AML obliged entity, and the scheme member. A TSP strategy is a vendor strategy, not a wallet-issuer strategy.

### 2.4 Role choice on top of the licence

| Role mix | Use when | Licence implication |
|---|---|---|
| Distributing only | Consumer wallet first | EMI default. Free basic consumer services (proposal) — monetise later via value-added services. |
| Acquiring only | Merchant MSC is the revenue plan | PI can be enough. SoftPOS kit is **not** provided by the Eurosystem. |
| Dual | You want wallet + merchant acceptance | Heavier certification (all relevant use cases). Still one ASPSP licence. |
| Distributing + own linked account | Control waterfall | EMI or CI. Avoid PI. |
| TSP behind another PSP | You sell integration, not the wallet | No ASPSP required; you cannot be the scheme participant. |

**Planning default:** EMI distributor with a contracted path to acquiring (own licence or partner). Merchant service charges, subject to the proposal’s cap, are one of the few designed revenue paths. Basic consumer use would be free.

---

## 3. Home-state and passporting (euro-area-only product)

Planning level only. Home-state choice is a supervisory and timeline decision, not a scheme-design decision. The scheme is written to be **one rulebook for the whole euro area**.

### 3.1 What the proposal and the draft scheme imply

- The product is for people, businesses and public entities that reside or are established in a **euro-area Member State** (temporary or permanent). Visitors and some non-euro / third-country cases are possible only under conditions the ECB or the EU would set.
- Draft PAR.01(1): the applicant must be an ASPSP **authorised and supervised in an EU Member State**, or — only if the EU has signed the relevant agreement — in a third country under draft Arts. 19 or 20.
- COM(2023) 368 is a separate proposal for PSPs **incorporated in non-euro Member States**. Extra political and legal surface. Unnecessary if the product is euro-area only.
- Cipollone (19 February 2026), describing the Council’s 19 December 2025 position: **only EU-licensed PSPs** would be allowed to distribute the digital euro. Treat that as the Council’s negotiating stance, not as adopted law.
- PSD2/EMD2 passporting already lets an EMI or PI authorised in one EEA state provide services in others. The digital euro scheme, if launched, would sit on top of that passport: one scheme, many host states.

### 3.2 Planning assumptions for home-state choice

| Criterion | Planning preference | Why |
|---|---|---|
| Currency area | **Euro-area Member State** | Avoid COM(2023) 368; match the user perimeter; simplify DCA/TARGET sponsorship. |
| Supervisor | A competent authority with an active EMI/PI pipeline and predictable ASPSP authorisations | Time-to-licence is on the critical path (section 8). |
| Language / substance | Real head office, management body and AML function in the home state | EBA substance expectations; host-state challenge risk if the firm is a letterbox. |
| Host states | Passport into other euro-area countries; do not wait for 20 local licences | The scheme is pan-euro-area by design. |
| Non-euro EEA or third country as home | **Avoid** for this product | Extra agreement layer; Council stance on EU-licensed distributors. |
| Designated public body (post office etc.) | Only if a Member State designates you | Different statutory channel, not a private-venture default. |

Do **not** pick a home state because the 2027 pilot NCB list looks convenient. Pilot participation agreements were signed with the NCB of the country of headquarters or a legally established subsidiary; that cohort is closed.

Passporting does **not** replace scheme onboarding. A passport lets you offer payment services in host states. Scheme participation (when it exists) is a **separate** SGA process: one application, one register entry, certified solutions, then you may serve users across the euro area under the rulebook.

### 3.3 Host-state and conduct overlay

Even with a passport, plan for:

- host-state conduct, complaints and language rules on consumer contracts;
- AML home-state supervision with host-state FIU reporting where required;
- GDPR one-stop-shop if the main establishment is the home state;
- DORA ICT and register-of-information filings at the home supervisor;
- local cash-in/cash-out partners if you offer cash funding (proposal-level inclusion feature).

---

## 4. Scheme adherence path

Treat rulebook v0.91 as a **tracking artefact**, not a build specification. The cover page forbids using it for pilot or implementation. Track deltas; implement only against documents the Eurosystem later designates for a given phase.

### 4.1 How a participant would join (draft)

Draft section 2.2.2, once it becomes binding:

1. Contact the Scheme Governing Authority (SGA) for the online tool and registration pack. The SGA may push packs to firms under mandatory distribution.
2. Submit a signed participation request and an **initial self-assessment**.
3. Complete DESP / DCA access so PAR.01(2)–(3) can be evidenced.
4. **Certify solutions** (see 4.2).
5. SGA **approves** the certified solutions.
6. SGA confirms participant status; the public register is updated (legal name, status, PSP identifier, licence type, certified solutions, date).

Statuses envisaged: onboarding, active, inactive, suspended, terminated.

Loss of ASPSP authorisation (PAR.01(1)) **terminates** participation. Loss of DCA access (PAR.01(2) or (3)) **may** terminate it.

### 4.2 Certification: front end, back end, end-to-end

Draft PAR.13–PAR.16 and Annex A1 (testing, certification and approval):

| Layer | What is certified | Where specified (draft) |
|---|---|---|
| Front-end | Distributing and/or acquiring solutions (app, SDK embed, acceptance device, UX) | Annex D1 + Annex A1 |
| Back-end | DESP integration (alias lookup, risk/fraud, SEPI/NFC, disputes, data, settlement) | DESP onboarding guide (not in the rulebook PDF) |
| End-to-end | Combined journeys | Annex A1 + Annex B2 flows |

A “solution” is the combination of technical and functional factors that initiate or accept digital euro payments. Certifying entities issue certificates for **acceptance** solutions or **distributing** solutions. The SGA’s certification entity prepares a summary report; the SGA approves.

If you embed the Eurosystem Android/iOS SDK in your own app, the **offline SDK is mandatory** and the front end must meet published **minimum UX** requirements (Annex B1). Using the Eurosystem app reduces front-end scope but does not remove back-end or E2E certification, nor AML/KYC.

Own-app vs Eurosystem-app is a product choice, not a licence choice.

### 4.3 Self-assessment and annual attestation

| Obligation (draft) | Cadence |
|---|---|
| PAR.22 self-assessment | At onboarding, and again whenever the rulebook changes. Outcome sent to the SGA. Methodology and templates to be provided by the SGA. |
| PAR.23 annual attestation of compliance | Every year via the online tool, **unless** a self-assessment was already filed that year because of a rulebook change. |
| PAR.24 breach reporting | Promptly. Temporary exemption may be requested (process still a placeholder). |
| PAR.20 continuous adherence | **Including when outsourcing.** Third parties have no SGA contract. |

Build an internal control: rulebook-change watch, mapped controls, evidence pack, management-body sign-off. Do not wait for the SGA templates to exist before assigning an owner.

### 4.4 Outsourcing still sits on the PSP

Confirmed in draft PAR.20 and in the 2027 pilot FAQ (EBA outsourcing guidelines):

- TSPs may send and receive **pseudonymised** DESP data on the PSP’s behalf.
- TSPs have **no** direct Eurosystem contract.
- The PSP remains fully responsible for scheme rules, DESP use, AML, GDPR, DORA and customer terms.
- Customer contracts must pass through the user-facing rulebook duties (PAR.21).

A “digital euro as a service” vendor is compatible with an EMI licence. It is not a substitute for one.

### 4.5 Non-adherence (draft — several numbers still “XX”)

The SGA response is described as proportionate, not strictly sequential: notice of non-adherence → remediation plan (indicative 30 days) → penalties → suspension → termination. Severity levels (high / medium / low) are **not yet defined**. Verification and objection timelines are placeholders. The **liability regime between SGA and PSPs is a placeholder**. Do not price legal risk as if that chapter existed.

---

## 5. Dedicated cash account: direct vs indirect access

A DESP dedicated cash account is a **settlement account in central bank money** used to process funding and defunding. The draft rulebook does **not** itself govern DCAs; it points to **TARGET Guidelines** and separate DESP legal documents.

### 5.1 What PAR.01 actually requires

Draft PAR.01:

1. Be an authorised, supervised ASPSP (EU, or a qualifying third country).
2. Have **direct or indirect** access to a DESP DCA — meaning the applicant can be **debited and credited** on a DESP DCA as part of a funding/defunding operation.
3. The applicant is **not** required to own or to be able to **directly instruct** a DESP DCA.

So the scheme, as currently drafted, is built for sponsor models. That is the opening for an EMI or PI.

### 5.2 Direct vs indirect

| | Direct | Indirect (sponsor) |
|---|---|---|
| What you have | You own / instruct a DESP DCA under TARGET | A CI (or other eligible TARGET participant) owns the DCA; you are credited and debited through it |
| Who it fits | Credit institutions; any firm that already has TARGET access | EMI / PI default; smaller CIs that do not want another TARGET account |
| Dependencies | TARGET onboarding, liquidity management, NCB relationship | Sponsor contract, credit/operational limits, portability, insolvency of sponsor |
| Pilot lesson (not production law) | Pilot DCA liquidity management is **manual**; floor/ceiling automation is not envisaged for the pilot | Same DCA object; access path can still be sponsored |
| Production unknown | TARGET Guidelines and DESP legal docs will define eligibility, haircuts, operating hours, incident handling | Same documents will define what “indirect” means in operations, not only in PAR.01 |
| Planning recommendation | CI default | **EMI default.** Negotiate a sponsor term sheet **before** filing the EMI application, so the business plan is coherent |

### 5.3 What the DCA is *not*

- It is not the customer’s digital euro wallet.
- It is not an ECB retail account.
- It is not a substitute for safeguarding of e-money or PI client funds. Those remain on your books under EMD2/PSD2. When a user funds digital euro, value leaves the PSP balance sheet and becomes a **Eurosystem** liability (pilot FAQ Q44 describes the beta mechanics as similar).

### 5.4 Open questions to lock with counsel and a sponsor

- Which legal persons may be recorded as “indirect” on a DESP DCA.
- Intraday liquidity, failed funding, and who holds credit risk if the sponsor or the EMI fails mid-waterfall.
- Whether production waterfall to a **third-party** ASPSP (open funding) will require additional DCA or SCT Inst arrangements. The 2027 pilot **does not test** open funding; waterfall is same-PSP only.

---

## 6. AML/KYC, GDPR, PSD2/PSR overlap, legal tender (proposal-level)

None of the digital-euro-specific duties in this section are binding until the Regulation (and, where relevant, Commission implementing acts) exist. The **horizontal** AML, GDPR and PSD2 duties already are.

### 6.1 AML / KYC

| Channel | Who sees what | Planning duty |
|---|---|---|
| **Onboarding** | PSP identifies the customer. Eurosystem does not. | Full CDD as for a payment account. No “anonymous ECB wallet.” |
| **Online payments** | PSP: same AML/CFT and customer identification as other electronic payments. Eurosystem: pseudonymous identifiers only. | Reuse PSD2/AMLR controls, transaction monitoring, sanctions, SAR/STR. |
| **Offline payments** | PSP sees **funding and defunding only**, analogous to ATM cash. Offline details stay on device. Commission sets unpublished holding and transaction limits by implementing act. | Do not build a fake “full offline ledger at the PSP.” Cap operational AML on load/unload and on those Commission limits once they exist. |
| **Pilot** | Existing law applies (PSD2, GDPR, AMLR). Beta digital euro is not the legal-tender digital euro. | Treat pilot law as the **current** stack, not as the future Regulation stack. |

Holding limits for **financial-stability** purposes (ECB, online store-of-value cap) are a different instrument from **AML** offline limits (Commission). Neither number is set. Do not hard-code €3,000; that figure is a hypothetical used in ECB technical analysis.

### 6.2 GDPR and privacy architecture

Planning split of roles, from the Commission and ECB FAQs:

| Actor | Personal data |
|---|---|
| Distributing / acquiring PSP | Identity, account, online transaction data needed to pay, prevent fraud, and meet AML. Main controller for the customer relationship. |
| Eurosystem | Encrypted / pseudonymous settlement data. **Cannot identify individuals.** |
| Offline devices | Transaction details known to payer and payee only. |
| EDPS | Commission FAQ: would oversee the high privacy standard. |

Build for data minimisation now: separate identity vault from settlement identifiers (DEAN / alias). Alias in the pilot is a phone number mapped by the Eurosystem lookup service; production alias policy may change. Run a DPIA before any DESP integration that moves personal data.

### 6.3 PSD2 today, PSR/PSD3 tomorrow

| Topic | Today (binding) | After PSR/PSD3 (not yet in force) |
|---|---|---|
| Right to provide payment services | PSD2 authorisation | PSR (directly applicable conduct) + PSD3 (authorisation, replacing parts of PSD2/EMD2) |
| ASPSP definition | PSD2 | Expect continuity of the concept; **re-map** the licence when PSD3 applies |
| SCA, complaints, unauthorised-payment liability | PSD2 | PSR will recast; do not implement PSR as if it were already law |
| Instant funding of the wallet | SCT Inst + Instant Payments Regulation | Same rails, possibly tighter execution rules |
| Open banking access to the digital euro account | Not specified as a live duty | Watch whether the digital euro payment account is treated as a PSD2/PSR payment account for AIS/PIS |

Rulebook v0.91 already flags that it will be updated when PSR/PSD3 are formally adopted. Assign a regulatory-change owner.

### 6.4 Legal tender and distribution (proposal-level only)

From COM(2023) 369 as described by the Commission FAQ, ECB FAQ, draft rulebook s. 1.4.2, and Cipollone’s summary of the Council position:

- Digital euro would be **legal tender** alongside cash. Cash is not replaced.
- **Merchants** in the euro area would have to accept it, with exemptions: micro-enterprises unless they already accept comparable digital payments; agreed alternative means of payment; temporary circumstances beyond the merchant’s control.
- Merchant fees should not exceed those for comparable means (debit cards / instant payments). Exact cap is legislative, not set in this document.
- **Specified credit institutions** would have to distribute basic digital euro services on request (draft Art. 14). Specified ASPSPs would have to enable funding/defunding from their payment accounts (draft Art. 13).
- Other PSPs (including a new EMI) would join **voluntarily**.
- Basic consumer services (open/close, balance, fund/defund, pay) would be **free**. Value-added services (conditional payments, loyalty, and similar) may be charged.
- The digital euro would **not** be programmable money.

The Council’s 19 December 2025 negotiating position, as described by Cipollone, **preserves** legal tender, mandatory distribution and acceptance, and online/offline functionalities, with targeted adjustments for banks (including EU-licensed distributors only, and a compensation model more favourable to banks than international card schemes). That is a **Council stance**, not adopted law.

**Planning consequence for a new EMI:** you would **not** be forced to offer the wallet the day the Regulation applies. You would be forced, if you do offer it, to obey the free-basic-service list, the scheme, legal-tender acceptance rules on the acquiring side, and AML/privacy. If you also offer a linked e-money account, draft Art. 13-style funding/defunding duties may attach to that account once the text is final — track this article specifically.

---

## 7. Pilot vs production: why not the 2027 cohort

### 7.1 The 2027 exercise is closed

| Fact | Source |
|---|---|
| 36 PSPs selected from 50+ applications | ECB press release 14 July 2026; pilot FAQ Q22 |
| CEI opened 5 March 2026, closed 14 May 2026 | CEI; pilot FAQ Q4 |
| Non-negotiable participation agreement with an NCB | CEI; pilot FAQ |
| Unpaid; no end-user fees; own-cost | CEI; FAQ Q17, Q27, Q45 |
| Users: Eurosystem staff and contracted merchants | FAQ Q12 |
| Duration: 12 months from H2 2027; NCB may extend up to 6 months | FAQ Q4–Q5 |
| Instrument: **beta** digital euro, **not** the legal-tender digital euro | CEI s. 2; FAQ Q3 |

A new entrant **cannot** join this cohort. ECB language: non-selected PSPs are not excluded from **future** preparation; the ECB will share technical information to keep a level field. That is the production path, not a late ticket to 2027.

### 7.2 Why it is the wrong vehicle even if it were open

- It is a **learning exercise**, not a commercial launch.
- It does **not** pre-empt an issuance decision.
- Interfaces and processes **may change** before any issuance.
- Waterfall is **same-PSP only**; open funding is out of scope.
- Holding limits for the beta product are unpublished.
- Offline participation rules in the production rulebook are still to be written (“a participation model specific to offline… will be included in a future version”).
- Liability between PSP and NCB in the pilot is wilful misconduct / gross negligence only — **not** a preview of the production liability chapter (still a placeholder).

### 7.3 What to watch from the cohort (without joining)

| Watch item | Why it matters for a 2028–2029 build |
|---|---|
| Which DESP interfaces stay stable (FAQ Q25 claims reuse intent) | Controls how much of a pre-Regulation integration survives |
| Certification evidence packs and common failure modes | Shapes your FE/BE/E2E plan |
| SoftPOS / CPACE acceptance patterns | Acquiring make-or-buy |
| Manual DCA operations and incident handling | Sponsor-contract SLAs |
| UX / minimum-UX revisions after staff testing | Own-app vs Eurosystem-app decision |
| Any public change from “beta” rules to draft Regulation text | Stops you implementing the wrong object |
| Functionality roll-out plan when the RDG publishes it | Sequencing of P2P vs POS vs e-commerce vs offline |

Do not market “we are in the ECB pilot.” You will not be. Do not imply issuance.

---

## 8. Timeline of gates, 2026–2029

These are **trigger events**, not a project plan and not commitments. Dates in roman type have already occurred or are stated by official sources. Dates in *italics* are working assumptions or expectations from those sources.

| When | Trigger | What it unlocks or blocks | What we do |
|---|---|---|---|
| 29–30 Oct 2025 | Governing Council: next technical-readiness phase | Technical work continues; **not** an issuance decision | Already passed |
| 19 Dec 2025 | Council negotiating position on COM(2023) 369 | Trilogue can start once EP has a position | Track Council vs Commission deltas (mandatory distribution, compensation, EU-only distributors) |
| 27 Nov 2025 | PSR/PSD3 political agreement | Authorisation regime will change **after formal adoption** | Map EMI application to current PSD2/EMD2; keep a PSD3 conversion file |
| 19 Feb 2026 | Cipollone: EP position *expected May 2026* | If EP slips, Regulation-in-2026 assumption weakens | Watch ECON / plenary. **Do not assume May 2026 happened** — later official EP text was not inspected |
| 5 Mar – 14 May 2026 | Pilot CEI | Cohort formed | Closed. Do not apply |
| End Jun / Jul 2026 | 36 PSPs selected; agreements signed | Pilot development starts Q3 2026 | Observe public list; identify possible DCA sponsors and TSP vendors from who was selected |
| 2 Jul 2026 | Rulebook v0.91 | Better picture of PAR.01 and certification; still non-binding | Track only. Do not freeze implementation |
| *Course of 2026 (ECB working assumption)* | *Regulation adopted* | **Hard gate.** Only then may the Governing Council consider issuance. Rulebook can be aligned and sent toward v1.0 / public consultation | If this slips into 2027–28, slide every production date. Do not staff a go-live |
| After adoption | ECB Governing Council issuance decision | **Hard gate.** A “no” or a long deferral kills live-wallet revenue | Proceed only on a documented “yes” or a dated conditional “yes” |
| After adoption | Rulebook v1.0 + public consultation + Governing Council approval | First version that can be treated as an implementation baseline | Start certification design against v1.0, not v0.91 |
| After adoption | Commission implementing act on offline AML limits; ECB holding-limit decision | Product parameters | Do not ship hardcoded limits before these acts |
| H2 2026 – H1 2027 | Pilot development (selected firms) | DESP onboarding patterns become visible | Run a **paper** integration: architecture, sponsor, AML, DPIA. Optional sandbox only if the Eurosystem opens one to non-pilot PSPs |
| H2 2027 – H2 2028 | Pilot operational (12 months, optional +6) | Evidence on UX, incidents, SoftPOS, DCA operations | Consume public lessons. Still not a commercial licence to issue |
| *During 2029 (ECB aim, legislation-gated)* | *Potential first issuance* | Live wallets only if Regulation + issuance decision + scheme readiness all exist | Production certification, annual attestation, go-live. **Not a calendar promise** |

**Staffing rule:** spend money that is reusable if issuance never happens (EMI licence, AML/KYC platform, GDPR, DORA, sponsor relationship, modular DESP adapter). Do not spend money that is only valuable on a 2029 go-live until Gate “Regulation adopted” and Gate “issuance decision” are actually crossed.

---

## 9. Kill / wait / proceed criteria

Revisit at every trigger in section 8. This is a governance tool, not a forecast.

### 9.1 Kill (stop the digital-euro wallet thesis)

| Criterion | Signal |
|---|---|
| Legislation fails | Co-legislators withdraw or park COM(2023) 369 with no successor |
| Issuance is refused | Governing Council decides not to issue, or defers without a dated path |
| Licence refused or lost | Home supervisor refuses or withdraws ASPSP/EMI authorisation; PAR.01(1) cannot be met |
| Scheme closed to new EMIs | Final rulebook or Regulation restricts distribution to mandated CIs only, with no viable voluntary path |
| Economics broken | Final free-basic-service list plus fee cap leave no lawful merchant or value-added revenue, and no other book of business |
| Unworkable privacy/AML collision | Final offline limits or identification rules make a consumer wallet impossible to operate lawfully |
| Sponsor market failure | No TARGET participant will provide indirect DCA on viable terms and direct access is unattainable |

Killing the *digital euro wallet* does not automatically kill an EMI: the same licence can run a conventional payment/e-money product.

### 9.2 Wait (keep the licence path; freeze product spend)

| Criterion | Signal |
|---|---|
| Trilogue stall | No EP position, or no political agreement, well beyond the 2026 working assumption |
| Rulebook still hollow | Liability, exemptions, offline participation model, or DCA production rules still placeholders **after** Regulation adoption |
| PSD3/PSR not adopted while an EMI file is in flight | Supervisor asks to wait for the new authorisation regime |
| Holding / offline limits unpublished **and** they are on the critical path for UX or AML | Cannot complete product design |
| Issuance decision pending after Regulation | Build reusable rails only |
| Home-state file incomplete | Substance, capital, safeguarding or management-body gaps |

### 9.3 Proceed (staged)

**Proceed-to-licence (now, if funded):**

- euro-area incorporation and EMI (ASPSP) application;
- AML, GDPR, DORA, safeguarding bank, and DCA-sponsor term sheet;
- regulatory-change watch on COM(2023) 369, rulebook, PSR/PSD3.

**Proceed-to-integrate (only after Regulation adoption *or* an official non-pilot DESP sandbox for all PSPs):**

- modular DESP adapter;
- own-app-plus-offline-SDK vs Eurosystem-app decision;
- certification evidence factory (FE/BE/E2E);
- self-assessment owner.

**Proceed-to-production (only after issuance decision + final rulebook + limits published + certificates + attestation):**

- scheme application via the SGA tool;
- customer terms that pass through rulebook duties;
- go-live of basic journeys only (onboarding, fund/defund, online P2P and shop/e-commerce, offline NFC, waterfall/reverse waterfall).

Anything labelled “proceed” before the Regulation is adopted is **preparation**, not a claim that a live legal-tender wallet may be offered.

---

## 10. Open questions, key decisions, document register

### 10.1 Open questions (do not invent answers)

1. Will the Regulation be adopted, and in what form relative to COM(2023) 369 and the December 2025 Council position?
2. Will the European Parliament position (expected May 2026 as of Cipollone’s 19 February 2026 speech) hold the same pillars? **Later official EP or final text was not inspected.**
3. Will the Governing Council issue, and in which year? “During 2029” is readiness language, not a decision.
4. What is the individual **holding limit**? €3,000 is a hypothetical, not a rule.
5. What **offline AML holding and transaction limits** will the Commission set?
6. What is the production **liability** split between PSP and Eurosystem? Rulebook s. 2.3 is a placeholder.
7. How will **exemptions** from rulebook duties work? Section 2.5 and several timelines are unfinished.
8. What is the production definition of **indirect DESP DCA** access (legal person, instruct rights, liquidity, default)?
9. Will **open funding** (linked account at another ASPSP) exist at launch? Not in the 2027 pilot.
10. Will a voluntary EMI be able to join from day one of issuance, or will mandated CIs go first under a staggered roll-out? Functionality roll-out plan is not finalised.
11. Single digital euro account (rulebook working assumption) vs multiple accounts (Commission proposal). Which survives?
12. When do PSR/PSD3 formally enter into force, and must an in-flight EMI file convert mid-authorisation?
13. Will production certification entities, SGA templates, and DESP legal documents be published to non-pilot PSPs with enough lead time?
14. Exact list of **free basic services** vs chargeable additional services in the adopted annexes.

### 10.2 Key decisions for the venture

| # | Decision | Default in this plan | Revisit when |
|---|---|---|---|
| D1 | Licence type | **EMI as ASPSP** | Supervisor feedback; if product becomes acquiring-only (PI) or needs deposits (CI) |
| D2 | Home state | Euro-area Member State with a working EMI regime | Pre-application scoping with counsel |
| D3 | Scheme role | Distributing first; acquiring path in parallel | Merchant revenue case; SoftPOS make-or-buy |
| D4 | DCA access | **Indirect**, sponsor CI under contract | If sponsor terms fail; if TARGET access becomes realistic |
| D5 | Front end | Decide later: Eurosystem app (faster) vs own app + mandatory offline SDK (brand) | After minimum-UX and SDK stability post-pilot |
| D6 | TSP vs in-house DESP | Modular adapter; buy commodity, keep AML/KYC and customer contract | After DESP API stability |
| D7 | 2027 pilot | **Do not join; do watch** | Only if Eurosystem opens a new cohort (not announced) |
| D8 | Spend posture | Licence + compliance now; production build after Regulation + issuance decision | Each trigger in section 8 |
| D9 | Kill switch owner | Board / founders, using section 9 | Every official legal or issuance event |

### 10.3 Document register (official sources to track)

Primary instruments and pages. Prefer the official URL over secondary commentary.

| ID | Document | URL | Why track |
|---|---|---|---|
| R1 | COM(2023) 369 — proposal for a Digital Euro Regulation (28 June 2023) | [EUR-Lex / Commission digital euro package](https://finance.ec.europa.eu/publications/digital-euro-package_en) | Binding duties start only when a successor text is adopted |
| R2 | COM(2023) 368 — non-euro Member State PSPs | Same package | Only if home state is non-euro |
| R3 | Single Currency Package / legal tender of cash proposal | [Commission cash/legal-tender pages](https://finance.ec.europa.eu/digital-finance/digital-euro/frequently-asked-questions-digital-euro-and-legal-tender-cash_en) | Cash remains legal tender |
| R4 | Council negotiating position (19 Dec 2025) | [Consilium press release 19 Dec 2025](https://www.consilium.europa.eu/en/press/press-releases/2025/12/19/single-currency-council-agrees-position-on-the-digital-euro-and-on-strengthening-the-role-of-cash/) | Current Member-State stance |
| R5 | Cipollone speech, 19 Feb 2026 | [https://www.ecb.europa.eu/press/key/date/2026/html/ecb.sp260219~e9f59ca8c0.en.html](https://www.ecb.europa.eu/press/key/date/2026/html/ecb.sp260219~e9f59ca8c0.en.html) | Council pillars; EP expected May 2026; EU-licensed distributors |
| R6 | ECB FAQs on the digital euro (updated 5 Mar 2026) | [https://www.ecb.europa.eu/euro/digital_euro/faqs/html/ecb.faq_digital_euro.en.html](https://www.ecb.europa.eu/euro/digital_euro/faqs/html/ecb.faq_digital_euro.en.html) | Status, 2029 readiness language, privacy, fees |
| R7 | Commission digital euro FAQ | [https://finance.ec.europa.eu/digital-finance/digital-euro/frequently-asked-questions-digital-euro-and-legal-tender-cash_en](https://finance.ec.europa.eu/digital-finance/digital-euro/frequently-asked-questions-digital-euro-and-legal-tender-cash_en) | Legal tender, AML split, who may hold, designated public bodies |
| R8 | Digital euro scheme rulebook page | [https://www.ecb.europa.eu/euro/digital_euro/timeline/rulebook/html/index.en.html](https://www.ecb.europa.eu/euro/digital_euro/timeline/rulebook/html/index.en.html) | New versions after v0.91 |
| R9 | Rulebook v0.91 (2 Jul 2026) | [PDF](https://www.ecb.europa.eu/euro/digital_euro/timeline/profuse/shared/pdf/ecb.derdgpr260702_Digital_euro_scheme_rulebook_v0.91.en.pdf) | PAR.01, adherence, placeholders |
| R10 | Rulebook v0.91 Annex A1 — testing, certification, approval | [PDF](https://www.ecb.europa.eu/euro/digital_euro/timeline/profuse/shared/pdf/ecb.derdgpr260702_Digital_euro_scheme_rulebook_v0.91_-_Annex_A1_-_Testing_certification_and_approval.en.pdf) | FE / E2E process |
| R11 | Preparation phase closing report (30 Oct 2025) | [https://www.ecb.europa.eu/euro/digital_euro/progress/html/ecb.deprp202510.en.html](https://www.ecb.europa.eu/euro/digital_euro/progress/html/ecb.deprp202510.en.html) | Architecture, DESP components, unfinished roll-out plan |
| R12 | Governing Council decision, 30 Oct 2025 | [https://www.ecb.europa.eu/press/pr/date/2025/html/ecb.pr251030~8c5b5beef0.en.html](https://www.ecb.europa.eu/press/pr/date/2025/html/ecb.pr251030~8c5b5beef0.en.html) | Technical-readiness phase |
| R13 | Pilot FAQ (updated 14 Jul 2026) | [https://www.ecb.europa.eu/euro/digital_euro/pilot/html/ecb.faq-digital-euro-pilot.en.html](https://www.ecb.europa.eu/euro/digital_euro/pilot/html/ecb.faq-digital-euro-pilot.en.html) | Closed cohort lessons; beta ≠ legal tender |
| R14 | Call for expression of interest (5 Mar 2026) | [PDF](https://www.ecb.europa.eu/euro/digital_euro/timeline/profuse/shared/pdf/ecb.dep260305_call_for_expression_of_interest.en.pdf) | ASPSP licence classes; selection logic (historical) |
| R15 | Pilot selection press release (14 Jul 2026) | [https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr260714~8cd07d9d45.en.html](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr260714~8cd07d9d45.en.html) | 36 PSPs; cohort is closed |
| R16 | How the digital euro would work | [https://www.ecb.europa.eu/euro/digital_euro/how-it-works/html/index.en.html](https://www.ecb.europa.eu/euro/digital_euro/how-it-works/html/index.en.html) | Journeys: fund, pay, offline, waterfall |
| R17 | Fit of the digital euro in the payment ecosystem (30 Oct 2025) | [PDF](https://www.ecb.europa.eu/euro/digital_euro/timeline/profuse/shared/pdf/ecb.deprep251030_digital_euro_fit_payment_ecosystem_report.en.pdf) | Compensation, acquiring, DEaaS |
| R18 | PSD2 (2015/2366), EMD2 (2009/110/EC), GDPR (2016/679), DORA (2022/2554), AMLR (2024/1624) | EUR-Lex | Binding stack **today** |
| R19 | PSR / PSD3 file | [EP Legislative Train](https://www.europarl.europa.eu/legislative-train/theme-economic-and-monetary-affairs-econ/file-revision-of-eu-rules-on-payment-services) | Formal adoption and application dates |
| R20 | TARGET Guidelines / future DESP legal documents | ECB TARGET pages; not yet a production DCA rulebook for digital euro | Direct vs indirect access mechanics |
| R21 | EBA Guidelines on outsourcing arrangements | [EBA](https://www.eba.europa.eu/) | TSP model |
| R22 | ECB DESP provider awards (2 Oct 2025) | [https://www.ecb.europa.eu/press/intro/news/html/ecb.mipnews251002.en.html](https://www.ecb.europa.eu/press/intro/news/html/ecb.mipnews251002.en.html) | Platform lots are **not** an open adjacent market |

**Watch cadence (planning):** Regulation and EP/Council pages — on every political event. Rulebook page and RDG updates — at each published version. Pilot FAQ — at each update during 2027–28. PSR/PSD3 — at formal adoption. Commission implementing acts and ECB holding-limit publications — before any product freeze.

---

## 11. Planning assumptions log

Explicit so they can be invalidated:

1. COM(2023) 369 remains a proposal; live distribution duties are not law.
2. The ECB will not decide issuance before the Regulation is adopted.
3. Rulebook v0.91 must not be implemented as if final.
4. An EMI that is an ASPSP will remain an eligible voluntary participant in the final scheme.
5. Indirect DESP DCA access will remain sufficient for an EMI.
6. The 2027 36-PSP pilot will not reopen to new entrants.
7. A 2029 issuance is possible only if legislation and an issuance decision both exist; it is not scheduled.
8. €3,000 is not a holding limit.
9. Offline AML limits will exist and will be set by the Commission, not by the wallet provider.
10. This document is not legal advice and does not create a go-live date.

---

*End of document. Next operational step if the venture proceeds-to-licence: instruct counsel on an EMI (ASPSP) pre-application in a euro-area home state, and open a DCA-sponsor discussion in parallel.*
