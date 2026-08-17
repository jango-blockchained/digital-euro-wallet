# Digital euro wallet

> [!WARNING]
> **Draft.** Planning documents only — not a product, not legal advice, and not an implementation.
> The digital euro is **not issued**. Draft scheme rulebook v0.91 is **non-binding** and must not be coded against as if it were live.
> Treat 2029 issuance as a working assumption, not a commitment.

[![status](https://img.shields.io/badge/status-draft-yellow)](docs/00-decisions.md)
[![licence path](https://img.shields.io/badge/licence-EMI%20ASPSP-lightgrey)](docs/01-licence-and-regulatory-path.md)
[![settlement](https://img.shields.io/badge/settlement-centralised%20ledger-lightgrey)](docs/06-architecture-and-roadmap.md)

Plans for a **licensed Eurosystem intermediary**: consumer wallet, merchant acquiring, paid conditional payments, and later technical outsourcing to other PSPs.

This is **not** a crypto wallet and **not** an ECB retail account. Settlement would be on a **centralised Eurosystem ledger**, not DLT. Basic consumer use would be **free**.

**Start here:** [docs/00-decisions.md](docs/00-decisions.md)

---

## What this company is

A euro-area **EMI** (account-servicing PSP) that joins the digital euro scheme as **distributing + acquiring**. Users get a wallet from us. We run KYC/AML and the customer interface. The Eurosystem issues and settles the liability under pseudonymous identifiers.

| Offering | Role | Who pays | When |
|---|---|---|---|
| [Consumer wallet](docs/02-wallet-service-plan.md) | Distributing PSP | Nobody (basic services) | After Regulation + issuance (working assumption 2029) |
| [Merchant acquiring](docs/03-merchant-acquiring.md) | Acquiring PSP | Merchant, capped MSC | Same window — the designed revenue path |
| [Conditional payments](docs/04-conditional-payments.md) | Private-layer VAS | Merchant / operator | After the free wallet is live |
| [Digital euro as a service](docs/05-deaas.md) | Technical service to other PSPs | Client PSP | Only after our own stack is certified |

The 2027 industry pilot is a **closed** 12-month exercise with 36 already-selected PSPs. This repo is a build toward **later scheme participation**, not a bid to join that cohort.

---

## Documents

| File | Contents |
|---|---|
| [docs/00-decisions.md](docs/00-decisions.md) | Company defaults and resolved conflicts |
| [docs/01-licence-and-regulatory-path.md](docs/01-licence-and-regulatory-path.md) | EMI vs PI vs CI, scheme adherence, AML, kill/wait/proceed |
| [docs/02-wallet-service-plan.md](docs/02-wallet-service-plan.md) | Journeys, DESP integration, offline, certification |
| [docs/03-merchant-acquiring.md](docs/03-merchant-acquiring.md) | SoftPOS + e/m-commerce, MSC, merchant ops |
| [docs/04-conditional-payments.md](docs/04-conditional-payments.md) | Reservation-of-funds VAS (not programmable money) |
| [docs/05-deaas.md](docs/05-deaas.md) | TSP catalogue for smaller PSPs |
| [docs/06-architecture-and-roadmap.md](docs/06-architecture-and-roadmap.md) | Platform, monorepo, 2026–2029 phases, first 90 days, scaffolding PRs |

Index: [docs/README.md](docs/README.md)

---

## Defaults (one screen)

- **Licence:** EMI as ASPSP, euro-area home state, indirect DESP dedicated cash account.
- **Channel:** Eurosystem app first. Own app + mandatory offline SDK later.
- **Money:** no consumer fee on basics; capped merchant service charge; then VAS.
- **Limits:** unpublished. Treat €3,000 as a test fixture. Fail closed if a limit is `unknown`.
- **Build now:** licence path, adapter ports + mocks, compliance OS, min-UX prototypes.
- **Do not build now:** live DESP clients, native apps, DLT, DEaaS sales, a 2027 pilot bid.

Full table: [docs/00-decisions.md](docs/00-decisions.md).

---

## First 90 days

Work that is **not** blocked on the Regulation. Detail in [docs/06-architecture-and-roadmap.md](docs/06-architecture-and-roadmap.md) §10–§12.

1. Instruct payments counsel; start the EMI (ASPSP) pre-application; open a DCA-sponsor discussion.
2. Scaffold the monorepo (PRs 00–17 in the architecture doc): contracts, DESP/ledger **ports and mocks**, holding-cap engine, compliance OS.
3. Prototype the published minimum-UX journeys. Label them prototypes, not a product.
4. Hard stop: no generated client from rulebook v0.91, no app-store build, no “beta digital euro” branding.

---

## Official spine (external)

| Phase | When | Meaning |
|---|---|---|
| Preparation | Nov 2023 – Oct 2025 | Closed |
| Technical readiness | After Oct 2025 | DESP lots awarded; contingent build |
| Regulation | Still a proposal as of the sources used | Hard gate for issuance |
| Closed pilot | Mid / H2 2027, 12 months | 36 PSPs. Not us |
| Possible first issuance | During 2029 | First moment a legal-tender wallet can exist |

Issuance is a Governing Council decision **after** the Regulation is adopted.

Primary sources: [ECB digital euro](https://www.ecb.europa.eu/euro/digital_euro/html/index.en.html) · [Commission digital euro FAQ](https://finance.ec.europa.eu/digital-finance/digital-euro/frequently-asked-questions-digital-euro-and-legal-tender-cash_en)

---

## Disclaimer

Planning sketch for a possible future scheme role. Not legal, regulatory, or investment advice. Not affiliated with the ECB, the Eurosystem, or the European Commission.

## License

[MIT](LICENSE)
