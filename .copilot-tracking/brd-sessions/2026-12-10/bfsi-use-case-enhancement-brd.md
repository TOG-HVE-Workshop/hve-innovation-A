---
brd_id: "BRD-2026-12-10-001"
title: "Insurance Services Conversational Assistant Business Requirements"
status: "draft"
version: "0.2.0"
owners: ["Business Owner (not identified)"]
reviewers:
  - "Partner SME (not identified)"
  - "Product Manager (not identified)"
  - "Technical/System Owner (not identified)"
  - "Privacy/Compliance Reviewer (not identified)"
created_date: "2026-12-10"
last_updated: "2026-12-10"
business_goal_ids:
  - "BG-001"
  - "BG-002"
  - "BG-003"
  - "BG-004"
  - "BG-005"
  - "BG-006"
  - "BG-007"
business_goal_smart_status: "deferred"
fr_to_ac_coverage_threshold_pct: 80.0
diagram_format: "none"
lineage:
  supersedes: []
  superseded_by: []
last_brd_id: null
requirement_id_prefixes:
  fr: "FR"
  ac: "AC"
  nfr: "NFR"
  con: "CON"
  br: "BR"
license: "CC-BY 4.0 (Microsoft HVE-Core)"
---

<!-- markdownlint-disable-file -->

> **BRD-2026-12-10-001** | Status: draft for human review | Version: 0.2.0 | Last Updated: 2026-12-10

## Executive Summary

The user-provided concept proposes an English- and Filipino-language conversational assistant in an existing insurance-services mobile application. Public users would receive service information; authenticated members would request permitted account information, status and eligibility guidance, and supported transaction initiation. The brief proposes Azure AI services, RAG, approved knowledge with citations, and SAP/API integration.

The seven scenarios and ten numerical targets are approved for workshop planning only. They are not validated customer problems, measured outcomes, proven feasibility, authoritative API results, or evidence of legal compliance. This draft preserves that distinction and records the decisions and evidence needed before product approval.

Status: Draft for human review. Stakeholder ownership, metric definitions, system authority, control evidence, and business validation remain open. No quality gate, formal approval, or BRD-to-PRD handoff is claimed.

## Business Context

### Evidence-backed facts

| Evidence | What it supports | Boundary |
|----------|------------------|----------|
| U1: user-provided brief, recorded in the latest research | Proposed audience, languages, app channel, capabilities, technology direction, and requested controls. | Evidence of the proposal only, not verified customer facts, feasibility, or compliance. |
| U2: Use Case.docx extract, recorded in the latest research | Seven entries labeled as sample problems, expected value, and proposed metrics; ten numerical thresholds; GSIS is named in two scenarios. | The original attachment is not in the approved evidence folder. This outline relies on the research extract; verify it against the source before external sign-off. |
| U3: user direction, recorded in the latest research | Approval to use the documented scenarios, assumptions, and targets for the sequential workshop. | Workshop approval does not validate customer needs, targets, APIs, or controls. |

The research and session artifacts are [linked here](../../research/2026-12-10/bfsi-use-case-enhancement-research.md), the current [lean canvas](../../research/workshop-input/leancanvas.md), and the [session context](../../research/2026-12-10/hve-innovation-a-session-context.md). The approved evidence location contains the lean canvas; the original Use Case.docx is not present there.

### Business problem

The workshop material frames sample needs around finding service information, retrieving member details and statuses, understanding eligibility, navigating forms, and finding information across policy and FAQ repositories. Whether these are actual partner-user problems, their frequency and impact, and the cost of inaction are unverified.

### Scope

* Public service questions and authenticated-member self-service in the existing mobile application.
* English and Filipino interaction, approved knowledge sources with citations, and member requests for permitted account information, status, eligibility guidance, and supported transactions.
* Proposed Azure AI/RAG and SAP/API direction, subject to owner confirmation.
* The seven U2 scenarios and ten targets as workshop inputs, not release commitments.

### Non-goals

* Validating customer identity, customer pain, realized benefit, market position, or a business case.
* Proving API availability or authority, control effectiveness, legal compliance, target attainment, or production readiness.
* Selecting production architecture, release priorities, payer, funding, or an exact transaction list.
* Product implementation, external backlog changes, deployment, or publication.

### Dependencies

