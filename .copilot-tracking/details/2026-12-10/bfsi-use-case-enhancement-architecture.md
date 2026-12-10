<!-- markdownlint-disable-file -->
---
title: "Conceptual Architecture: BFSI Use-Case Enhancement"
description: "Evidence-bounded conceptual architecture and data-flow draft for the partner workshop"
status: "Draft - human review required"
---

# Conceptual Architecture: BFSI Use-Case Enhancement

| Field | Value |
|-------|-------|
| Workshop task | P04-T01 |
| Status | Draft - human review required |
| Scope | Conceptual architecture and data flows for the local partner workshop |
| Evidence boundary | Use approved workshop inputs and synthetic or public material only. No sensitive, confidential, regulated, or production evidence is copied here. |
| Architecture authority | This is a working hypothesis, not a selected or verified production design. |

## Context and Evidence

For the user-selected first MVP, the [implementation plan](../../plans/2026-12-10/insurance-assistant-mvp-plan.md) is the scope and phase authority. The [phase-aligned architecture design plan](insurance-assistant-mvp-architecture-design-plan.md) refines it. The broader public, eligibility, and transaction flows below remain workshop hypotheses and are outside that read-only claim-status MVP. The MVP requires explicit confirmation before its external read.

See the [Insurance Assistant MVP architecture diagram](insurance-assistant-mvp-architecture-diagram.md) for the planned system context, conceptual container split, component dependencies, and documented trust boundaries. Ownership, actual deployable units, integrations, and hosting remain unverified; the diagram is for human review.

The user brief proposes an existing mobile application, English and Filipino interaction, approved knowledge with citations, Azure AI services, retrieval-augmented generation (RAG), and API integration with an existing SAP application. The seven scenarios and target values are approved for workshop planning only. No customer identity, production API, identity provider, data model, Azure service, deployment model, operating profile, or control effectiveness is independently verified.

The design keeps public information separate from member-specific information. Member data and supported transactions require server-side authentication and authorization against owner-approved rules and verified APIs. The prototype is not an implementation or source of production behavior.

## Conceptual Data-Flow Diagram

```mermaid
flowchart LR
  subgraph UserBoundary["User and mobile-app boundary"]
    Public["Public user"]
    Member["Member"]
    Mobile["Existing mobile app<br/>owner, platforms, and routes TBD"]
    Preview["Transaction preview"]
    Public --> Mobile
    Member --> Mobile
  end

  subgraph ProposedAzure["Proposed Azure service boundary<br/>subscription, tenant, region, and topology TBD"]
    Entry["API entry point<br/>service selection TBD"]
    Orchestrator["Conversation and API orchestration"]
    Identity["Identity and server-side authorization<br/>provider and role rules TBD"]
    Retrieval["Approved-source retrieval"]
    Corpus["Versioned knowledge corpus<br/>public/member labels and approval state"]
    Model["Azure AI services<br/>model and safety settings TBD"]
    Adapter["SAP/API adapter<br/>contract and authority TBD"]
    Secrets["Protected configuration and secrets<br/>service and access policy TBD"]
    Telemetry["Privacy-minimized monitoring and audit<br/>event fields, access, and retention TBD"]
    Safe["Uncertainty, denial, failure, and escalation response"]
  end

  subgraph PartnerBoundary["Partner-controlled systems and people"]
    ContentOwners["Knowledge owners and approval process"]
    SAP["Existing SAP application and owner-approved APIs"]
    Operations["Support and service operations"]
  end

  Mobile --> Entry --> Orchestrator
  Orchestrator --> Identity
  Identity -->|authorized member request only| Orchestrator
  Orchestrator -->|public or authorized query| Retrieval
  ContentOwners -->|reviewed and versioned content| Corpus
  Retrieval --> Corpus
  Retrieval --> Model
  Model -->|answer candidate with retrieved context| Orchestrator
  Orchestrator -->|grounded answer with citation or uncertainty| Mobile
  Orchestrator -->|eligible member lookup| Adapter
  Adapter <-->|verified API contract only| SAP
  Orchestrator --> Preview
  Preview -->|explicit member confirmation; recheck authorization| Adapter
  Orchestrator -->|unsupported, denied, unavailable, or unverified| Safe
  Identity --> Telemetry
  Orchestrator --> Telemetry
  Adapter --> Telemetry
  Telemetry --> Operations
  Secrets -.->|least-privilege service access| Adapter

  classDef undecided stroke-dasharray: 5 5;
  class Entry,Identity,Model,Adapter,Secrets,Telemetry undecided;
```

