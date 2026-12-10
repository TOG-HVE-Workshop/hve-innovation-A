---
title: "BFSI Use-Case Enhancement Workshop Backlog Outline"
description: "Draft, non-mutating backlog outline for the insurance-services assistant workshop"
status: "draft"
created_date: "2026-12-10"
last_updated: "2026-12-10"
---

<!-- markdownlint-disable-file -->

## Status and Scope

**Draft for human review.** This local outline translates the draft PRD into a lightweight epic, feature, story, and task hierarchy. It creates no GitHub issues or other tracker items.

The user approved the seven scenarios and ten target thresholds for workshop planning only. The first-slice order below is the reversible Project Management proposal D16, not a confirmed release priority or customer commitment. All seven scenarios remain in the workshop scope. The partner identity, customer needs, metric baselines, API authority, delivery capacity, and release boundary remain unverified.

The first-slice proposal limits the initial exercise to public general inquiries grounded in approved knowledge. It avoids member-account data, member-specific eligibility, and transaction initiation while still exercising bilingual interaction, content approval, citations, uncertainty handling, and measurable outcomes.

## Outcome and Traceability

| Candidate slice | PRD requirements | Acceptance criteria | Workshop measures |
|-----------------|------------------|---------------------|-------------------|
| UC01 public general inquiries | FR-001, FR-003, FR-005, NFR-001, NFR-002, NFR-003, NFR-004 | AC-001, AC-008, AC-009, AC-010, AC-011, AC-012, AC-013 | GOAL-001 containment and response time; GOAL-007 citation coverage and grounded-answer accuracy. |
| UC02 loan balance | FR-002, FR-003, FR-004, NFR-001, NFR-004 | AC-003, AC-004, AC-005, AC-011, AC-013 | GOAL-002 API retrieval and navigation-step reduction. |
| UC03 loan eligibility | FR-002, FR-003, FR-004, NFR-003, NFR-004 | AC-003, AC-004, AC-005, AC-011, AC-012 | GOAL-003 agreement with a candidate API on an owner-approved evaluation set. |
| UC04 claims status | FR-002, FR-003, FR-004, NFR-001, NFR-004 | AC-003, AC-004, AC-005, AC-011, AC-013 | GOAL-004 self-service resolution. |
| UC05 pension inquiries | FR-002, FR-003, FR-004, NFR-001, NFR-004 | AC-003, AC-004, AC-005, AC-011, AC-013 | GOAL-005 successful inquiry completion. |
| UC06 guided transactions | FR-002, FR-003, FR-004, NFR-001, NFR-004 | AC-003, AC-004, AC-006, AC-007, AC-011, AC-013 | GOAL-006 backend-confirmed transaction completion. |
| UC07 knowledge management | FR-001, FR-003, FR-005, NFR-001, NFR-003, NFR-004 | AC-001, AC-008, AC-009, AC-011, AC-012, AC-013 | GOAL-007 citation coverage and grounded-answer accuracy. |

These are proposed links from the PRD; they do not prove that the measures are operationally approved or attainable.

## Proposed First Slice

### Epic BKL-EPIC-001: Improve access to approved insurance-service information

**Outcome:** Help public users resolve eligible general inquiries through grounded, bilingual responses, while preserving uncertainty and safe escalation.

**Traceability:** PRD FR-001, FR-003, FR-005; AC-001, AC-008, AC-009; GOAL-001 and GOAL-007.

**Boundary:** Public general information only for this candidate slice. Exclude member-specific information, eligibility decisions, transaction status, transaction initiation, and unverified sources.

### Feature BKL-FEAT-001: Govern public knowledge sources and citations

| Story or task | Proposed work | PRD traceability | Dependencies or evidence |
|----------------|---------------|------------------|--------------------------|
| BKL-STORY-001 | As a content owner, I can identify which public knowledge sources are approved, current, and citeable so answers can be reviewed and maintained. | FR-005; AC-008; NFR-001; GOAL-007 | Named content owner; approved source inventory; freshness and citation rules. |
| BKL-TASK-001 | Identify public source candidates and obtain owner approval before any source is used. | FR-005; AC-008 | Source authority and use permission remain to be confirmed. |
| BKL-TASK-002 | Define source ownership, review cadence, freshness status, and a citation path for each approved source. | FR-005; AC-008; NFR-001 | Content owner and governance evidence. |
| BKL-TASK-003 | Define a safe behavior for missing, stale, or unsupported source content. | FR-001, FR-005; AC-009 | Product and SME approval of uncertainty and escalation behavior. |

### Feature BKL-FEAT-002: Answer public general questions in English and Filipino

| Story or task | Proposed work | PRD traceability | Dependencies or evidence |
|----------------|---------------|------------------|--------------------------|
| BKL-STORY-002 | As a public user, I can ask an in-scope general question in English or Filipino and receive a supported answer with a citation or a clear limitation. | FR-001, FR-003; AC-001, AC-009; GOAL-001, GOAL-007 | Approved public content; confirmed language-quality evaluation; approved uncertainty/escalation path. |
| BKL-TASK-004 | Confirm the eligible UC01 question set and distinguish general information from member-specific requests. | FR-001, FR-003; AC-002 | Product and SME scope review; no member-data access in this proposed slice. |
| BKL-TASK-005 | Define and review English and Filipino answer-quality and citation-validity evaluation cases using approved or synthetic/public content. | NFR-003; AC-012; GOAL-007 | SME-adjudicated, versioned evaluation set; no sensitive or production data in workshop artifacts. |
| BKL-TASK-006 | Verify that unsupported or stale questions produce uncertainty and the approved escalation response instead of an invented factual answer. | FR-001, FR-005; AC-009 | Product, content-owner, and service-owner decisions. |

