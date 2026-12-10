<!-- markdownlint-disable-file -->
---
title: "Control and Publication Assumptions: BFSI Use-Case Enhancement"
description: "Owner-assigned control, measurement, accessibility, and publication gates for the partner workshop"
status: "Draft - human review required"
---

# Control and Publication Assumptions: BFSI Use-Case Enhancement

| Field | Value |
|-------|-------|
| Workshop task | P04-T02 |
| Status | Draft - human review required |
| Scope | Capture requirements and evidence gates; this is not a security, privacy, accessibility, or Responsible AI assessment. |
| Evidence boundary | Use approved workshop inputs and synthetic or public material only. No sensitive, confidential, regulated, or production evidence is copied here. |
| Current gate state | Open; no control effectiveness, legal compliance, publication readiness, or human approval is claimed. |

## Status Interpretation

The user approved the scenario and goal scope for workshop planning. That approval does not mean controls are designed, implemented, tested, effective, or legally compliant. Each row below names the responsible role, minimum evidence needed to clear the gate, and current status. Named individuals, authority, and many verification methods remain to be confirmed.

## Control, Accessibility, Operations, and Measurement Gates

| Gate | Requirement mapping | Accountable role(s) | Evidence needed to clear the gate | Status and next action |
|------|---------------------|---------------------|-----------------------------------|------------------------|
| Authentication and session lifecycle | NFR-001; FR-002; AC-003, AC-004, AC-013 | Identity/security owner and Product Owner | Approved identity provider and sign-in/session design; expiry, recovery, denial, and reauthentication rules; tested member/non-member boundaries; qualified security review. | **Open.** Confirm the provider, account/session contract, and named owners. |
| Role-based authorization and data access | NFR-001; FR-002, FR-004; AC-002 through AC-007, AC-013 | System owner, Identity/security owner, and Product Owner | Role-to-data/action matrix; server-side enforcement design; least-privilege API scopes; negative and cross-member access tests; audit evidence for denied access. | **Open.** Define permitted categories/actions and test the denial paths before integration approval. |
| Privacy, minimization, and Philippine Data Privacy Act review | NFR-001; AC-013 | Privacy officer or qualified privacy/legal reviewer, with Product Owner | Personal-data inventory and purpose; data-flow and access map; minimization, notice/consent where applicable, retention/disposal, rights, incident, and any cross-border/residency decisions; qualified legal/privacy review against applicable obligations. | **Open.** Determine applicable obligations and required assessments with qualified reviewers. No compliance determination is made here. |
| Approved-content governance and source integrity | FR-005; NFR-001; AC-008, AC-009, AC-013 | Content owner and service SMEs | Approved-source register; source owner and audience classification; version/freshness and revocation rules; retrieval eligibility; citation resolution and stale/unavailable-source tests. | **Open.** Identify source owners and approve a content lifecycle before indexing. |
| Grounded response and uncertainty behavior | FR-001, FR-005; NFR-001, NFR-003; AC-001, AC-009, AC-012 | Product Owner, content SMEs, and AI/QA lead | Versioned approved knowledge and test set; SME-adjudicated support/citation criteria; uncertainty, refusal, conflict, stale-source, and escalation results; aggregate or cohort-level evaluation. | **Open.** Approve evaluation criteria and sample before evaluating answer quality. |
| AI safety and prompt-injection resistance | NFR-001; AC-009, AC-013 | AI safety/Responsible AI lead and Security owner | Threat and misuse cases; system and retrieval trust boundaries; adversarial test cases; input/output handling; approved refusal/escalation behavior; monitoring and remediation ownership. | **Open.** Define the threat model and test evidence with qualified reviewers; no safety effectiveness is claimed. |
| UC03 loan-eligibility Responsible AI decision | FR-002, FR-003; NFR-001; AC-003, AC-013 | Product Owner, consulting the Responsible AI lead and system owner | Named decision on whether a separate Responsible AI assessment is required before product approval, with rationale and evidence; if required, completed assessment and mitigation evidence. | **Open decision.** Product Owner role is accountable; individuals are unidentified. Keep eligibility guidance conditional and not approved until recorded. |
| Privacy-conscious monitoring and audit logging | NFR-001, NFR-004; AC-011, AC-013 | Security, privacy, and operations owners | Approved event schema and purpose; redaction/minimization; access and integrity controls; retention/deletion; alerting and incident workflows; tested event coverage for identity, retrieval, model, API, and transaction outcomes. | **Open.** Define the required events and controls; do not capture unnecessary prompt text, tokens, or member values by default. |
| Reliability, recovery, and service operations | NFR-001; FR-002, FR-004; AC-005, AC-007, AC-013 | Service owner, SAP/system owner, and operations lead | Owner-approved availability/recovery objectives; model, retrieval, identity, and API failure handling; runbooks, escalation coverage, service dependencies, and recovery tests. | **Open.** No availability, recovery, or operating support targets were supplied. |
| Performance and capacity | NFR-002; AC-010 | Product Manager, SME, Analytics/QA, and platform owner | Approved timing boundary, percentile, exclusions, workload profile, volume/concurrency assumptions, representative test environment, instrumentation, baseline, and reproducible load results. | **Open.** The five-second UC01 target is a workshop goal; p95 is only a candidate interpretation. No performance is measured. |
| Bilingual answer evaluation | NFR-003; FR-001; AC-001, AC-012 | Filipino/English SMEs, Product Owner, and QA | Approved, versioned English and Filipino evaluation set; language-specific criteria; SME adjudication; citation and grounded-claim checks; aggregate/cohort reporting and sample sufficiency. | **Open.** The prototype displays fixed language examples only; it is not an evaluation set or proof of language quality. |
| Accessibility and mobile usability | NFR-003; FR-001, FR-004; AC-001, AC-006, AC-007, AC-012 | Accessibility lead and Product Owner | Applicability and required conformance level; supported mobile platforms/input modes; test plan for keyboard/switch, screen reader, focus, language metadata, status announcements, and qualified review evidence. | **Open.** WCAG 2.2 is a candidate reference only; standard, level, platforms, and named reviewer are unresolved. No conformance is claimed. |
| Metric and evaluation governance | NFR-004; AC-010, AC-011, AC-012 | Product Manager owns definitions; Analytics/QA calculates; relevant SMEs and system owners provide source evidence | For each goal: approved numerator, denominator, source, accountable owner, evaluation window, eligible population, baseline or explicit unavailability, sample sufficiency, and versioned evaluation rules where needed. | **Open.** Ten targets are workshop goals. No baseline, owner name, achieved value, or approved reporting contract is established. |
| Transaction authorization and outcome integrity | FR-004; NFR-001; AC-004 through AC-007, AC-013 | Product Owner, System owner, and Security owner | Supported-action catalogue; permission checks before preparation and initiation; preview content; explicit confirmation; duplicate prevention; authoritative backend result; cancellation and unknown-outcome recovery tests. | **Open.** Prototype interactions are simulated only; no transaction endpoint or authorization contract is verified. |