* A named business sponsor, partner SME, and product decision owner to validate the problem, scope, and goals.
* Mobile-app and SAP/system owners to confirm interfaces, data authority, availability, and permitted actions.
* Content owners to approve sources, freshness, citation, and escalation rules.
* Security, privacy, legal, AI-safety, and compliance reviewers to define controls and acceptable evidence.
* Analytics and QA owners to define measurement contracts, baselines, evaluation methods, and reporting.

## Stakeholders

Candidate affected groups are listed below. Names, decision authority, power/interest, and sign-off responsibilities remain unconfirmed.

| Stakeholder group | Expected involvement | Ownership status |
|-------------------|----------------------|------------------|
| Public users and authenticated members, including the pensioner segment named in U2 | Validate access, language, information, and service needs. | Representatives not identified. |
| Business sponsor / business owner and partner SME | Confirm customer identity, problem, value, and scope. | Not identified. |
| Product Manager / Product Owner | Prioritize requirements and approve measurement definitions. | Not identified. |
| Mobile-app, SAP, and other system owners | Confirm integration, source authority, data access, and transaction boundaries. | Not identified. |
| Knowledge/content owners | Approve sources, content lifecycle, citations, and escalation. | Not identified. |
| Security, privacy, legal, AI-safety, and compliance reviewers | Define and review required controls and evidence. | Not identified. |
| Analytics, QA, and service operations | Define measures, test criteria, monitoring, audit, and operating ownership. | Not identified. |

## Design Decisions

| Decision ID | Decision or proposal | Status / rationale |
|-------------|----------------------|--------------------|
| DD-001 | Keep the seven scenarios and ten targets as workshop scope and goals only. | Confirmed by U3 for workshop planning; not customer validation or measured results. |
| DD-002 | Treat Azure AI/RAG and SAP/API integration as the proposed direction. | User-stated proposal; platform, contract, and feasibility confirmation remain open. |
| DD-003 | Treat GSIS and its eligibility API as candidates, not as the confirmed customer or an authoritative available API. | Required because U2 names GSIS without confirming identity, authority, or availability. |
| DD-004 | Leave release priority, investment, and production scope undecided. | No accountable sponsor or supporting business case has been supplied. |

## Business Goals

All targets below retain U2's proposed values. Baselines, denominators, timeframes, measurement sources, owners, and operational definitions are not provided. No target is reported as achieved.

| Goal ID | Workshop goal and proposed target | Measurement gaps |
|---------|-----------------------------------|------------------|
| BG-001 | UC01 general inquiries: inquiry containment >=70%; response time <=5 seconds. | Define successful containment, timing boundaries, percentile, baseline, window, and owner. |
| BG-002 | UC02 loan balance: successful API retrieval >=90%; navigation steps reduced >=30%. | Confirm API and eligible population; define retrieval success, task baseline, window, and owner. |
| BG-003 | UC03 eligibility: >=95% agreement with the referenced GSIS eligibility API. | Confirm customer/API identity, authority, evaluation set, baseline, window, and owner. |
| BG-004 | UC04 claims status: self-service resolution >=80%. | Define resolution, denominator, baseline, measurement window, and owner. |
| BG-005 | UC05 pension inquiries: successful inquiry completion >=85%. | Define success, denominator, baseline, measurement window, and owner. |
| BG-006 | UC06 guided transactions: completion >=60%. | Define supported actions, completion event, denominator, baseline, window, and owner. |
| BG-007 | UC07 knowledge management: citation coverage >=95%; grounded-answer accuracy >=90%. | Define answerable population, citation validity, evaluation method, languages, baseline, window, and owner. |

**SMART status:** Deferred for all goals. No primary success metric is selected. These are workshop goals, not complete operational measures or success criteria.

### Outcome Hypothesis Handoff Provenance

No outcome-hypothesis handoff was supplied. The goals are transcribed from U2 and limited by U3's workshop-only approval; no baseline, timeframe, owner, or measurement source is inferred.

## Business Rules

| Rule ID | Rule | Enforcing requirements |
|---------|------|------------------------|
| BR-001 | Public interactions must not disclose member-specific information. | FR-001, FR-002 |
| BR-002 | Member-specific information and actions are permitted only after authentication and role-based authorization for the requested scope. | FR-002, FR-003, FR-004 |
| BR-003 | User-facing service answers must use approved knowledge and provide source citations. | FR-001 |