Dashed-border components represent decisions or configurations that remain unverified. The diagram does not select Azure products, establish a network or tenant boundary, or imply that an API or publication route exists.

## Proposed Request and Data Flows

### Public knowledge inquiry

1. A public user submits an in-scope question through the existing mobile app.
2. The service treats the request as public and does not invoke member-data APIs.
3. Retrieval is limited to currently approved, public-labeled knowledge items. The corpus must retain source identity, owner approval, version, freshness status, and a citation path.
4. Azure AI services receive only the request and permitted retrieved context under owner-approved safety settings. The response includes a citation or states that the answer cannot be verified; it does not invent service facts.
5. If no eligible source is available, the flow uses a safe limitation or escalation response rather than an unsupported factual answer.

### Authenticated member inquiry

1. The user authenticates through a partner-approved identity provider. The provider, session rules, and account-recovery flow are unknown.
2. The backend—not the mobile UI or model prompt alone—checks the user's role and authorization for the requested data category and action.
3. The backend requests only the necessary fields from a verified, owner-approved SAP/API contract, binds the response to the authenticated member, and rejects mismatched, stale, or unverified results.
4. The service returns only the information authorized for that request. Public-user flows and denied or expired sessions reveal no member data.

### Supported transaction

1. The authorized backend prepares an action and displays its material details for member review.
2. No transaction is initiated before explicit confirmation. On confirmation, the backend rechecks authorization, validates the request, and applies idempotency or equivalent duplicate-prevention behavior.
3. The assistant reports completion only after an authoritative backend result. Cancellation, denial, timeout, or uncertain status does not become a success-shaped response; the user receives a clear status and approved recovery or escalation route.
4. The supported action list, confirmation contract, idempotency mechanism, and authoritative result source require system-owner definition.

### Knowledge ingestion and governance

1. Content owners identify the approved public and member knowledge sources, classification, permissions, source-of-truth owner, and freshness expectations.
2. A governed process versions, reviews, and approves content before indexing; retrieval filters enforce approval and audience labels.
3. Citation resolution, stale-content behavior, revocation, re-indexing, and audit evidence require owner-defined rules and tests.
4. No production content is included in this workshop artifact.

### Observability and failure handling

* Record only the minimum owner-approved events needed for operational monitoring, security investigation, audit, and metric calculation. Prompt text, personal data, tokens, and unnecessary member values must not be copied into telemetry by default.
* Define event access, redaction, retention, integrity, alert thresholds, service ownership, incident response, and deletion with qualified privacy, security, and operations owners.
* Fail closed for authorization and transaction paths. On model, retrieval, identity, or SAP/API failure, state the limitation, suppress unverified or unauthorized data, and offer an approved retry or human-escalation path.
* The workshop has no measured availability, recovery, volume, latency, or capacity evidence. The UC01 five-second target and proposed p95 interpretation remain unapproved measurement inputs.

## Component-to-Requirement Traceability

| Conceptual component or boundary | Requirement coverage | Evidence and unresolved design work |
|----------------------------------|----------------------|-------------------------------------|
| Mobile app and conversation orchestration | FR-001, FR-003, FR-005 | Existing app and user-stated scope; app owner, platforms, routing, and service contract are unknown. |
| Approved knowledge corpus and retrieval | FR-001, FR-005; AC-001, AC-008, AC-009; NFR-003 | Approved sources, content owners, approval/freshness rules, citation contract, and versioned bilingual evaluation set are not supplied. |
| Azure AI services | FR-001, FR-005; NFR-003 | User-stated direction only; model, region, configuration, safety evaluation, and operational profile are undecided. |
| Identity and authorization boundary | FR-002, FR-004; AC-002, AC-003, AC-004; NFR-001 | Identity provider, role/data matrix, session rules, enforcement points, and negative-test evidence require partner and security-owner validation. |
| SAP/API adapter | FR-002, FR-003, FR-004; AC-003, AC-005, AC-007 | SAP is user-stated; product/API, contract, availability, system-of-record authority, data fields, permissions, and owner are unverified. |
| Transaction preview and confirmation | FR-004; AC-006, AC-007 | Supported action, duplicate prevention, reauthorization, backend confirmation, cancellation, and recovery contracts are open. |
| Safe failure and escalation | FR-001, FR-002, FR-004, FR-005; AC-004, AC-005, AC-009 | Required behavior is in the draft; accountable human routes, availability, and operational service levels are unknown. |
| Monitoring, audit, and metric instrumentation | NFR-001, NFR-002, NFR-004; AC-010, AC-011, AC-013 | Event schema, data access, redaction, retention, measurement sources, owners, and approved timing/metric definitions are open. |
| Content and service operations | FR-005; NFR-001, NFR-004; AC-008, AC-011, AC-013 | Named owners, governance workflow, freshness service level, and escalation/runbook evidence are missing. |

