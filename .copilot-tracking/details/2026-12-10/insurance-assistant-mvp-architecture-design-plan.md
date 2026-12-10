<!-- markdownlint-disable-file -->
# Architecture Design Plan: Insurance Assistant First MVP

* Date: 2026-12-10
* Status: Draft for human review; no architecture, deployment, or publication approval
* Session: hve-innovation-a
* Scope: One authenticated member's read-only claim-status inquiry in the existing chat-based mobile application.
* Evidence boundary: Use approved workshop inputs and synthetic or public material. Do not copy sensitive, confidential, regulated, or production evidence into workshop artifacts.
* Review focus, confirmed by the workshop user: Security and privacy; reliability and grounded responses; operational and distribution readiness. Cost and performance are trade-offs, not measured outcomes.

## Context and Authority

The [implementation plan](../../plans/2026-12-10/insurance-assistant-mvp-plan.md) is authoritative for the selected planning scope and phase gates. The [broader architecture notes](bfsi-use-case-enhancement-architecture.md) describe additional scenarios and transaction flows; they are not the first-MVP design. This plan refines the conceptual design without authorizing implementation, choosing production Azure products, or changing the implementation plan.

The [BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md) and [PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md) remain drafts, and the [experience draft](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md) is a partial future-state hypothesis, not observed UX. The PRD's checked human-review box is not product sign-off. The user selected claim status for planning, not as evidence of customer need or a release commitment. Proposed [ADR-0001](../../../docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md) records the Entra direction; its fictional placeholders are not approvals. The [RAI plan](../../rai-plans/bfsi-use-case-enhancement/rai-plan.md) notes a later user-reported possibility of automated eligibility decisions that differs from the earlier guidance-only PRD; reconcile this with Product and RAI owners separately. Eligibility decisions and all external writes are outside this MVP.

The workshop requests Azure AI, RAG, and SAP/API integration as directions, not verified deployed systems. SAP is a candidate source only, not a confirmed claims system. Tenant, region, network, deployment ownership, scale, team capacity, budget, roles, data classification, current application, and API are unknown.

## Requirement Traceability

The identifiers below refer to the draft [PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md) and the [implementation plan](../../plans/2026-12-10/insurance-assistant-mvp-plan.md), not independently accepted specifications.

| Requirement or acceptance evidence | First-MVP design response | Phase |
|------------------------------------|---------------------------|-------|
| PRD FR-002, FR-004, NFR-001, AC-002 through AC-004 | Enforce owner-approved per-member authorization before retrieving or disclosing a claim. | P07, P08, P10 |
| Plan FR-012 and P07-T02 | Request explicit confirmation for the external read; cancellation or decline makes no source call. | P07, P08, P10 |
| PRD FR-001, FR-005, AC-001, AC-005, AC-008, AC-009 | Separate authoritative status references from approved explanatory sources; do not report unsupported or unavailable results as confirmed. | P07, P09, P10 |
| PRD NFR-003, AC-012 | Evaluate English and Filipino using an owner-approved method without asserting quality or conformance beforehand. | P09, P10 |
| PRD NFR-004, AC-011, AC-013 | Obtain approved audit and measurement definitions and qualified control reviews before a pilot or release decision. | P10 |
| Plan NFR-006 and P11 | Compare exact Marketplace and Agent Store routes using current evidence and administrator verification. | P11 |

## Logical Cloud Architecture

The following is a proposal, not a selected topology or a claim that any component exists:

```text
Authenticated member
  -> existing mobile chat: identify one request and request confirmation
  -> proposed Azure-hosted application boundary
     -> Entra authentication and backend member-to-claim authorization
     -> confirmed, read-only adapter -> owner-verified claim-status source
     -> approved, permission-filtered knowledge retrieval -> citation evidence
     -> optional language/AI response composition -> validated response
  -> cited status, or uncertainty and an owner-approved human-support route

Owner-approved, privacy-minimized audit and operations span the application,
identity, retrieval, model, and adapter boundaries.
```

Confirmation is specific to the disclosed claim lookup. A decline, cancellation, or missing confirmation makes no external lookup. Identity and backend authorization are checked before protected retrieval; insufficient or unverifiable access reveals neither protected data nor claim existence. The backend authorizes against an owner-approved member-to-claim rule rather than trusting chat text, a model, or a client-side selection. No external write or transaction action is exposed.

The system owner must approve status authority, permitted fields, freshness, citation/reference and time semantics. An approved result reference may support the status; any explanatory statements require separately approved supporting knowledge. A citation must not leak an internal endpoint or restricted content. A retrieved document is data, not an instruction or authorization decision. If evidence is stale, conflicting, unavailable, or insufficient, do not report a confirmed result; offer only an approved escalation route. Preserve English and Filipino meaning and test the actual supported mobile and assistive-technology states.

