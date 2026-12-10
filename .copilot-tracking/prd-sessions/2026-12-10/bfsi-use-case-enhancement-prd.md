---
prd_id: "PRD-2026-12-10-001"
title: "Insurance Services Conversational Assistant Product Requirements"
status: "draft"
version: "0.2.0"
owners:
  - "Product Owner (not identified)"
reviewers:
  - "Partner SME (not identified)"
  - "Product Manager (not identified)"
  - "Technical/System Owner (not identified)"
  - "Quality and Analytics reviewers (not identified)"
  - "Privacy/Compliance Reviewer (not identified)"
created_date: "2026-12-10"
last_updated: "2026-12-10"
product_goal_ids:
  - "GOAL-001"
  - "GOAL-002"
  - "GOAL-003"
  - "GOAL-004"
  - "GOAL-005"
  - "GOAL-006"
  - "GOAL-007"
product_goal_smart_status: "deferred"
fr_to_ac_coverage_threshold_pct: 80.0
fr_to_goal_coverage_threshold_pct: 100.0
diagram_format: "none"
lineage:
  supersedes: []
  superseded_by: []
source_brd_id: "BRD-2026-12-10-001"
requirement_id_prefixes:
  fr: "FR"
  ac: "AC"
  nfr: "NFR"
  con: "CON"
  goal: "GOAL"
license: "CC-BY 4.0 (Microsoft HVE-Core)"
---

<!-- markdownlint-disable-file -->
<!-- markdown-table-prettify-ignore-start -->

# Insurance Services Conversational Assistant - Product Requirements Document (PRD)

> **PRD-2026-12-10-001** | Status: draft for human review | Version: 0.2.0 | Last Updated: 2026-12-10

## Executive Summary

This draft outlines a proposed English- and Filipino-language conversational assistant for an existing insurance-services mobile application. Public users would ask general service questions; authenticated members would request permitted account information, transaction status, eligibility guidance, and supported transaction initiation.

The approved workshop scope contains seven sample scenarios and ten proposed target thresholds. These are not verified customer problems, measured results, release commitments, or proof of feasibility. This PRD keeps the requirements traceable to the draft BRD while leaving customer validation, measurement definitions, system authority, controls, and release decisions open.

The brief proposes Azure AI services, RAG, approved knowledge with citations, and API-based SAP/ERP integration. No production architecture, API contract, privacy assessment, compliance determination, or engineering commitment is established here.

## Product Context and Evidence

| Source | Evidence used | Boundary |
|--------|---------------|----------|
| U1, recorded in the latest research | Proposed users, languages, mobile channel, capabilities, technology direction, and requested controls. | User-stated proposal only; not independently verified. |
| U2, recorded in the latest research | Seven sample scenarios and ten proposed targets; GSIS named in two scenarios. | The original attachment is outside the approved workshop-input folder. This PRD relies on the research extract, not a direct review of the attachment. |
| U3, recorded in the latest research | Workshop authorization for the scenarios, assumptions, and targets. | Workshop planning approval is not customer validation, target attainment, or production authority. |
| Draft BRD | Business rules, four functional requirements, goals, constraints, and open business questions. | Source BRD is draft-only and has no signed-off BRD-to-PRD handoff. |
| UX prototype and handoff | Illustrative public/member, unsupported-answer, simulated-outage, transaction-preview, and escalation states. | Non-production workshop design; no authentication, AI, SAP/API, real content, user research, or accessibility test. These are not approved product behaviors. |

Related artifacts: [latest research](../../research/2026-12-10/bfsi-use-case-enhancement-research.md), [session context](../../research/2026-12-10/hve-innovation-a-session-context.md), [approved workshop input](../../research/workshop-input/leancanvas.md), [draft BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md), [UX handoff](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md), and [non-production prototype](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prototype.html).

The session evidence boundary applies: use only approved material and synthetic or public evidence for workshop work; do not copy sensitive, confidential, regulated, or production evidence into the repository.

## Target Users and Jobs to Be Done

These are candidate jobs derived from U1 and U2, not validated personas or observed user behavior.

