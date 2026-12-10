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

For the user-selected first MVP, use the [phase-aligned architecture design plan](insurance-assistant-mvp-architecture-design-plan.md). The broader public, eligibility, and transaction flows below remain workshop hypotheses and are outside that read-only claim-status MVP. The MVP requires explicit confirmation before its external read.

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

## Role-Plan Alignment and Provisional Publication Inputs

| Plan phase | Architecture contribution |
|-------------|---------------------------|
| P01: SME context | Preserve user-provided service scope and evidence limits; do not infer customer identity, measured value, or API authority. |
| P02: Product Management | Map the five functional and four non-functional requirements to conceptual components and preserve the proposed metrics as unmeasured goals. |
| P03: Design | Support the public/member boundary, bilingual uncertainty, requested-field-only member results, explicit transaction review, safe failure, and escalation represented in the experience draft and prototype. |
| P04: Technical | Keep service choices, deployment, identity, API, data residency, and network topology open pending owners' evidence. |
| P05: Solution validation | Provide component and flow links for the traceability matrix; publish remaining gaps with owners and evidence needs. |
| P06: Publishing follow-up | Carry only route hypotheses and product boundaries forward; P04 does not establish a Marketplace or Agent Store route or readiness. |

* **Marketplace:** SaaS and Azure Managed Application are candidate evaluation paths only. The operating model, customer-managed versus provider-managed infrastructure, tenant isolation, data residency, deployment and support ownership are unknown, so no preferred offer type is selected here.
* **Microsoft 365 Copilot Agent Store:** A companion agent is an optional publication hypothesis, not a selected channel or replacement for the existing mobile app. If considered later, the backend must remain authoritative for authentication, authorization, permitted actions, and audit; prompts alone are not security controls.
* **Product boundary:** Any future agent would call a supported, authenticated backend/API contract. The specific identity delegation, consent, data contract, supported agent type, packaging, and commercial relationship remain open.
* **Microsoft IQ:** No session evidence or requirement identifies a Microsoft IQ dependency. The [first-MVP architecture design plan](insurance-assistant-mvp-architecture-design-plan.md) assesses possible relevance without selecting it.

## Open Decisions and Evidence Owners

| Open item | Accountable role | Evidence needed before product approval or release |
|-----------|------------------|---------------------------------------------------|
| Confirm partner identity, mobile app owner, and intended operating model. | Business sponsor and Product Owner | Named accountable owners and approved product/system scope. |
| Confirm SAP/API availability, contract, authority, permitted fields/actions, and test environment. | SAP/system owner | Approved API specification, data/permission contract, authoritative-result definition, and integration test evidence. |
| Select identity provider and approve role/data access rules. | Identity/security owner and Product Owner | Identity/session model, role and data matrix, enforcement design, denial/expiry tests, and qualified security review. |
| Approve knowledge sources, corpus labels, freshness/revocation rules, and citations. | Content owner and service SMEs | Source inventory, approval workflow, version and freshness evidence, retrieval/citation tests. |
| Select Azure services, region, topology, deployment, scale, recovery, and network controls. | Technical lead, Azure/platform owner, and system owners | Workload profile, data-residency decision, architecture review, deployment and operational evidence. |
| Determine whether UC03 eligibility guidance needs a separate Responsible AI assessment before product approval. | Product Owner, with Responsible AI lead and system owner consultation | Named decision and rationale; if required, completed assessment evidence before approval. Until decided, eligibility guidance remains conditional and is not RAI-approved. |
| Define privacy-conscious telemetry and audit contracts. | Privacy, security, and operations owners | Approved event schema, access, redaction, retention, integrity, alerting, and deletion rules. |
| Decide publication route and any companion agent. | Product Owner, publisher, and tenant administrator | Route decision, product/identity/data boundaries, account and tenant verification, commercial and support evidence. |

## Human Review

- [x] Reviewed by the accountable technical lead and relevant system, security, privacy, and product owners.

No human review, architecture approval, control effectiveness, legal compliance, production readiness, API availability, or publication readiness is claimed.