The referenced PRD acceptance criteria remain `Not Started`; this architecture draft does not claim that they are implemented or passed.

## First-MVP Boundary and Solution Contracts

The first-MVP boundary is one authenticated member's read-only claim-status lookup through the existing chat-based mobile application. An external lookup requires explicit user confirmation and backend authorization. The response must be grounded in an owner-verified source, cite its evidence, state uncertainty, and use an approved human-escalation route. Public inquiries, eligibility decisions, and external writes are outside this MVP. Selecting claim status for planning does not validate customer need.

| Area | Solution-review contract | Unresolved details and accountable owner |
|------|--------------------------|------------------------------------------|
| Product and channel | The existing mobile app remains the proposed first interface; the assistant service is a logical backend boundary. | Customer and app identity, app owner, backend ownership, and app-to-service interface are unverified. Product Owner and mobile-app/service owners. |
| Marketplace model | Provisional solution-review assumption: a publisher-hosted SaaS assistant service supports the existing mobile app. This frames the service boundary only; it is not an offer selection, hosting decision, or publication commitment. | Whether the operating model is publisher-hosted or customer-managed remains open. Product Owner, platform/operations owner, and publisher owner. |
| Claim-status API | After confirmation and authorization, the backend makes one read-only, member-bound claim-status request to an owner-verified source. Return only permitted status information and source reference/time or freshness details if the source contract defines them. | Source authority, endpoint, protocol, schema/version, permitted fields, status semantics, freshness, and error behavior are unknown. Claim-source/API owner and integration owner. |
| Identity | Microsoft Entra is the user-directed identity choice; the backend must validate the authenticated member before protected retrieval. | Tenant, Entra product/variant, sign-in and token flow, application registration, session behavior, and member mapping are not verified. Identity and mobile-app owners. |
| Permission | The backend enforces an owner-approved member-to-claim authorization rule before the source request, uses only necessary fields, and fails closed. Denial must not reveal claim existence or protected information. | Roles, claim relationship rules, data/action matrix, and denial/expiry contract are not defined. Product Owner, claim-source owner, and identity/security owners. |
| Knowledge, data, and AI | Explanatory statements use approved, permission-filtered knowledge and citations. Any claim-status source must be owner-verified and authoritative; none is identified yet. Member data is minimized and production evidence stays outside workshop artifacts. Model-based composition is optional. | Knowledge sources, citation/freshness rules, retention, telemetry fields/access, and model data flows are not approved. No claim-data-to-model flow is assumed. Content, privacy, security, AI, and operations owners. |
| Potential Microsoft 365 companion | A Microsoft 365 Copilot agent is a possible separate companion experience, not part of the MVP. If later approved, it must use the same backend authorization and claim-status contract rather than access the claim source directly. | Audience, value, supported agent type, identity delegation, tenant policy, and route are unresolved. Product, agent, identity, and tenant owners. |
| Hosting and operation | Azure hosting remains a proposed direction, not a deployment topology; no service, tenant, region, network, or hosting owner is selected. | Publisher/customer boundary, tenant isolation, data residency, support, recovery, and service ownership require owner decisions. Platform, privacy/security, and operations owners. |

No endpoint, protocol, production identity flow, deployment topology, or named accountable individual is established by the available evidence. Owner entries above are role-based responsibilities, not assigned people or approvals.

## Role-Plan Alignment and Provisional Publication Inputs