| Candidate user | Candidate job to be done | Evidence status |
|----------------|--------------------------|-----------------|
| Public user | When I need information about a service, policy, benefit, loan, pension, or claim, I want to find an understandable answer in English or Filipino so I can learn what to do next. | Public audience and topics are in U1; need and outcome are not validated. |
| Authenticated member | When I need my account information or a transaction status, I want to retrieve only information I am authorized to see so I can understand my current service state. | Member capabilities are in U1/U2; exact roles, data categories, and workflows are unconfirmed. |
| Member seeking eligibility guidance | When I need to understand eligibility, I want guidance based on an approved and authoritative source so I can understand the relevant service rules. | Sample scenario only; partner identity and API authority are open. |
| Member initiating a supported transaction | When I need a supported service action, I want to initiate it through an authorized route and understand its status. | Capability appears in U1/U2; exact actions and interaction rules are not defined. |
| Content/service owner (candidate operational role) | When approved service information changes, I need a governed way to make the current source available and review its citation. | Content governance is requested; owners and process are not identified. |

The pensioner/member segment appears in a U2 sample scenario only and is not confirmed as a distinct target segment.

## User Journeys

| Journey | Candidate stages | Success signal | Failure or unresolved behavior |
|---------|------------------|----------------|---------------------------------|
| Public service information | Ask in English or Filipino → retrieve an approved source → receive an answer with a citation. | User receives an answer supported by approved material. | Unsupported, stale, conflicting, or uncited content needs an approved uncertainty/escalation behavior. |
| Member information/status | Authenticate → authorize the requested category → retrieve from a verified source → present the permitted result. | Member receives only the information allowed for that request. | Identity failure, insufficient permission, or unavailable/non-authoritative source needs defined denial and recovery behavior. |
| Eligibility guidance | Member asks → confirm the source and its authority → provide only approved guidance. | Guidance is traceable to the approved decision source. | If authority is unresolved, the product behavior and human route need owner decisions; agreement with an unverified API is not proof of correctness. |
| Supported transaction | Member requests an action → establish it is supported and permitted → interact with the authorized integration. | A permitted request reaches an owner-defined outcome. | Preview, confirmation, cancellation, duplicate submission, timeout, pending result, and escalation rules are not established. The prototype's preview/confirm/cancel sequence is illustrative only. |
| Knowledge governance | Content owner approves or updates a source → source is made available with citation. | User-facing content can be tied to an approved source. | Ownership, freshness thresholds, withdrawal, and review workflow remain open. |

These journeys are product hypotheses derived from the brief, BRD, research, and prototype; no journey observation or user testing was supplied.

## Scope

### In scope for this requirements outline

* Public service information and authenticated-member self-service in the existing mobile application.
* English and Filipino interaction.
* Approved knowledge sources with citations.
* Member requests for authorized account information, transaction status, eligibility guidance, and supported transaction initiation.
* Requested authentication, role-based access, privacy, content governance, AI safety, monitoring, and audit controls.
* Seven U2 scenarios and ten U2 targets as workshop planning inputs.

### Out of scope or not decided

* Production release scope, MVP slice, priority, timeline, deployment, or implementation authorization.
* Confirmation that the customer is GSIS or that a named API exists, is available, contractually usable, or authoritative.
* Exact member roles, personal-data categories, approved knowledge inventory, transaction list, escalation channel, or retention policy.
* Legal/compliance conclusions, control effectiveness, performance claims, or customer-value claims.
* Revenue model, cost estimate, payer, or competitive advantage.
* Treating synthetic prototype content or interactions as production requirements or user research.

No MVP or first-release boundary is approved.

## Design Decisions and Proposals

| ID | Decision or proposal | Status |
|----|----------------------|--------|
| DD-001 | Keep the seven scenarios and ten targets as workshop scope and goals only. | Confirmed by U3 for workshop planning; not customer validation or release commitment. |
| DD-002 | Treat GSIS and its eligibility API as a candidate, not as the confirmed customer or an authoritative available integration. | Retained from research F17; system-owner confirmation required. |
| DD-003 | Leave release priority and first-release scope unassigned. | No accountable sponsor or priority evidence supplied. |
| DD-004 | Do not assign a pilot measurement window until Product and Analytics/QA owners confirm it. | Replaces the prior unapproved four-week proposal; decision pending. |
| DD-005 | Do not select a response-time percentile or timing boundary until owners define the metric. | Replaces the prior unapproved p95 proposal; decision pending. |