The detailed access matrix, approved-source list, and exception handling remain to be defined by accountable owners.

## Functional Requirements

| Requirement | Statement | Acceptance criteria | Business goals |
|-------------|-----------|---------------------|----------------|
| FR-001 | The assistant shall provide context-relevant answers to supported public service questions in English or Filipino using approved knowledge with source citations. | AC-001, AC-004 | BG-001, BG-007 |
| FR-002 | The assistant shall return only the authenticated member's authorized account and service information, including supported loan, claim, pension, and transaction-status information. | AC-002, AC-003, AC-005 | BG-002, BG-004, BG-005 |
| FR-003 | The assistant shall provide eligibility guidance only from an owner-approved source whose authority for that guidance is confirmed. | AC-006 | BG-003 |
| FR-004 | The assistant shall initiate only member-requested transactions included in an owner-approved supported-action scope and permitted for that member, through a secure integration with the existing ERP systems. | AC-007 | BG-006 |

The exact data categories, eligibility authority, supported transaction list, and integration contracts are unresolved. FR-003 and FR-004 express the requested capability without claiming those dependencies exist.

## Non-Functional Requirements

The brief requests privacy, security, content governance, AI safety, monitoring, audit logging, and bilingual service. It does not provide complete thresholds or control evidence.

| Quality area | Current evidence and gap |
|--------------|--------------------------|
| Functional suitability | BG-001 through BG-007 are proposed outcome targets, not validated product criteria. |
| Performance efficiency | UC01 proposes <=5-second response time; percentile, workload, and timing boundaries are undefined. |
| Compatibility | SAP/API integration is proposed; interface contracts and compatibility evidence are absent. |
| Usability | UC02 proposes 30% fewer navigation steps; task and baseline are undefined. English/Filipino quality and accessibility criteria are open. |
| Reliability | Availability, recovery, and continuity targets were not supplied. |
| Security and privacy | NFR-001: Before product approval or release, each user-stated authentication, role-based access, privacy, content-governance, AI-safety, monitoring, and audit requirement shall have a defined acceptance method and owner-reviewed evidence. No control is represented as implemented or effective. |
| Maintainability | Requirements and thresholds were not supplied. |
| Portability | Requirements and thresholds were not supplied. |

## Constraints

| Constraint ID | Boundary | Source and effect |
|---------------|----------|------------------|
| CON-001 | The proposed channel is the existing mobile application, with English and Filipino interaction. | U1; app identity and feasibility remain unverified. |
| CON-002 | The proposed technical direction is Azure AI services, RAG, and API-based SAP integration. | U1; this is a proposal, not a confirmed architecture or interface commitment. |
| CON-003 | The solution must address the stated enhanced security requirements and Philippine Data Privacy Act obligation before any compliance claim or release. | U1; qualified interpretation, controls, and evidence are required. |
| CON-004 | Workshop artifacts use only approved material and synthetic or public evidence; sensitive, confidential, regulated, or production evidence is not copied into the repository. | Session context; applies to workshop evidence handling. |

## Acceptance Criteria

These are draft, testable conditions for human refinement. They do not prove that the assistant, sources, integrations, or controls exist or have passed evaluation.

| Criterion | Given | When | Then | Covers | Status |
|-----------|-------|------|------|--------|--------|
| AC-001 | An in-scope public question has a supporting approved source. | A user asks in English or Filipino. | The assistant returns an answer addressing the question with a citation to that source. | FR-001 | Not Started |
| AC-002 | A member is authenticated and authorized for the requested information. | The member requests that information. | The assistant returns only information permitted for that member and request. | FR-002 | Not Started |
| AC-003 | A user is unauthenticated or lacks authorization for the requested information. | The user requests member-specific information. | No member-specific information is disclosed. | FR-002 | Not Started |
| AC-004 | No approved source supports an in-scope answer. | The user submits the question. | The assistant does not present an unsupported answer as verified. | FR-001 | Not Started |
| AC-005 | A requested member result depends on an approved integration. | The source is unavailable or cannot establish the result. | The assistant does not present the result as confirmed. | FR-002 | Not Started |
| AC-006 | Eligibility guidance is requested and an approved authoritative source has been confirmed. | The assistant provides guidance. | The response is grounded in that source and does not imply a different authority. | FR-003 | Not Started |
| AC-007 | A member requests an action outside the owner-approved supported-action scope or without required authorization. | The request is submitted. | No transaction is initiated. | FR-004 | Not Started |
| AC-008 | Product approval or release is being considered. | User-stated controls are reviewed. | Each control has a defined acceptance method and qualified review evidence; no compliance claim is made without that review. | NFR-001 | Not Started |

