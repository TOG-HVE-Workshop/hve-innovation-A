<!-- markdownlint-disable-file -->
# Architecture Review Record: Insurance Assistant MVP

## Review Identity and Confirmed Scope

* Review slug: insurance-assistant-mvp
* Review date: 2026-12-10
* System or decision under review: The proposed, authenticated, read-only claim-status assistant in the existing mobile application.
* Confirmed focus areas: Security and privacy; reliability and grounded responses; operational and distribution readiness. Cost and performance are considered as trade-offs.
* Review participants and decision owners: Workshop user confirmed scope. Product, source-system, identity, security, privacy, operations, and publishing owners remain unidentified.
* Status: Draft assessment complete; qualified human review and decisions pending.

## Evidence Sources and Research Artifacts

| Evidence ID | Source or artifact | Evidence state | Review use |
|-------------|--------------------|----------------|------------|
| E1 | .copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md | Workshop context; draft | Session, output roots, and evidence boundary |
| E2 | .copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md | Planning artifact; P07-P11 not completed | Scope, sequencing, and gates |
| E3 | .copilot-tracking/brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md; .copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md | Draft requirements; PRD human-review box checked, no release sign-off established | User job and requirements |
| E4 | .copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md; .copilot-tracking/rai-plans/bfsi-use-case-enhancement/rai-plan.md | Draft UX and RAI planning; no verified control effectiveness | Experience, human escalation, and scope conflict |
| E5 | docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md | Proposed, not accepted; named people are fictional | Identity direction and unresolved implementation choices |
| E6 | .copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-publication-readiness.md; .copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-control-publication-gates.md | Provisional planning, account and tenant states unverified | Publication and ownership gaps |
| E7 | Microsoft IQ documentation, https://learn.microsoft.com/en-us/microsoft-iq; What is Foundry IQ?, https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq; Work IQ overview, https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq; What is Fabric IQ?, https://learn.microsoft.com/en-us/fabric/iq/overview | Microsoft documentation retrieved 2026-12-10; configuration and availability unverified | IQ fit and permission limits |
| E8 | Microsoft publishing guide by offer type, https://learn.microsoft.com/en-us/partner-center/marketplace-offers/publisher-guide-by-offer-type; plugin publishing, https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish; plugin authentication, https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication; Agent Store validation, https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/review-copilot-validation-guidelines | Microsoft documentation retrieved 2026-12-10; exact route, package, account, and tenant unverified | Candidate distribution and integration obligations |
| E9 | .copilot-tracking/details/2026-12-10/insurance-assistant-mvp-architecture-design-plan.md | Proposed design for human review | Phase-by-phase architecture and review recommendations |

## Context, Constraints, and Assumptions

| ID | Type | Statement | Evidence IDs | Status or owner |
|----|------|-----------|--------------|-----------------|
| CTX-1 | Confirmed planning direction | One authenticated member's read-only claim-status chat, with confirmation before an external read. | E2 | Product and source owners still need to validate need and contracts. |
| CTX-2 | Constraint | Workshop artifacts use approved inputs and synthetic or public evidence; no sensitive or production data is copied here. | E1 | Applies throughout the review. |
| CTX-3 | Assumption | An existing mobile app and Azure AI/RAG and SAP/API directions were supplied for workshop planning; no source authority or deployment is verified. | E2, E3 | Product, app and source owners to verify. |
| CTX-4 | Constraint | Entra is a user-directed proposed identity direction, not an accepted protocol, tenant, or implementation. | E5 | Identity and app owners to review ADR. |
| CTX-5 | Unknown | Scale, operating maturity, budget, authoritative claim source, source permissions and account/tenant feasibility are not established. | E2, E6 | Relevant product, engineering and administrator owners. |

## Pillar Findings and Non-Findings