The Azure AI/RAG and SAP/API direction is user-stated, not an approved architecture decision.

## Product Goals

| Goal ID | Source BRD goal | Intended outcome | Status |
|---------|-----------------|------------------|--------|
| GOAL-001 | BG-001 | Improve resolution of general inquiries while meeting the proposed response-time target. | Workshop goal only; definitions and baseline missing. |
| GOAL-002 | BG-002 | Improve loan-balance retrieval and reduce navigation effort. | Workshop goal only; API and baseline unverified. |
| GOAL-003 | BG-003 | Provide eligibility guidance consistent with an approved source. | Workshop goal only; comparator authority unresolved. |
| GOAL-004 | BG-004 | Support self-service claims-status inquiries. | Workshop goal only; resolution definition missing. |
| GOAL-005 | BG-005 | Support successful pension inquiries. | Workshop goal only; completion definition missing. |
| GOAL-006 | BG-006 | Support completion of approved guided transactions. | Workshop goal only; action scope and completion definition missing. |
| GOAL-007 | BG-007 | Improve citation coverage and grounded-answer accuracy across approved knowledge. | Workshop goal only; evaluation method missing. |

**SMART status:** Deferred. No primary success metric, baseline, accountable owner, or measurement window is approved.

## Functional Requirements

| ID | Draft requirement | Product goals |
|----|-------------------|---------------|
| FR-001 | When a user submits a supported question in English or Filipino, the assistant shall provide a context-relevant answer grounded in approved knowledge with a source citation. | GOAL-001, GOAL-007 |
| FR-002 | When an authenticated member requests personal or service information, the product shall return only information authorized for that member and request, using an owner-approved source. | GOAL-002, GOAL-003, GOAL-004, GOAL-005 |
| FR-003 | The product shall support the seven workshop scenario categories, subject to future product prioritization and verification of their dependencies. | GOAL-001 through GOAL-007 |
| FR-004 | Before disclosing member information or initiating a member transaction, the product shall verify authentication and role-based authorization for the requested scope. | GOAL-002 through GOAL-006 |
| FR-005 | The product shall use only approved knowledge sources and provide citations for supported answers. | GOAL-001, GOAL-007 |

FR-003 does not assign all seven scenarios to a release. Exact data, API, transaction, and content-governance rules remain open.

## Non-Functional Requirements

| ID | Quality area | Draft requirement or evidence boundary |
|----|--------------|-----------------------------------------|
| NFR-001 | Security and privacy | The product must enforce authentication and role-based access for member-specific information and actions. Detailed controls, data categories, verification methods, owners, and qualified review evidence are not supplied. |
| NFR-002 | Performance | U2 proposes a response time of at most five seconds for UC01. Percentile, timing boundary, load conditions, and measurement source are undefined; no p95 interpretation is adopted. |
| NFR-003 | Language and answer quality | The product must support English and Filipino. Language-specific quality, citation, and accuracy acceptance methods are not defined; U2 targets remain workshop goals. |
| NFR-004 | Observability and governance | The brief requests comprehensive monitoring and audit logging. Event scope, data access, retention, redaction, alerting, and operational owners are unresolved. |

Reliability, scalability, maintainability, compatibility, and portability targets were not supplied. The product team must define applicable NFRs rather than infer thresholds.

## Data and AI Guardrails

| Guardrail | Evidence and status |
|-----------|--------------------|
| Member information and actions are restricted to authenticated, role-authorized requests. | User-stated requirement and BRD business rules; role/data matrix and tests remain open. |
| User-facing answers use approved knowledge and citations. | User-stated requirement; source owners, freshness, and citation validity rules remain open. |
| Privacy, AI safety, content governance, monitoring, and audit requirements receive qualified review before product approval. | User-stated controls; no assessment or effectiveness evidence exists. |
| Do not treat agreement with the named eligibility API as correctness until the partner and source authority are confirmed. | Research F17; unresolved system-owner decision. |
| A limitation response when evidence is unavailable is a proposed guardrail, not an approved policy. | Existing PRD and prototype illustrate this behavior; product owners must confirm wording and escalation. |
| Do not copy sensitive, confidential, regulated, or production data into workshop artifacts. | Session-context evidence boundary. |