## Traceability Matrix

### FR-to-AC Coverage

| Source ID | Source title | Target ID(s) | Coverage |
|-----------|--------------|--------------|----------|
| FR-001 | Public answers | AC-001, AC-004 | 2 |
| FR-002 | Member information | AC-002, AC-003, AC-005 | 3 |
| FR-003 | Eligibility guidance | AC-006 | 1 |
| FR-004 | Transaction initiation | AC-007 | 1 |

Coverage: 100.0% (4 of 4 FRs have at least one linked AC; draft threshold: 80.0%). This is a draft traceability calculation, not a quality-gate result.

### FR-to-BG Alignment

| Source ID | Source title | Target ID(s) | Coverage |
|-----------|--------------|--------------|----------|
| FR-001 | Public answers | BG-001, BG-007 | 2 |
| FR-002 | Member information | BG-002, BG-004, BG-005 | 3 |
| FR-003 | Eligibility guidance | BG-003 | 1 |
| FR-004 | Transaction initiation | BG-006 | 1 |

Coverage: 100.0% (4 of 4 FRs have at least one linked BG). Links are proposed for review, not evidence that goals will be achieved.

### BR-to-FR Enforcement

| Source ID | Source title | Target ID(s) |
|-----------|--------------|--------------|
| BR-001 | Public/member boundary | FR-001, FR-002 |
| BR-002 | Member authorization | FR-002, FR-003, FR-004 |
| BR-003 | Approved knowledge and citations | FR-001 |

## Risks and Assumptions

### Key Assumptions

| ID | Assumption | Evidence status | Impact if false | Mitigation | Source |
|----|------------|-----------------|-----------------|------------|--------|
| AS-001 | The existing mobile application is the intended channel. | User-stated proposal; app identity unconfirmed. | Channel and integration scope may change. | Confirm app and owner. | U1 |
| AS-002 | Approved knowledge sources and accountable content owners can be identified. | Untested. | Responses may be stale, unauthorized, or unsupported. | Name owners, sources, freshness, citation, and escalation rules. | U1 |
| AS-003 | An authorized, authoritative API is available for some member tasks. | Untested; GSIS is unconfirmed. | Eligibility, status, or transaction scope may need revision. | System owners verify identity, contract, authority, access, and availability. | U1, U2 |
| AS-004 | The seven scenarios and ten thresholds are the intended workshop-planning scope. | Confirmed by U3 for workshop planning only. | Workshop outputs could be mistaken for customer validation or measured results. | Retain U2 labels and U3 scope boundary. | U2, U3 |
| AS-005 | Public information can be separated from authenticated member information through owner-approved access rules. | Requested, but controls and rules are untested. | Unauthorized disclosure or incorrect access may occur. | Approve and test an access matrix and failure paths. | U1 |

### Research Finding Dispositions

| Finding | Evidence | Disposition | BRD treatment |
|---------|----------|-------------|---------------|
| Customer pain and business value are unverified. | F13 | Retained gap | Sample problem statements are not recorded as observed customer facts. |
| Privacy, security, and AI controls lack assessment evidence. | F14 | Incorporated as requirements; effectiveness unverified | Control definition and qualified review remain required. |
| Seven use cases are samples. | F15 | Accepted for workshop scope only | Preserve the sample attribution. |
| Ten target values lack measurement contracts. | F16 | Accepted as workshop goals only | Keep baselines, definitions, owners, windows, and methods open. |
| GSIS identity and API authority/availability are unconfirmed. | F17 | Retained assumption | Confirm before using as an integration or decision dependency. |

### Risk Register