| Focus area or pillar | Disposition | Evidence IDs | Finding, non-finding, or unassessed limit | Priority |
|----------------------|-------------|--------------|-------------------------------------------|----------|
| Security and privacy | Finding | E1, E2, E5 | Member-to-claim authorization, data classification and retention are not evidenced. Identity alone or a model response cannot authorize access. Confirmation and backend checks must precede the external read; require qualified security and privacy review. | High |
| Reliability and grounded responses | Finding | E2, E3, E4 | Source authority, freshness, citation semantics and support route are unverified. Distinguish dynamic claim-result evidence from knowledge citations and avoid a confirmed answer when evidence is unavailable, stale or conflicting. | High |
| Operational and distribution readiness | Finding | E2, E6, E8 | Product repository, operational owners, publisher/tenant state and exact distribution route remain unknown; a listing or installation would not establish entitlement or backend access. | High |
| Cost optimization | Unassessed | E2, E6 | No workload, costing, pricing, or operating model supports a cost estimate or service choice. | Not applicable |
| Performance efficiency | Unassessed | E2, E3 | No claim-status latency objective or load profile is approved; the public-inquiry target must not be transferred. | Not applicable |

## Options, Drivers, Trade-Offs, and Research Recommendation

### Decision Drivers

* Preserve source authority, member-specific access, confirmation, evidence, and safe recovery for one read-only job.
* Keep operational complexity, service costs, and distribution commitments proportionate to validated needs.

### Candidate Options

| Option | Benefits | Trade-offs | Evidence IDs | Current disposition |
|--------|----------|------------|--------------|---------------------|
| Source-owner-verified live read through a limited adapter | Avoids treating a stale copy as the authority; isolates the application from the source contract. | Depends on a verified available API, member authorization, freshness and operations. | E2, E9 | Conditional working direction; not a selected product or approved design. |
| Replicated/indexed claim status | May serve retrieval and decouple source availability. | Adds synchronization, source freshness, storage, privacy, access and deletion risks. | E2, E9 | Deferred; no evidence or approval for a replica. |
| Deterministic status presentation with optional separate knowledge retrieval | Source attribution and permitted output can be more directly checked. | May limit language flexibility; citations and translations still need owner validation. | E2, E3, E9 | Candidate pending evaluation. |
| Model-composed response with approved retrieval | May improve natural bilingual interaction. | Adds model data handling, hallucination, safety, latency and evaluation risks. | E2, E3, E9 | Candidate only; not selected. |
| Mobile-only delivery versus optional Microsoft 365 companion | Mobile is the supplied channel; a companion could support a different verified audience. | Companion requires its own need, package, identity, integration, governance and support. | E3, E6, E8 | Mobile is current scope; companion deferred. |
| Managed Application versus publisher-hosted SaaS | Distinct candidate operational and deployment models for future publication. | Customer deployment/management and publisher-hosted fulfillment impose different obligations; fit and commercial feasibility are unknown. | E6, E8 | Both open; no offer selected. |
| Foundry IQ versus other approved retrieval | May offer supported-source knowledge retrieval and citations. | Availability, source permissions, network, preview status and cost require proof; it does not authorize a claim. | E7, E9 | Optional comparison; adoption deferred. |

### Research Recommendation

* Recommendation: Keep the one-job read-only scope and gate integration on the verified customer need, source/access/confirmation contracts, and authorized repository and non-production environment. Evaluate publication and IQ options only against an approved use case and current route-specific evidence.
* Evidence IDs: E2, E6, E7, E8, E9
* Confidence: Moderate in the planning direction; low in any specific deployment or distribution selection.
* Rejected-alternative rationale: No candidate has been finally rejected. A copied status index, public agent or particular IQ service cannot be justified or selected from current evidence.
* Unresolved trade-offs: Source availability versus replication; model flexibility versus validation; future distribution reach versus ownership, access and cost.

## Reviewer Disposition