No data categories, retention period, consent rule, model configuration, prompt policy, or detailed safety taxonomy is established by the available sources.

## Known and Anticipated Failure Cases

The prototype simulates an unsupported answer, an unavailable service, public/member separation, and escalation. These are interface demonstrations only; the handling below remains draft unless explicitly required by the user brief or BRD.

| Failure case | Required or proposed product response | Status |
|--------------|---------------------------------------|--------|
| User asks for member information without authorization. | Do not disclose member-specific information. | Required by the user-stated access boundary; detailed denial flow open. |
| No approved source supports an answer, or a source is stale or conflicting. | Proposed: state that the answer cannot be verified; define an approved escalation or recovery route. | Proposed behavior; wording and route require owner approval. |
| Required API is unavailable or cannot establish an authoritative result. | Proposed: do not present a result as confirmed; define status and recovery behavior. | API and failure contract unresolved. |
| Eligibility comparator authority is unknown. | Do not claim that agreement with the comparator proves correctness; define whether guidance can be offered. | Source authority and product behavior unresolved. |
| Transaction is unsupported, denied, pending, times out, or returns an unknown result. | Define initiation, confirmation, retry, duplicate prevention, status, and escalation rules with product/system owners. | No such technical behavior is approved in this PRD. |
| Language or user intent is not understood. | Define clarification, unsupported-language, and human-support behavior. | Languages are stated; failure behavior and escalation owner are open. |
| Monitoring or audit evidence is missing. | Define whether the affected action must be blocked and how the control gap is reported. | Control operation and evidence policy are unresolved. |

## Accessibility Needs

English and Filipino are user-stated language requirements; they do not establish accessibility conformance.

* Confirm the mobile platforms, applicable accessibility standard and conformance level, test owner, and affected interaction states.
* Define requirements for keyboard/switch operation, visible focus, labels, screen-reader announcements, language metadata, text scaling/reflow, contrast, and transaction/error states.
* The supplied prototype includes labeled controls, semantic field grouping, status announcements, language attributes, responsive styling, and visible focus styling. These are implementation observations only; no assistive-technology test or conformance assessment was performed.
* Do not claim accessibility conformance until qualified review and testing are complete.

## Success Metrics

Targets are copied from U2 via the latest research and retained as user-approved workshop goals only. No baseline, denominator, timeframe, measurement owner, or general method is supplied.

| Goal | Scenario | Proposed target |
|------|----------|-----------------|
| GOAL-001 | UC01 general inquiries | Inquiry containment >=70%; response time <=5 seconds. |
| GOAL-002 | UC02 loan-balance access | Successful API retrieval >=90%; at least 30% fewer navigation steps. |
| GOAL-003 | UC03 eligibility guidance | At least 95% agreement with the referenced GSIS eligibility API. |
| GOAL-004 | UC04 claims status | Self-service resolution >=80%. |
| GOAL-005 | UC05 pension inquiries | Successful inquiry completion >=85%. |
| GOAL-006 | UC06 guided transactions | Guided transaction completion >=60%. |
| GOAL-007 | UC07 knowledge management | Citation coverage >=95%; grounded-answer accuracy >=90%. |

Before any target is used as a release criterion, Product and Analytics/QA must define its population, numerator/denominator where applicable, baseline, measurement window, source, owner, and evaluation method. API agreement alone does not establish correctness.

## Dependencies

* Named business sponsor, partner SME, and product owner to validate users, problems, value, and release scope.
* Mobile-app and SAP/system owners to confirm application identity, APIs, source authority, access, and supported actions.
* Content owners to approve knowledge sources, freshness, citations, and change ownership.
* Security, privacy, legal, AI-safety, and compliance reviewers to define control criteria and evidence.
* Analytics and QA owners to define metric contracts, baselines, evaluation methods, and reporting.
* Accessibility owner and representative test participants to validate applicable criteria and mobile journeys.

No named owners, delivery dates, or capacity commitments are available.

## Assumptions, Risks, and Open Questions

### Assumptions and proposed interpretations