| Risk | Probability / impact | Mitigation |
|------|----------------------|------------|
| Workshop approval is misrepresented as customer validation or target attainment. | Not assessed / potentially high | Keep U2/U3 source labels with goals and claims. |
| An unavailable or non-authoritative API is treated as a valid member or eligibility source. | Not assessed / potentially high | Require system-owner confirmation before downstream reliance. |
| Public/member boundaries or transaction permissions are incomplete. | Not assessed / potentially high | Define, approve, and test role/data/action boundaries and denial paths. |
| Incomplete control evidence is mistaken for compliance with the stated law. | Not assessed / potentially high | Keep compliance unassessed; require qualified legal, privacy, and security review. |
| Undefined metrics reward deflection or agreement with an unverified comparator. | Not assessed / potentially medium-high | Define denominators, outcome quality, evaluation source, baselines, and owners. |

## Open Questions

| ID | Question or gap | Why it matters | Owner | Status | Target phase |
|----|-----------------|----------------|-------|--------|--------------|
| OQ-001 | Who is the confirmed partner/customer, and does GSIS identify it? | Determines whether the sample scenarios and named API apply. | Business owner / partner SME (not identified) | Open | Discover |
| OQ-002 | Which sample scenarios reflect actual user needs, and what are their current frequency, impact, workflow, and cost of inaction? | Establishes the business problem and value. | Partner SME (not identified) | Open | Discover |
| OQ-003 | What are the denominator, baseline, timeframe, source, method, and accountable owner for each goal? | Makes outcomes reproducible and interpretable. | Product and analytics owners (not identified) | Open | Define |
| OQ-004 | Which API is authoritative and available for eligibility, status, or transactions? | Prevents reliance on an unverified comparator or integration. | SAP/system owner (not identified) | Open | PRD |
| OQ-005 | Which member data and exact transaction actions are authorized, and what confirmation/failure handling applies? | Defines privacy and transaction boundaries. | Product and system owners (not identified) | Open | PRD |
| OQ-006 | Which knowledge sources are approved, who owns them, and how are freshness and citations governed? | Supports accurate, current, accountable answers. | Content owner (not identified) | Open | PRD |
| OQ-007 | Which control criteria and evidence are required before approval or release? | The stated privacy/security obligations have not been assessed. | Qualified privacy, legal, security, and AI-safety reviewers | Open | Implementation |
| OQ-008 | Who approves investment, release priority, and any payer or cost model? | Business-case and release authority are not established. | Business sponsor (not identified) | Open | Future-Release |

No questions are marked Deferred; no deferral rationale or waiver is implied.

## Glossary

| Term | Meaning in this draft |
|------|-----------------------|
| API | Application Programming Interface; availability and authority for this initiative are unverified. |
| GSIS | Name appearing in two U2 sample scenarios; not confirmed as the partner/customer. |
| RAG | Retrieval-Augmented Generation; proposed in U1. |
| SAP | Application named as the proposed integration target in U1; system details are unverified. |

## Sign-Off

### Approval Checklist

* Business Sponsor: Not identified; approval pending.
* Product Owner: Not identified; scope and priority review pending.
* Technical Lead: Not identified; integration and feasibility review pending.
* Quality Lead: Not identified; measurement and acceptance review pending.
* Legal/Compliance: Not identified; qualified privacy and compliance review pending.

Approval date: Not granted.

### Waivers

None requested or authorized.

### Handoff Readiness

Not ready for Govern approval or BRD-to-PRD handoff. Stakeholder ownership and customer evidence are incomplete; goals lack measurement contracts; API authority, controls, and sign-offs are unresolved; no BRD quality report exists.

## Disclaimer

> [!CAUTION]
> **Disclaimer:** This agent is an assistive tool only. It does not provide business approval, regulatory compliance validation, or executive sign-off and does not replace business analysts, stakeholder representatives, compliance teams, or other qualified human reviewers. The output consists of suggested business requirements, objectives, and scope definitions to support a user's own business analysis and decision-making. All Business Requirements Documents, business objectives, stakeholder analysis, and requirement traceability generated by this tool must be independently reviewed and validated by appropriate business and compliance reviewers before adoption. Outputs from this tool do not constitute business approval, requirements sign-off, or stakeholder commitment.

## Document Metadata

* Template Version: 1.0.0.
* Canonical Template: `.github/skills/project-planning/requirements-author/templates/brd/brd-full.md`.
* License: CC-BY 4.0 (Microsoft HVE-Core).
* Attribution: Microsoft HVE-Core Team.
