<!-- markdownlint-disable-file -->
# Shared Solution Monetization Plan: Insurance Assistant

* Session: hve-innovation-a
* Date: 2026-12-10
* Status: Draft for Product Manager and human review; commercial decisions not ready.
* Scope: First-MVP publication dependencies only. No pricing, transaction, account configuration, or publication is authorized.

## Product and Offer Boundary

The current product hypothesis is an authenticated, read-only claim-status chat in an existing mobile application. Customer need, buyer, market, value, and an external sales route are not verified. A Microsoft 365 Copilot agent is an optional, separately justified companion, not part of the current mobile MVP. The [publication readiness notes](bfsi-use-case-enhancement-publication-readiness.md) preserve the workshop's Managed Application candidate and comparison with SaaS; neither is selected.

No evidence supports an offer package, price, price-test range, currency, billing unit, term, commitment, payment schedule, public checkout, private offer, or services proposal. Treat all as unknown, not zero. The Product Manager must first establish the buyer, audience, customer value, product boundary, distribution model, and market before recommending a package or evaluating evidence-backed price references.

## Cost and Purchase Boundaries

| Component | Payer, unit, price, term, and purchase route | Owner and unresolved evidence |
|-----------|---------------------------------------------|-------------------------------|
| Publisher product and technology | Unknown; include engineering, hosting, AI, data, licenses, and maintenance if applicable. | Engineering and finance: determine deployment, usage, estimates, and allocation without double counting. |
| Delivery and operations | Unknown; support, onboarding, integration, training, incidents, and monitoring may differ by route. | Operations and product: define included support and any separately scoped services with acceptance terms. |
| Governance and risk | Unknown; qualified security, privacy, accessibility, RAI, legal, and other reviews require ownership. | Domain owners and finance: identify applicable work and costs. |
| Commercial and finance | Unknown; verify applicable fees, sales costs, agreement, payment and tax obligations. | Publisher administrator, finance, counsel and qualified local tax advisers: verify the exact offer and market. |
| Customer Azure infrastructure | Unknown; separate customer-paid Azure usage from publisher revenue and expenses. | Customer and platform owners: confirm deployment and payer if a customer-deployed offer is proposed. |
| Copilot and agent prerequisites | Unknown and conditional on a separate companion; distinguish existing licenses from new charges. | Agent and tenant owners: verify license, capacity, availability, and backend costs for the exact route. |

No customer total, margin, break-even, or return is calculable from the current evidence. A Managed Application management charge, if applicable, is not assumed to cover software/IP, infrastructure, or add-ons. A SaaS backend, agent installation, and Marketplace listing are not themselves proof of a paid entitlement.

## Decisions and Review Gates

| Pending decision | Accountable role | Evidence or action |
|------------------|------------------|--------------------|
| Package, buyer and sales channel | Product Manager and business owner | Validate the user job and buyer value; decide mobile-only versus separately approved companion, market and route. |
| Hosting and cost model | Engineering, operations and finance | Compare publisher-hosted SaaS with a customer-deployed Managed Application only if the product fits; establish scope, payer, usage, support and costs. |
| Price and billing | Product Manager, finance and publisher administrator | Obtain relevant dated references and account-specific offer options; propose units, price and terms only when evidence supports them. |
| Agent entitlement and purchase-to-access | Agent, backend and tenant owners | If a paid companion is selected, verify supported purchase and licensing flow; enforce entitlement in the backend with tested revocation and outage behavior. |
| Agreements, IP, privacy and tax | Counsel, publisher administrator, finance and qualified tax/accounting advisers | Review exact markets, legal terms and responsibilities; keep confidential account and financial information in approved systems. |
| Public and private terms, services, pilot and release | Product, sales, support, finance and publisher owners | Verify applicable checkout/private-offer routes and scope service deliverables; approve representative lifecycle testing and human release decisions. |

## Sources and Handoff

* [MVP architecture design plan](insurance-assistant-mvp-architecture-design-plan.md) and [implementation plan](../../plans/2026-12-10/insurance-assistant-mvp-plan.md)
* [Publishing guide by offer type](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/publisher-guide-by-offer-type), retrieved 2026-12-10
* [Plan a SaaS offer](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/plan-saas-offer), retrieved 2026-12-10

Recheck current Microsoft guidance for the chosen offer and account. A Product Manager should review this saved shared plan when a commercial route is being considered; unresolved data and approvals remain Not ready.

- [ ] Reviewed by the Product Manager and accountable commercial, engineering, finance, legal, and publication owners.