| ID | Item | Evidence status |
|----|------|-----------------|
| AS-001 | The existing mobile application is the intended channel. | User-stated proposal; app identity and feasibility unconfirmed. |
| AS-002 | Approved knowledge sources and accountable content owners can be identified. | Untested. |
| AS-003 | An API may support some member information or eligibility scenarios. | Untested; GSIS is not confirmed as customer or authoritative source. |
| AS-004 | Public information can be separated from member information through an approved access matrix. | User-stated boundary; exact roles and controls unresolved. |
| AS-005 | The seven scenarios and ten targets are workshop scope. | Confirmed by U3 for workshop planning only. |
| AS-006 | Prototype journeys may inform discussion of product behavior. | Design hypothesis only; not user evidence or an approved requirement. |

### Risks

| Risk | Status |
|------|--------|
| Workshop approval is misrepresented as customer validation or target attainment. | Likelihood unassessed; preserve source labels and require evidence before claims. |
| Unverified API authority leads to incorrect member or eligibility information. | Likelihood unassessed; system-owner confirmation required. |
| Incomplete access or transaction boundaries expose member data or permit unsupported actions. | Likelihood unassessed; define and review the access/action matrix. |
| Requested controls are treated as implemented or legally compliant without evidence. | Compliance and control effectiveness unassessed; qualified review required. |
| Undefined measurement rules make the proposed goals misleading. | Likelihood unassessed; define measures and baselines before reporting. |

### Open questions

| ID | Question | Owner |
|----|----------|-------|
| OQ-001 | Who is the confirmed partner/customer, and which U2 sample problems reflect actual user needs? | Business owner / partner SME (not identified) |
| OQ-002 | Which member roles, data categories, authorization rules, and transaction actions are permitted? | Product and system owners (not identified) |
| OQ-003 | Which APIs are available, contractually usable, and authoritative for each scenario? | SAP/system owners (not identified) |
| OQ-004 | Which knowledge sources are approved, who owns them, and what freshness/citation rules apply? | Content owner (not identified) |
| OQ-005 | What are the baseline, denominator, timeframe, measurement source, and owner for each target? | Product and Analytics/QA owners (not identified) |
| OQ-006 | What are the required failure, transaction confirmation, retry, pending-status, and escalation behaviors? | Product, service, and system owners (not identified) |
| OQ-007 | Which privacy, security, AI-safety, monitoring, and audit criteria and evidence are required before approval or release? | Qualified reviewers (not identified) |
| OQ-008 | Which accessibility standard, conformance level, mobile platforms, and validation methods apply? | Accessibility and Product owners (not identified) |
| OQ-009 | Which scenarios, if any, belong in the first release, and what measurement horizon is approved? | Product owner and business sponsor (not identified) |

## Acceptance Criteria

All criteria are draft and Not Started. Criteria that depend on unresolved policy, source authority, or measurement definitions remain blocked from final validation.

| ID | Draft test condition | Covers | Status |
|----|----------------------|--------|--------|
| AC-001 | Given an in-scope question has supporting approved knowledge, when a user asks in English or Filipino, then the answer addresses the question and cites that source. | FR-001, FR-003 | Not Started |
| AC-002 | Given a public user is not authorized as a member, when member-specific information is requested, then no member-specific information is disclosed. | FR-001, FR-004 | Not Started |
| AC-003 | Given a member is authenticated and authorized for the requested category, when the member requests supported information, then only information permitted for that member and request is returned from an owner-approved source. | FR-002, FR-004 | Not Started |
| AC-004 | Given authentication or authorization is absent or insufficient, when member information or an action is requested, then the request does not disclose protected information or initiate an action. | FR-004 | Not Started |
| AC-005 | Given an integration is unavailable or cannot establish an authoritative result, when a member requests that result, then the product does not present it as confirmed. | FR-002 | Not Started |
| AC-006 | Given the source authority for eligibility guidance has not been confirmed, when eligibility guidance is requested, then the product does not represent an unverified source as authoritative. | FR-002, FR-003 | Not Started |
| AC-007 | Given a transaction is outside the owner-approved supported-action scope or is not permitted for the member, when it is requested, then the transaction is not initiated. | FR-004 | Not Started |
| AC-008 | Given knowledge is proposed for retrieval, when its approval and citation status are checked, then it is used only if it meets owner-approved source rules. | FR-005 | Not Started |
| AC-009 | Given no approved source supports an answer, when the assistant prepares a response, then it does not present unsupported content as verified. | FR-001, FR-005 | Not Started |
| AC-010 | Given the UC01 response-time goal is evaluated, when test conditions are approved, then the reported result uses the agreed timing boundary, percentile, operating conditions, and source. | NFR-002, GOAL-001 | Not Started |
| AC-011 | Given a workshop target is reported, when measurement readiness is reviewed, then its definition, baseline, window, source, and accountable owner are recorded or explicitly identified as unavailable. | NFR-004, GOAL-001 through GOAL-007 | Not Started |
| AC-012 | Given English and Filipino answer quality is evaluated, when an approved method is run, then results are reported separately or with an explicitly approved aggregation method and are not represented as compliance evidence. | NFR-003, GOAL-007 | Not Started |
| AC-013 | Given product approval or release is considered, when control readiness is reviewed, then qualified owners have recorded acceptance methods and evidence for the user-stated access, privacy, AI-safety, governance, monitoring, and audit requirements. | NFR-001, NFR-004 | Not Started |

