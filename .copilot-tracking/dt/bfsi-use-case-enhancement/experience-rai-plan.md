---
title: "Experience Draft Plan: Insurance Services Assistant"
description: "Design Thinking plan for refining the assistant experience with concept-stage Responsible AI safeguards."
ms.date: 2026-12-10
---
<!-- markdownlint-disable-file -->

## Artifact Context

* Project: `bfsi-use-case-enhancement`
* Status: Draft for human review
* Target experience draft: `.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md`
* Related journey: `.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/map-journey.md`
* Evidence boundary: `.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md`

## Purpose and Limits

Refine the proposed chat experience with candidate Responsible AI requirements, potential harms, mitigation ideas, and validation needs. The flow is a workshop hypothesis, not a confirmed customer journey, production design, control assessment, compliance determination, or release decision.

The draft is based on the approved workshop extracts and existing BRD, PRD, ADR, UX handoff, and synthetic prototype. No sensitive, confidential, regulated, or production evidence was copied. The original Use Case.docx was not re-read; its scenarios and proposed targets are represented only through the research and requirements artifacts.

## Evidence Summary

| Class | Evidence |
|-------|----------|
| Reported | The user brief and draft requirements describe a chat assistant in an existing mobile application, English and Filipino interaction, approved-source answers with citations, and member requests requiring authentication and role-based authorization. |
| Reported | The proposed scope includes eligibility guidance and supported transaction initiation, plus privacy, AI safety, content governance, monitoring, and audit requirements. |
| Observed | The existing prototype labels member mode, citations, account values, outage handling, and transaction actions as synthetic or simulated. It has no real authentication, AI, SAP/API, external service, approved content, or user validation. |
| Assumed | Source-grounded, appropriately uncertain responses and clear recovery paths are desirable experience safeguards. Validate wording and recourse with users and accountable owners. |
| Unresolved | Actual customer and participant groups, current workflows, member roles, data categories, source and API authority, human decision owners, accessibility standard, evaluation thresholds, and operating controls are not confirmed. |

Primary sources: [session context](../../research/2026-12-10/hve-innovation-a-session-context.md), [latest research](../../research/2026-12-10/bfsi-use-case-enhancement-research.md), [draft BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md), [draft PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md), [proposed identity ADR](../../../docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md), [UX handoff](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md), [synthetic prototype](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prototype.html), [NIST AI RMF Map reference](../../../.github/skills/rai/rai-standards/references/nist-ai-rmf-map.md), [Measure reference](../../../.github/skills/rai/rai-standards/references/nist-ai-rmf-measure.md), [Manage reference](../../../.github/skills/rai/rai-standards/references/nist-ai-rmf-manage.md), and [telemetry foundations](../../../.github/skills/shared/telemetry-foundations/SKILL.md).

## Candidate RAI Experience Requirements

These are proposed design and evaluation requirements, not completed NIST mappings or verified controls. They use the NIST AI RMF 1.0 trustworthiness characteristics as a planning lens. The formal RAI assessment remains at scoping; risk tier, mapped standards, threat findings, and control effectiveness are not established.