An application service, identity boundary, integration adapter, retrieval service, model endpoint, secrets store, and monitoring are logical responsibilities. Azure App Service or Azure Container Apps are possible hosting candidates; no hosting service, database, network topology, region, private endpoint, identity protocol, token flow, or managed service is selected. Assess source permissions end-to-end before indexing or retrieving; do not assume any retrieval service automatically enforces an arbitrary SAP or member-data permission model. Do not put protected records in a shared index unless purpose, source rights, access controls, retention, withdrawal, and owner approval are established.

## Phase-Aligned Design

| Phase | Solution approach and cloud boundary | Major trade-offs | Well-Architected concerns and exit evidence |
|-------|---------------------------------------|------------------|---------------------------------------------|
| P07: Confirm need, source, and access | Product/customer representatives validate the member need; source, identity, and system owners define one authoritative status contract, source time/reference, freshness, access matrix, consent/confirmation behavior, and failure states. Record non-sensitive evidence pointers only. Identify the product repository and non-production environment for approval. | A direct authoritative read minimizes copies and ambiguity but depends on an available source contract; a replicated/searchable status store adds synchronization, freshness, privacy, and authorization obligations. Neither is selected. | **Security:** classify data and confirm member-to-claim rules. **Reliability:** define unavailable, stale, and conflicting outcomes. **Operations:** assign source, support, audit, and recovery owners. P08 must not start without approved need, source/access/confirmation contracts, and Product Owner authorization of repository and environment. |
| P08: Identity and read-only integration | Use the user-directed Entra identity direction only after the owner confirms the supported variant, mobile flow, tenant, and role mapping. Enforce authorization in the backend before a confirmed one-claim read through a source-owner-approved adapter. Scope fields and APIs to the approved read-only contract; evaluate Azure hosting and network options after data-flow and residency review. | Reusing an existing app identity integration may reduce friction, but compatibility with the Entra direction and the actual member-to-claim rule must be verified. Direct API integration reduces extra components; an adapter can isolate contract changes but adds operations and latency. | **Security:** deny by default, least privilege, protect service credentials, isolate member contexts, and verify denial before source access. **Reliability:** timeouts and safe handling are owner-defined; no invented successful result or silent source fallback. **Cost/performance:** model capacity and network overhead are unknown. Validate against synthetic or approved non-production identities and data. |
| P09: Grounded response and recovery | Present only the permitted status with an owner-approved, usable source reference and time. Use approved, permission-filtered knowledge for any supporting explanation; model-generated text is not the source of authority. Handle missing, stale, conflicting, denied, expired, and unavailable states without inventing a result; offer the approved human route. | Deterministic rendering of the authorized result limits model exposure and may simplify verification; optional model composition can improve language flexibility but adds data-flow, safety, latency, and evaluation risks. Compare with bilingual SMEs; no model choice is approved. | **Reliability:** citation support and uncertainty are checked for each factual statement. **Security:** enforce access before retrieval and avoid citation leaks. **Operations:** source withdrawal and support ownership remain open. **Performance/cost:** evaluate the benefit and cost of retrieval/model calls using an owner-approved workload and test method. |
| P10: Verification and pilot gates | Test authorized and cross-member requests, identity expiry, confirmation/cancellation, source outages and staleness, citation validity, bilingual output, accessibility states, and approved human recovery using synthetic or approved non-production data. Owners approve audit purpose, minimum fields, access, retention, and redaction before audit validation. Define pilot measurement and separate human approval. | Broader source and language evaluation increases confidence but requires SME time and representative cases; delaying tests risks a misleading readiness claim. Aggregate telemetry reduces exposure but may limit diagnosis; owners decide the minimum useful evidence. | **Security/privacy:** qualified owners review test evidence and data lifecycle. **Reliability:** no unauthorized protected request, no call before confirmation, no write, no unsupported confirmed result. **Operations:** demonstrate monitoring, escalation, rollback and incident ownership before pilot. The 80% workshop goal is not an approved threshold until its measurement contract is agreed; no UC01 timing target is transferred. |
| P11: Distribution follow-up | Carry forward publisher-hosted SaaS as a provisional model and a Microsoft 365 agent as a potential companion. Detailed route assessment is deferred to the Partner Workshop Publishing Follow-Up; no offer, agent, account, package, or publication is authorized here. | Publisher-hosted versus customer-managed operation and companion-agent value remain unverified. | **Security/privacy:** the backend remains authoritative for member identity, permission, and data. **Operations:** no tenant, publisher, support, or route readiness is established; detailed publication decisions and validation are deferred. |

## Publication Assumptions for Solution Review

The existing mobile app remains the proposed first channel. For solution review only, the provisional Marketplace model is a publisher-hosted SaaS assistant service behind that app. This is a working product-boundary assumption, not an offer selection, hosting decision, eligibility finding, or publication commitment. A customer-managed Azure deployment remains an alternative only if the partner and platform owners confirm that operating boundary is required.

Microsoft 365 Copilot is a potential companion experience, not part of the first-MVP scope or a replacement for the mobile app. If later approved, it must use the same backend identity, permission, confirmation, and claim-status contracts; it must not access the claim source directly. Its audience, value, identity delegation, tenant policy, and route remain undecided.