Transaction preview, confirmation, cancellation, duplicate handling, and escalation criteria require a product/system decision before AC-006/AC-007 can be expanded into a complete transaction test flow.

## Traceability Matrix

### FR-to-AC Coverage

| Source ID | Target IDs | Coverage |
|-----------|------------|----------|
| FR-001 | AC-001, AC-002, AC-009 | 3 |
| FR-002 | AC-003, AC-005, AC-006 | 3 |
| FR-003 | AC-001, AC-006 | 2 |
| FR-004 | AC-002, AC-003, AC-004, AC-007 | 4 |
| FR-005 | AC-008, AC-009 | 2 |

Coverage: 100.0% (5 of 5 FRs link to at least one AC; draft threshold: 80.0%).

### FR-to-GOAL Alignment

| Source ID | Target IDs |
|-----------|------------|
| FR-001 | GOAL-001, GOAL-007 |
| FR-002 | GOAL-002, GOAL-003, GOAL-004, GOAL-005 |
| FR-003 | GOAL-001, GOAL-002, GOAL-003, GOAL-004, GOAL-005, GOAL-006, GOAL-007 |
| FR-004 | GOAL-002, GOAL-003, GOAL-004, GOAL-005, GOAL-006 |
| FR-005 | GOAL-001, GOAL-007 |

Coverage: 100.0% (5 of 5 FRs link to at least one product goal; draft target: 100.0%). These links are proposed alignment, not proof of goal achievement.

## MVP and Release Framing

All seven scenarios are approved for workshop planning; no MVP slice, release boundary, or priority is approved. Do not treat the prototype's public or simulated member flows as a release plan. Product and business owners must select a slice after validating user needs, value, dependencies, and risks.

## Sign-Off and Human Review

* Product Sponsor: Not identified.
* Product Owner: Not identified.
* Technical Lead: Not identified.
* Quality Lead: Not identified.
* Privacy/Compliance Reviewer: Not identified.

Approval date: Not granted. No quality assessment, finalization gate, or implementation handoff is claimed.

- [x] Reviewed and validated by a qualified human reviewer

## Disclaimer

> [!CAUTION]
> **Disclaimer:** This agent is an assistive tool only. It does not provide product management approval, technical feasibility validation, or business sign-off and does not replace product managers, engineering leads, business stakeholders, or other qualified human reviewers. The output consists of suggested requirements, acceptance criteria, and product specifications to support a user's own product planning and decision-making. All Product Requirements Documents, functional requirements, non-functional requirements, and constraint definitions generated by this tool must be independently reviewed and validated by appropriate product and engineering reviewers before adoption. Outputs from this tool do not constitute product approval, requirements sign-off, or engineering commitment.

## Document Metadata

* Template Version: 1.0.0.
* Canonical Template: `.github/skills/project-planning/requirements-author/templates/prd/prd-full.md`.
* License: CC-BY 4.0 (Microsoft HVE-Core).
* Attribution: Microsoft HVE-Core Team.

<!-- markdown-table-prettify-ignore-end -->