| ID | Candidate requirement | Experience implication | Evidence or decision needed |
|----|-----------------------|------------------------|----------------------------|
| RAI-EXP-01 | Answers must be supported by approved, current sources, and the user must be able to inspect the citation. | Show a usable citation for supported answers. For absent, conflicting, stale, or irrelevant source support, state that the answer cannot be verified instead of filling the gap. | Content owner, approval and freshness rules, citation contract, and SME evaluation method. PRD FR-001/FR-005 and AC-001/AC-008/AC-009. |
| RAI-EXP-02 | The assistant must distinguish informational guidance from an authoritative decision. | Keep eligibility guidance conditional on an owner-approved authoritative source. Do not imply approval, denial, or guaranteed eligibility. Offer an accountable human route when authority is missing. | Product and system owners must identify the decision authority and whether any final decision is in scope. PRD FR-002/FR-003 and AC-006; research F17. |
| RAI-EXP-03 | Personal information and member actions must stay within the authenticated and authorized request. | Keep the public path free of member data. Verify authorization before retrieval or action, minimize displayed data, and fail closed on missing or expired authorization. Entra is a proposed identity direction, not a configured control. | Confirm roles, data categories, authorization enforcement, session behavior, and privacy review. BRD BR-001/BR-002; PRD FR-004/NFR-001; ADR-0001. |
| RAI-EXP-04 | English and Filipino quality must be evaluated rather than assumed equivalent. | Preserve the selected language where supported; make unclear language or intent visible and offer clarification. Test source coverage, answer quality, citations, refusal, and recovery separately by language. | Bilingual, SME-adjudicated evaluation set, language-quality acceptance method, and accountable reviewers. PRD NFR-003/AC-012. |
| RAI-EXP-05 | Users must be able to tell what the assistant knows, what it cannot verify, and what action has or has not occurred. | Distinguish cited information from unavailable or uncertain results. Do not describe a transaction as complete until the authoritative backend confirms it. Provide an approved correction or human-support path. | Approve user-facing wording, escalation route, appeal/feedback owner, and transaction state contract. PRD AC-005/AC-009; UX handoff. |
| RAI-EXP-06 | The model must not be the authority for access control or transaction permission. | Restrict member retrieval and actions through independently enforced authorization and an owner-approved action scope. Treat retrieved documents as information, not instructions to execute. | Security/system-owner design and adversarial tests for unauthorized requests and untrusted retrieved content. ADR-0001; proposed Azure AI/RAG and SAP/API direction remains unverified. |
| RAI-EXP-07 | Monitoring and audit evidence must not expose unnecessary personal data. | Avoid raw prompts, account values, credentials, or direct identifiers in routine telemetry. Define approved audit fields, redaction, access, retention, and incident review before release. | Privacy, security, and operations approval of the telemetry and audit policy. PRD NFR-004/AC-013; telemetry foundations. |
| RAI-EXP-08 | The experience must have an accessible, understandable recovery path. | Ensure answer, citation, loading, refusal, identity, outage, confirmation, and cancellation states are perceivable and operable. Do not assume chat is suitable for every person; provide only an owner-approved alternative route. | Validate with representative users and qualified accessibility reviewers; confirm platforms, standards, and alternative service routes. UX handoff; no user or accessibility testing supplied. |

## Potential Harms and Mitigation Ideas

No likelihood or severity ratings are assigned. These are candidate harms to validate with affected users and accountable owners.

| Potential harm | Who or what could be affected | Mitigation idea | Planned draft update |
|----------------|-------------------------------|------------------|----------------------|
| A plausible but incorrect, stale, or mis-cited answer leads a person to misunderstand a benefit, policy, claim, or service step. | Public users and members; actual affected populations are not established. | Use governed sources and visible citations; abstain when evidence is missing or conflicting; provide an approved route to verify. | Strengthen unsupported, stale, and conflicting-source states and add source-governance questions. |
| Eligibility guidance is mistaken for an official decision or is based on an unverified comparator. | Members seeking eligibility information. | Do not present an approval or denial; require verified authority, explain limits, and route unresolved cases to the accountable human decision owner. | Preserve a guidance-only boundary until owners decide otherwise; record decision authority as unresolved. |
| Member information is disclosed to the wrong person or across public/member contexts. | Members and other people whose information may be included in an account or service record. | Enforce authorization outside model-generated text, scope each request, minimize data, deny by default, and test cross-user/session isolation. | Add explicit authorization-before-retrieval and session-expiry recovery states; Entra remains a proposed direction. |
| An unintended, repeated, or falsely reported transaction changes an account or service state. | Members and service operations. | Use an allowlisted action scope, an explicit review-and-confirm step, cancellation before initiation, safe duplicate handling, and authoritative backend status. Do not retry an unknown outcome without an approved rule. | Clarify that request, confirmation, pending, failure, and completion are distinct states. |
| English and Filipino responses differ in accuracy, source coverage, refusal behavior, or clarity. | Users of either supported language; differences are not measured. | Build and review bilingual evaluation data; analyze results per language and supported intent; set thresholds with accountable owners before release. | Add language-specific quality and citation checks; do not report an aggregate as proof of parity. |
| An authoritative tone or unclear uncertainty causes over-reliance on an unverified response. | Users making service or financial decisions. | Identify the assistant and source, communicate uncertainty plainly, separate information from decisions, and make correction or human escalation accessible. | Add explicit uncertainty and escalation content to answer and failure states. |
| Sensitive details in questions, answers, or audit records are retained or exposed unnecessarily. | Members and people referenced in conversational content. | Minimize collection and display; default-deny raw conversational content in telemetry; use approved redaction, access, and retention controls. | Add a privacy-preserving monitoring requirement and leave legal applicability and retention decisions to qualified owners. |
| Retrieved content contains inaccurate, malicious, or instruction-like text that steers an answer or action. | Users, source owners, and connected systems. | Govern and validate sources; treat retrieved text as untrusted data; keep authentication, authorization, and action validation outside the model; provide source withdrawal and incident handling. | Add a content-integrity risk and a source correction/withdrawal question. |
| A chat-first design or unclear status/citation controls prevent some people from completing a task. | Potentially affected users are unknown; do not infer a specific excluded cohort. | Test actual mobile interaction states with representative users and assistive technologies; define an approved alternative service route. | Add accessibility validation for language, focus, status announcements, text scaling, and recovery states. |