## Provisional Publication Assumptions

These are inputs for a later publication-readiness exercise, not selected routes or readiness findings.

| Topic | Provisional workshop position | Accountable role(s) | Evidence or decision needed |
|-------|-------------------------------|---------------------|-----------------------------|
| Marketplace offer model | SaaS and Azure Managed Application remain candidate paths. Neither is selected because the hosting, tenancy, customer-control, support, and data-residency model is unknown. | Product Owner, technical lead, publisher | Confirm the product boundary, operating model, supported offer types, publisher status, customer deployment expectations, and current Microsoft guidance. |
| Microsoft 365 Copilot Agent Store | A potential companion agent may be evaluated; it is not approved as a product channel or replacement for the existing mobile app. | Product Owner, tenant administrator, agent owner | Confirm supported agent type, packaging and backend binding, identity delegation, tenant-admin approval, consent boundaries, governance, and current Store rules. |
| Commercial and publisher readiness | Unknown. No price, cost, fee, tax, offer eligibility, account status, or co-sell qualification is established. | Business owner, Product Manager, finance, publisher | Reconcile evidence in the shared monetization plan and verify account-specific information in authoritative Partner Center systems before any commitment. |
| Security, privacy, accessibility, Responsible AI, legal, and support gates | Required review topics, not passed gates. | Qualified owners for each domain | Retain approved evidence, named accountable reviewers, and explicit decisions before a future offer or deployment approval. |
| Microsoft IQ | No workshop requirement or evidence establishes relevance. | Product Owner and technical lead | Assess only if a concrete requirement emerges; do not add it as a presumed dependency. |

Detailed route comparison, current policy checks, account-specific verification, and publication sequencing are deferred to P06-T01. Do not configure, submit, or publish an offer in this workshop.

## Review and Handoff Gate

- [ ] Reviewed by accountable product, technical, security, privacy, accessibility, operations, and publication owners.

This draft does not certify controls, satisfy legal obligations, authorize production integration, or establish Marketplace or Agent Store eligibility.