| Plan phase | Architecture contribution |
|-------------|---------------------------|
| P01: SME context | Preserve user-provided service scope and evidence limits; do not infer customer identity, measured value, or API authority. |
| P02: Product Management | Map the five functional and four non-functional requirements to conceptual components and preserve the proposed metrics as unmeasured goals. |
| P03: Design | Support the public/member boundary, bilingual uncertainty, requested-field-only member results, explicit transaction review, safe failure, and escalation represented in the experience draft and prototype. |
| P04: Technical | Keep service choices, deployment, identity, API, data residency, and network topology open pending owners' evidence. |
| P05: Solution validation | Provide component and flow links for the traceability matrix; publish remaining gaps with owners and evidence needs. |
| P06: Partner Workshop Publishing Follow-Up | Revisit the provisional route hypothesis only after product, operating, and backend boundaries are confirmed; this note does not establish publication readiness. |

* **Marketplace:** Publisher-hosted SaaS is the provisional model for solution review only. A customer-managed Azure deployment remains an alternative if the partner and platform owners confirm that operating boundary is required. Neither model, offer type, Marketplace eligibility, nor deployment arrangement is selected or verified.
* **Microsoft 365 Copilot:** An Agent Store experience is a potential companion, not the MVP channel or a replacement for the existing mobile app. It would need to respect the same backend identity, permission, confirmation, and data contracts; its audience, identity delegation, and route remain undecided.
* **Deferred work:** Detailed publication planning, offer validation, pricing and monetization, Partner Center configuration, package preparation, certification, and rollout belong to the Partner Workshop Publishing Follow-Up. They are not performed or approved by these solution-review notes.
* **Microsoft IQ:** No session evidence or requirement identifies a Microsoft IQ dependency. The [first-MVP architecture design plan](insurance-assistant-mvp-architecture-design-plan.md) assesses possible relevance without selecting it.

## Open Decisions and Evidence Owners

| Open item | Accountable role | Evidence needed before product approval or release |
|-----------|------------------|---------------------------------------------------|
| Confirm partner identity, first-MVP need, mobile-app ownership, and whether publisher-hosted SaaS is a suitable operating assumption. | Business sponsor, Product Owner, and platform/operations owner | Partner and user evidence, app/service ownership, hosting boundary, and tenant-isolation needs. |
| Verify the claim-status source and single-read API contract. | Claim-source/API owner and integration owner | Approved source authority, endpoint/protocol/schema, permitted fields, source reference/time, freshness, and failure semantics. |
| Approve the Entra sign-in and member authorization contract. | Identity, mobile-app, claim-source, and security owners | Verified tenant/flow, member mapping, role-to-claim rules, minimum fields, and denial/expiry evidence. |
| Approve knowledge, citation, model-data, and telemetry handling. | Content, privacy, security, AI, and operations owners | Approved sources and freshness, citation behavior, model data-flow decision, event schema, access, and retention. |
| Select cloud services, region, topology, deployment, scale, recovery, and network controls. | Technical lead, platform owner, and system owners | Workload profile, data-residency decision, architecture review, deployment and operational evidence. |
| Determine whether UC03 eligibility guidance needs a separate Responsible AI assessment before product approval. | Product Owner, with Responsible AI lead and system owner consultation | Named decision and rationale; if required, completed assessment evidence before approval. Until decided, eligibility guidance remains conditional and is not RAI-approved. |
| Confirm the value and feasibility of a Microsoft 365 companion using the same backend contract. | Product, agent, identity, and tenant owners | Validated audience/job and an approved identity-delegation and permission approach. Detailed route work is deferred. |
| Define the approved human escalation route and operating responsibilities. | Product Owner and service-operations owner | Named route, service ownership, and safe handling for unavailable or uncertain results. |
| Decide detailed publication, offer, commercial, account, package, certification, and rollout questions. | Product, publisher, finance, platform, and tenant administrators | Deferred to the Partner Workshop Publishing Follow-Up; no validation, configuration, or commitment is made here. |

## Human Review

- [ ] Reviewed by accountable architecture, product, system, identity, security, privacy, operations, and publication owners.

This revision is a draft for human review. It is not an ADR acceptance, architecture approval, control-effectiveness finding, legal conclusion, production-readiness claim, verified API commitment, or publication approval.