## Draft Update Plan

The existing [prepare-handoff](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md) is the experience draft to update. Keep its future-state and human-review labels. Do not treat the prototype's simulated controls as implemented requirements.

1. Retain the public/member boundary and make the authorization check precede any member-data retrieval or action.
2. Expand the unsupported-answer flow to cover missing, stale, conflicting, and unverifiable sources, with an approved escalation route.
3. Keep eligibility guidance separate from final eligibility decisions until a source and decision owner are confirmed.
4. Separate transaction preview, explicit confirmation, cancellation, pending status, failure, and backend-confirmed completion.
5. Add bilingual evaluation and accessibility checks as proposed release evidence, with owners and thresholds still open.
6. Add privacy-preserving audit and monitoring requirements, including data minimization and redaction, without inventing fields or retention periods.
7. Record source correction, user feedback, incident response, and service-disable behavior as owner decisions before a production claim.

The update is a content-level handoff refinement, not a new interface composition or a visual redesign. The `map-journey.md` remains a partial future-state hypothesis and should not be presented as user-validated.

## Validation Plan

* Validate the current problem, tasks, language needs, and recovery expectations with partner SMEs and representative users before treating assumptions as findings.
* Use an approved, versioned, bilingual, SME-reviewed set to test answer grounding, citation validity, uncertainty, and refusal across supported and unsupported intents. Define acceptance thresholds and owners first.
* Test public/member boundaries, role and session failures, data minimization, source conflicts, stale content, and untrusted retrieved content without using production personal data in workshop artifacts.
* Test eligibility requests against an owner-confirmed source and human decision boundary. Do not use agreement with an unverified API as proof of correctness.
* Test transaction confirmation, cancellation, duplicate submission, timeout, pending status, and backend-confirmed completion with the system owner before enabling any external action.
* Review accessibility and language behavior on confirmed mobile platforms with qualified reviewers and human participants. No conformance or fairness result is available yet.
* Agree privacy-preserving telemetry, audit access, retention, incident response, feedback ownership, and a way to suspend unsafe content or behavior before product approval.

No numerical acceptance thresholds are added. Existing U2 targets remain workshop proposals without validated baselines, definitions, owners, or evaluation evidence.

## Decisions and Open Questions

* Confirm the actual customer, partner/user groups, current mobile channel, and the tasks represented by the seven workshop scenarios.
* Identify accountable Product, Content, System, Security, Privacy, Responsible AI, Accessibility, and Service Operations roles.
* Confirm data categories, purpose, source/API authority, authorization rules, and whether any automated eligibility decision or transaction action is intended.
* Define source approval, version/freshness, citation, correction, and withdrawal rules.
* Approve bilingual evaluation methods, task coverage, fairness analysis boundaries, success thresholds, and release owners.
* Define privacy notice, data minimization, retention, audit fields/access, redaction, and incident response with qualified privacy and legal reviewers.
* Confirm accessibility standards, supported platforms, participant coverage, and non-chat alternatives.
* Complete the formal RAI assessment phases before any risk tier, compliance conclusion, control effectiveness, or release readiness is asserted. The current RAI session is at Phase 1 scoping; Phase 2 classification and later mapping remain pending.

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [x] Reviewed and validated by a qualified human reviewer