| Recommendation or field | Disposition | Rationale | Decision owner |
|-------------------------|-------------|-----------|----------------|
| Retain gated, confirmed read-only scope | Revised | The user selected this job for planning, but evidence and integration authorization remain prerequisites, not approvals. | Product and system owners |
| Use Entra for member access | Deferred | Direction is user-stated; ADR acceptance and the supported identity integration remain open. | Identity and architecture owners |
| Select a claims source, hosting or AI service | Deferred | Source authority, integration contract, operating constraints and product fit are unverified. | Source, engineering and product owners |
| Select a Microsoft IQ component | Deferred | No component is required by the evidence; supported source/permission and operational fit need evaluation. | Content, identity and platform owners |
| Choose Marketplace or Agent Store distribution | Deferred | No approved companion requirement, exact offer/package, account or tenant feasibility exists. | Product, publisher and tenant owners |

These are review recommendations, not human acceptance or authority to implement.

## Recommendations and Priorities

| Priority | Recommendation | Evidence IDs | Owner | Next action |
|----------|----------------|--------------|-------|-------------|
| High | Verify job need and source/access/confirmation contracts before P08. | E2, E3 | Product and source owners | Record approved, non-sensitive evidence pointers and obtain repository/environment authorization. |
| High | Design denial, evidence freshness, citations and escalation with domain owners. | E2, E4, E9 | Security, privacy, content and support owners | Define contracts and synthetic test cases; escalate detailed security assessment to security planning. |
| High | Resolve the wider automated-eligibility discrepancy separately from the MVP. | E3, E4 | Product and RAI owners | Reconcile the drafts; keep automated decisions out of this scope. |
| Medium | Compare source-safe response composition and service options only after contracts and constraints are known. | E2, E7, E9 | Engineering and content owners | Evaluate supported permissions, bilingual quality, cost, latency and operational fit. |
| Medium | Maintain a provisional distribution route assessment. | E6, E8, E9 | Product, publisher and tenant owners | Verify exact offer, surface, package, support and account/tenant conditions before a publication decision. |

## Escalations and Human Decision Owners

| Escalation | Why human judgment is required | Decision owner | Required evidence or action |
|------------|--------------------------------|----------------|-----------------------------|
| Product and user need | Workshop hypotheses are not observed demand or budget authorization. | Product Owner and customer representatives | Approved need evidence and scope decision. |
| Source and identity access | Owners must authorize the actual system contract and member mapping. | Source, identity, app and security owners | Verified source, confirmation, access and non-production environment. |
| Privacy, RAI and security | Legal interpretation and control effectiveness require qualified independent review. | Privacy counsel, security and RAI owners | Data flow, risk assessment, test evidence and disposition of eligibility discrepancy. |
| Operations and economics | Workload, support, capacity and cost ownership affect funding and reliability. | Operations, engineering, product and finance owners | Sizing assumptions, support route, cost evidence and budget decision. |
| Publication | Account capabilities and product-specific routes cannot be inferred from public guidance. | Publisher and tenant administrators, product owner | Partner Center and tenant checks, exact package/offer, qualified reviews and support arrangements. |

## ADR Links

| Significant decision | ADR path | Status | Authority note |
|----------------------|----------|--------|----------------|
| Microsoft Entra direction for authenticated member access | docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md | Proposed; human acceptance pending | The ADR and its accountable human decision owner remain authoritative; fictional names are not approvals. |
| Source, integration, deployment, and publication choices | No ADR selected | Open | When owners make a significant choice, assess ADR need and record their decision without treating this review as acceptance. |

## Limits and Unassessed Areas

* This is a conceptual review, not a penetration test, privacy/legal assessment, compliance determination, production-readiness review, or certification.
* Existing requirements and experience artifacts remain drafts; no source system, tenant, application repository, budget, or operational controls were independently verified.
* No implementation, deployment, account configuration, publication, or backlog mutation was performed.
* Microsoft documentation and preview status can change; revalidate the exact route, source, permission, and tenant state before relying on them.
* The design plan is .copilot-tracking/details/2026-12-10/insurance-assistant-mvp-architecture-design-plan.md; it does not supersede the implementation plan or proposed ADR.

## Human Review

- [ ] Reviewed by accountable architecture, product, source, identity, security, privacy, operations, and publication owners.
