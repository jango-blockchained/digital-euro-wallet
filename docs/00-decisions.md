# Company-level decisions

> **Draft.** Planning document. Not legal advice. Not an implementation spec.

**Status:** canonical for this repo. Where a sister document disagrees, this file wins.

Sister plans were written in parallel. Two offering-local recommendations conflict with the umbrella. They stay in those files as *offering analysis*; they are not the company default.

---

## Default company

One licensed **dual-role ASPSP** (distribute + acquire) in a euro-area home state.

| Item | Default | Alternative (documented, not default) |
|---|---|---|
| Legal form | **EMI** authorised as an ASPSP | PI if acquiring-only with a partner-owned linked account; CI if deposits, credit, or own TARGET/DCA are required |
| Home state | Euro-area Member State; passport the rest of the euro area | Non-euro home state is out of scope |
| DESP cash account | **Indirect** via a sponsor credit institution | Direct DCA is a CI path |
| Scheme roles | **Distributing + acquiring** | Distribute-only (cost centre) or acquire-only (merchant processor) |
| Consumer channel (first certified surface) | **Eurosystem app** | Own app + official SDK + **mandatory** offline SDK — later, gated |
| Monetisation | Basic consumer use **free**. Charge merchants a **capped** MSC (amount unpublished). Then paid VAS. | Do not invent MSC or holding-cap numbers |
| VAS | After issuance, on reservation-of-funds. MVP: shopping delivery-confirm + mobility tap-and-go | Not programmable money. B2B deferred |
| DEaaS | **Phase D**, after our own production is certified | Unlicensed TSP / DEaaS-first is a valid *other* company, not this one |
| Settlement | Centralised Eurosystem ledger + DESP REST | Not DLT, not ECB retail accounts |
| 2027 pilot | Closed 36-PSP cohort. Watch only | Not a join path |
| Rulebook v0.91 | Watch. Do not implement as frozen | Production clients only from official sandbox/spec after the Regulation |
| Holding cap / offline AML limits | Config. `unknown` is valid. Enforce fails closed | €3,000 is a test fixture only |

---

## Conflicts resolved

| Topic | Offering-local view | Company default | Why |
|---|---|---|---|
| Front end | [02](02-wallet-service-plan.md) prefers own app + SDKs as the primary surface. [04](04-conditional-payments.md) needs own-app for VAS screens. | **Eurosystem app first** ([06](06-architecture-and-roadmap.md) D3). Own-app is a Stage C add-on, required before VAS UX that the official app will not host. | Own-app forces the offline SDK, min-UX, and a larger FE certification surface. That is a later differentiator, not the licence-clock path. |
| Company shape | [05](05-deaas.md) recommends lead-with-DEaaS as an unlicensed TSP. | **Licence-first dual-role EMI.** DEaaS is Phase D on the same adapters. | The original product is a wallet. The scheme seat is the scarce asset. DEaaS without a licence is a consultancy that must rent DESP access. Keep 05 as the playbook *if* the venture refuses a licence. |
| Licence type | [06](06-architecture-and-roadmap.md) left PI vs EMI open (Q1). | **EMI** ([01](01-licence-and-regulatory-path.md)). | EMI can own the linked funding account for waterfall without a bank licence. PI needs someone else’s account. |

---

## What not to do

1. Do not settle on DLT or open ECB retail accounts.
2. Do not bid for the 2027 closed pilot.
3. Do not generate production DESP clients from draft rulebook v0.91.
4. Do not hard-code a €3,000 holding cap or any offline AML amount.
5. Do not charge for basic consumer wallet functions.
6. Do not build programmable money (voucher-like restricted euros).
7. Do not sell DEaaS as if this company won a DESP lot (those five lots are awarded).
8. Do not start Android/iOS own-app or secure-element work in the first 90 days.

---

## Read order

1. This file
2. [01 — Licence and regulatory path](01-licence-and-regulatory-path.md)
3. [06 — Architecture and roadmap](06-architecture-and-roadmap.md) (first 90 days and scaffolding PRs)
4. Offering plans as needed: [02 wallet](02-wallet-service-plan.md) · [03 acquiring](03-merchant-acquiring.md) · [04 VAS](04-conditional-payments.md) · [05 DEaaS](05-deaas.md)