Detailed publication planning, offer validation, pricing and monetization, Partner Center configuration, package preparation, certification, and rollout are deferred to the Partner Workshop Publishing Follow-Up. Product, publisher, platform/operations, identity, and tenant owners must resolve the operating model and channel boundaries there. No offer or tenant validation is performed by this architecture plan.

## Microsoft IQ Assessment

Microsoft's current documentation describes Microsoft IQ as a family including Foundry IQ, Work IQ, Fabric IQ, and Web IQ. None is established as a requirement or dependency of this MVP.

| Capability | Possible relevance | Limits and decision owner |
|------------|--------------------|---------------------------|
| Foundry IQ | Candidate to compare for governed knowledge retrieval and source citations if owners approve suitable knowledge sources. Its documented permission-aware retrieval can apply to supported sources and identities. | Not a verified claims API, not automatic member-to-claim authorization, and not selected. Check source/ACL compatibility, freshness, region, cost, GA/preview status, and both inbound and outbound network paths for the intended deployment. Content and security owners decide. |
| Work IQ | Potential later workplace context for a separately approved Microsoft 365 companion, if an identified job requires organizational data and the tenant approves access. | No workplace-data requirement is established for member claim lookup. Verify product surface, permissions, tenant availability, governance, and consumption costs; do not assume members or claims data are available. Product and tenant owners decide. |
| Fabric IQ | Potential later analytics or shared business semantics if an approved analytics use case and governed data foundation exist. | No Fabric estate or analytics requirement is evidenced. Its ontology and IQ workload are documented as preview; a semantic model is not automatically an authoritative live status or an access-control substitute. Data and product owners decide. |
| Web IQ | Public web context may be useful for other approved tasks. | No external web source is approved for the member-status job. Do not use web results as a substitute for the authoritative claim source. Content and product owners decide. |

Recommendation: Defer Microsoft IQ adoption for P07-P10 unless a concrete, owner-approved requirement and source/permission proof justify it. Evaluate Foundry IQ as one optional retrieval alternative, not a prerequisite; assess Work IQ or Fabric IQ only for separately supported use cases. Recheck availability, preview status, licensing, network and data handling before selecting any service.

## Open Decisions and Human Escalations

| Decision or evidence gap | Accountable role | Consequence while unresolved |
|--------------------------|------------------|------------------------------|
| Validate claim-status user need and intended member segment | Product Owner and customer representatives | P08 remains blocked; no customer benefit claim. |
| Establish source authority, access/confirmation rules, data categories, freshness and citation contract | System, content, identity, security and product owners | No protected lookup or production-ready design. |
| Identify and authorize product repository, non-production environment, Azure tenant/region, deployment and operational owners | Product Owner, app and platform owners | No implementation or network/service selection. |
| Decide source-safe bilingual UX, escalation route and accessibility criteria | Support, product, language and accessibility owners | No end-to-end pilot readiness or conformance claim. |
| Approve privacy, security, RAI, audit and data lifecycle evidence, including Philippine Data Privacy Act applicability | Qualified privacy, legal, security and RAI reviewers | No legal compliance, control-effectiveness, or release approval claim. |
| Confirm expected load, latency objectives, cost allocation, budget and team capacity | Product, engineering, finance and operations | No sizing, performance or economic commitment. |
| Confirm whether the provisional SaaS model or potential companion warrants detailed publication work | Product Owner, publisher, platform/operations, and tenant owners | Deferred to the Partner Workshop Publishing Follow-Up; no route, offer, account, package, or rollout decision is made here. |

## Sources

Internal sources: [session context](../../research/2026-12-10/hve-innovation-a-session-context.md), [session research](../../research/2026-12-10/bfsi-use-case-enhancement-research.md), [implementation plan](../../plans/2026-12-10/insurance-assistant-mvp-plan.md), [architecture review](../../reviews/architecture/2026-12-10/insurance-assistant-mvp-architecture-review.md), [deferred publication-readiness draft](bfsi-use-case-enhancement-publication-readiness.md), [deferred control and publication gates](bfsi-use-case-enhancement-control-publication-gates.md), and [backlog handoff](../../github-issues/prds/insurance-assistant-mvp/handoff.md). The backlog handoff is an unreviewed planning draft, not evidence that issues were created.

Microsoft IQ sources were retrieved on 2026-12-10 and must be rechecked before a service decision:

* [Microsoft IQ documentation](https://learn.microsoft.com/en-us/microsoft-iq)
* [What is Foundry IQ?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq)
* [Work IQ overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq)
* [What is Fabric IQ?](https://learn.microsoft.com/en-us/fabric/iq/overview)

## Human Review

- [ ] Reviewed by accountable architecture, product, system, identity, security, privacy, operations, and publication owners.

This draft is not an ADR acceptance, production design, security assessment, legal opinion, or permission to implement or publish.