### Feature BKL-FEAT-003: Measure the candidate outcome and quality guardrails

| Story or task | Proposed work | PRD traceability | Dependencies or evidence |
|----------------|---------------|------------------|--------------------------|
| BKL-STORY-003 | As a product owner, I can review containment, response time, citation coverage, and grounded accuracy using defined, reviewable measures. | NFR-002, NFR-003, NFR-004; AC-010, AC-011, AC-012; GOAL-001, GOAL-007 | Approved metric contracts; suitable event sources; minimum evaluation sample. |
| BKL-TASK-007 | Agree on the eligible-session rule and compute containment from sessions resolved without human escalation. | NFR-004; AC-011; GOAL-001 | Product/SME definition, escalation event, Analytics/QA owner. |
| BKL-TASK-008 | Confirm the response-time percentile and operating profile; p95 from question submission to complete answer remains a proposal. | NFR-002; AC-010; GOAL-001 | Product and SME decision; timestamps and telemetry verified. |
| BKL-TASK-009 | Define valid citation and grounded-accuracy adjudication rules and record the evaluation sample. | NFR-003, NFR-004; AC-011, AC-012; GOAL-007 | Content owner and SME approval; versioned approved corpus. |
| BKL-TASK-010 | Assess the proposed four-consecutive-week pilot window and minimum sample size before adopting it. | NFR-004; AC-011; GOAL-001, GOAL-007 | Analytics/QA review; four weeks is proposed, not approved. |

The initial measurement window, metric definitions, telemetry availability, named owners, and baseline are not confirmed. Target attainment must not be claimed until each metric contract and baseline is reviewed.

## Later Scenario Candidates

These candidates preserve the approved workshop scope without assigning delivery priority or a release date.

| Candidate | PRD traceability | Primary dependency or decision before detailed backlog |
|-----------|------------------|---------------------------------------------------------|
| UC02: Loan balance | FR-002, FR-003, FR-004; GOAL-002 | Verify member identity/access rules, SAP/API contract and authority, retrieval success source, and current-app baseline task. |
| UC03: Loan eligibility | FR-002, FR-003, FR-004; GOAL-003 | Verify the named partner, candidate API availability/contract/authority, owner-approved labels, and evaluation method. API agreement alone does not establish correctness. |
| UC04: Claims status | FR-002, FR-003, FR-004; GOAL-004 | Confirm claims service/API authority, eligible-session definition, completion rule, and escalation events. |
| UC05: Pension inquiries | FR-002, FR-003, FR-004; GOAL-005 | Confirm the target segment, approved pension sources, inquiry completion rule, and whether personal account data is involved. |
| UC06: Guided transactions | FR-002, FR-003, FR-004; GOAL-006 | Confirm transaction scope, role authorization, preview and explicit-confirmation states, backend completion source, and qualified control review. |
| UC07: Knowledge management | FR-001, FR-003, FR-005; GOAL-007 | Inventory approved repositories, content owners, freshness controls, citation validity, and SME-adjudicated accuracy rules. |

## Cross-Cutting Dependencies and Gates

| Dependency or gate | Applies to | Evidence needed before implementation planning is treated as ready |
|--------------------|------------|-------------------------------------------------------------------|
| Approved knowledge and named content owners | UC01 and UC07 | Source inventory, approval authority, freshness process, and citation rules. |
| Bilingual evaluation and SME review | UC01 and UC07 | Versioned evaluation material, qualified English/Filipino review, sampling approach, and adjudication rules. |
| Security and privacy review | All member data, eligibility, or transaction scenarios | Owner-approved identity/access rules, data boundaries, retention/privacy decisions, and qualified control evidence. |
| Authoritative system/API evidence | UC02 through UC06 where an integration is required | System-owner confirmation of contract, availability, access, source authority, and success/failure states. |
| Metric and baseline ownership | All seven goals | Approved numerator, denominator, source, accountable owner, measurement window, baseline, and minimum sample. |
| Release and priority decision | Any committed first release | Product Owner/sponsor decision informed by validated user needs, feasibility, dependencies, and capacity. |

## Human Review Items

The Product Manager or Product Owner should confirm, amend, or reject D16 before treating UC01 as the first slice. Reviewers should also confirm the first-slice boundary, user and source eligibility, metric definitions, pilot window, dependencies, and whether the later scenario list is complete. These decisions do not alter the user's seven-scenario workshop scope unless the user approves that change.

## Supporting Artifacts

* Plan: [bfsi-use-case-enhancement-plan.md](./bfsi-use-case-enhancement-plan.md)
* PRD: [bfsi-use-case-enhancement-prd.md](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)
* BRD: [bfsi-use-case-enhancement-brd.md](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)
* Research: [bfsi-use-case-enhancement-research.md](../../research/2026-12-10/bfsi-use-case-enhancement-research.md)
