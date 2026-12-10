---
title: Use Microsoft Entra ID for Authenticated Member Access
description: Proposed identity direction for authenticated member access in the insurance services conversational assistant.
id: '0001'
status: proposed
proposed_date: '2026-12-10'
date: '2026-12-10'
deciders:
  - "Fictional placeholder only: Alex Example (Product Owner; no actual approval)"
  - "Fictional placeholder only: Jordan Example (Solution Architect; no actual approval)"
consulted:
  - "Fictional placeholder only: Morgan Example (Identity/Security Reviewer; no actual consultation)"
  - "Fictional placeholder only: Taylor Example (Mobile/System Owner; no actual consultation)"
informed:
  - "Fictional placeholder only: Riley Example (Member Services Operations; not actually notified)"
tags:
  - authentication
  - member-access
  - chat-interface
supersedes: null
superseded-by: null
related:
  - path: ../../../.copilot-tracking/brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md
    relation: influenced-by
  - path: ../../../.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md
    relation: influenced-by
  - path: ../../../.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/map-journey.md
    relation: informational
  - path: ../../../.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prototype.html
    relation: informational
asr_triggers:
  - kind: security
    evidence: BRD BR-002; PRD FR-004, NFR-001, AC-004.
    note: The identity direction affects authentication, authorization, and the member-data trust boundary.
  - kind: compliance
    evidence: BRD CON-003 and the user-stated Philippine Data Privacy Act obligation.
    note: A named privacy-law obligation is in scope; applicability and compliance remain unassessed.
  - kind: availability
    evidence: BRD BR-002 and PRD FR-002/FR-004.
    note: Authenticated member access depends on an identity service; outage and recovery behavior remain to be designed.
success_criteria:
  - metric: Member-only access control coverage
    target: No member-specific data or action is available without successful authentication and authorization for the request.
    measurement_window: Architecture and security review, then integration testing before acceptance.
    source: BRD BR-002; PRD FR-004 and AC-004.
  - metric: Privacy and compliance review readiness
    target: Qualified reviewers document applicability, required controls, and evidence before acceptance; no compliance claim is made without review.
    measurement_window: Before ADR acceptance or product approval.
    source: BRD CON-003; PRD NFR-001 and AC-013.
  - metric: Identity failure behavior readiness
    target: Identity outage, recovery, and user-facing behavior are defined and reviewed before implementation.
    measurement_window: Architecture review before implementation.
    source: BRD reliability requirements and PRD statement that reliability targets were not supplied.
affected_components:
  - Existing mobile application; identity integration is unverified.
  - Insurance-services conversational assistant and chat-based experience.
  - Microsoft Entra identity boundary; product variant and tenant are unresolved.
  - Proposed member-service and SAP/API integrations; contracts and authorization mapping are unresolved.
---

## Context

> User direction recorded in the ADR session state: use Entra for authenticated users and keep the UI/UX chat-based. The chat experience is a product constraint, not a second architecture decision.
> Evidence: the BRD states that member-specific information and actions require authentication and role-based authorization (BR-002).
> Evidence: the PRD requires authentication and role-based authorization before member information or actions (FR-004, AC-004), while detailed controls remain open (NFR-001).
> Evidence: the BRD and PRD describe a proposed English/Filipino chat assistant using Azure AI/RAG, approved knowledge with citations, and SAP/API integration; these are directions, not verified implementations or contracts (BRD CON-001/CON-002; PRD FR-001/FR-005).
> Evidence boundary: the BRD and PRD are workshop drafts. They do not establish an Entra tenant, product variant, protocol, claims contract, role mapping, API authority, implementation, or compliance result.

The product artifacts describe a proposed English- and Filipino-language assistant in the existing mobile application. Public users would ask general service questions; authenticated members would request permitted account information, transaction status, eligibility guidance, and supported transaction initiation. The brief proposes Azure AI services, RAG, approved knowledge with citations, and API-based SAP integration.

This ADR resolves only the identity direction for member access. It does not select specific Azure AI services, a RAG design, a SAP/API contract, or production topology. Those remain proposals or requirements pending owner confirmation. The decision must not imply that an identity provider, integration contract, or security control has already been implemented or approved.

## Evidence and UX Boundaries

| Source | Relevant evidence | Boundary |
|--------|-------------------|----------|
| BRD | BR-001/BR-002 distinguish public and member data; CON-002/CON-003 record proposed Azure AI/RAG/SAP integration and security/privacy obligations. | Draft requirements; system contracts, control evidence, and legal interpretation remain open. |
| PRD | FR-002/FR-004 and AC-002/AC-004 require authentication and role-based authorization before member data or actions; AC-013 requires owner-reviewed evidence. | Draft requirements; no acceptance tests or qualified review are reported as complete. |
| UX journey | Describes a possible public/member journey and highlights unknown roles, sources, and failure behavior. | Partial future-state hypothesis; no interviews, usability sessions, analytics, or current-state observation were supplied. |
| UX prototype | Shows simulated public/member modes, unsupported-answer and outage states, transaction preview/cancel, escalation, and synthetic citations/results. | Non-production mock only. It has no real authentication, AI/model, SAP/API, external service, approved content, or user validation. |

The prototype's member-mode control is not an authentication or authorization mechanism. Its transaction and recovery interactions are examples for discussion, not approved product behavior.

## Conceptual Boundary (ASCII)

The following is illustrative only. Azure AI/RAG and SAP/API are user-stated directions, not confirmed service selections or integration design.

```text
+-------------------+       +----------------------------+       +----------------------------+
| Public question   |------>| Chat-based assistant        |------>| Azure AI / RAG direction    |
+-------------------+       +----------------------------+       +-------------+--------------+
                                                                         |
                                                                         v
                                                           +----------------------------+
                                                           | Approved knowledge sources |
                                                           | Citation rules unresolved  |
                                                           +----------------------------+
                                                                         |
                                                                         v
                                                           +----------------------------+
                                                           | Cited public response       |
                                                           +----------------------------+

+-------------------+       +----------------------------+       +----------------------------+
| Member request    |------>| Entra identity direction    |------>| Assistant member path      |
+-------------------+       | Tenant and flow unresolved  |       +-------------+--------------+
                            +----------------------------+                     |
                                                                                v
                                                           +----------------------------+
                                                           | Role authorization required |
                                                           | Enforcement unresolved      |
                                                           +-------------+--------------+
                                                                         |
                                                                         v
                                                           +----------------------------+
                                                           | Proposed SAP/API path       |
                                                           | Contracts unverified        |
                                                           +----------------------------+
```

The public/member paths are proposed boundaries. The exact authentication sequence, authorization enforcement point, retrieval design, and API relationships require owner confirmation.

## Decision Drivers

* Follow the user's explicit direction to use Entra for authenticated users.
* Preserve the business rule that member-specific information and actions require authentication and role-based authorization.
* Keep the public/member boundary distinct within the proposed chat experience.
* Avoid inventing tenant, protocol, role, claim, mobile integration, or deployment details.
* Require qualified security and privacy review before treating this direction as approved or compliant.

## Considered Options

* Use Microsoft Entra ID for authenticated member access.
* Reuse an existing mobile-app identity provider if an approved provider and contract are confirmed.
* Defer member authentication and limit the assistant to public information.

## Decision Outcome

Chosen option: **Use Microsoft Entra ID for authenticated member access**, as the proposed identity direction. This follows the user's instruction and the BRD/PRD requirement for authenticated, role-authorized member requests. It does not select an Entra product variant, tenant, authentication protocol, claims contract, role model, app integration, or deployment design. The chat-based UI/UX remains a user-specified product constraint.

The user authorized proceeding with assumed confirmations and fictional names for the workshop. This is not actual approval by the fictional role placeholders or by any customer, product owner, architect, security reviewer, privacy reviewer, or compliance authority. The ADR remains **proposed** pending real review.

| Decision driver | Entra ID direction | Existing provider if confirmed | Public-only assistant |
|-----------------|--------------------|------------------------------|-----------------------|
| Follows the user's stated identity direction | Yes | Conditional; would require a new decision | No |
| Enables the requested member-specific scope | Potentially; implementation and authorization remain open | Potentially; provider and contract are unknown | No |
| Uses a verified current integration contract | No contract supplied | No contract supplied | Not applicable to member access |
| Preserves the public/member boundary | Requires design and tests | Requires design and tests | Yes, by excluding member access |

### Consequences

* Good, because the proposed identity direction is explicit and aligns with the requested authenticated member capabilities.
* Good, because the decision leaves unresolved integration details visible instead of implying they are known.
* Bad, because the Entra product variant, tenant, protocol, lifecycle, claims, role mapping, and mobile integration still require owner decisions.
* Bad, because identity availability and recovery behavior become design concerns for member access.
* Bad, because selecting Entra does not establish privacy compliance, control effectiveness, or implementation readiness.

### Confirmation

Before this ADR can be accepted, actual product and architecture decision-makers must confirm the Entra product variant, tenant and app ownership, authentication flow, identity lifecycle, and role/claims mapping. Qualified security and privacy reviewers must review the access boundary, failure behavior, applicable requirements, and evidence. Integration tests must demonstrate that requests without adequate authentication or authorization disclose no member-specific information and initiate no action, consistent with PRD AC-004. No such review or test is evidenced here.

## Pros and Cons of the Options

### Use Microsoft Entra ID for authenticated member access

* Good, because it follows the user's explicit direction.
* Good, because it provides a named identity boundary for the proposed member-only path.
* Neutral, because the actual Entra tenant and product variant are not established.
* Bad, because identity integration and authorization design remain unresolved.
* Bad, because availability, recovery, security, and privacy controls have not been assessed.

### Reuse an existing mobile-app identity provider if confirmed

* Good, because a verified provider could align with an existing sign-in experience.
* Neutral, because the supplied evidence does not identify an existing provider or its contract.
* Bad, because it does not follow the requested Entra direction unless an approved relationship is established.
* Bad, because role and data authorization would still need owner decisions and testing.

### Defer member authentication and limit the assistant to public information

* Good, because it avoids member-data access until an identity and authorization design is verified.
* Neutral, because it could be a temporary scope boundary if approved by product owners.
* Bad, because it excludes the requested member self-service capabilities.
* Bad, because it does not meet the user's direction for authenticated users.

## Risks and Mitigations

| Risk | Proposed mitigation or evidence needed |
|------|----------------------------------------|
| Member data or actions are exposed to a public or insufficiently authorized session. | Define an owner-approved role/access matrix and verify denial behavior against PRD AC-002, AC-004, and AC-013. |
| An assumed Entra capability or integration is unavailable in the actual mobile application. | Confirm tenant, product variant, application ownership, protocol, and integration contract with actual system owners before implementation. |
| Identity service failure prevents members from using the assistant or leaves a request in an uncertain state. | Define outage, recovery, and transaction-safe behavior before implementation; do not report an unverified result as confirmed. |
| The workshop prototype's simulated member mode or transaction preview is mistaken for a real security control or approved workflow. | Treat the prototype only as a discussion aid; verify real authentication, authorization, denial, confirmation, and recovery behavior against owner-approved requirements. |
| The decision is mistaken for privacy or security approval. | Keep status proposed and require qualified architecture, security, privacy, and compliance review before adoption or release. |
| Workshop assumptions are mistaken for customer evidence. | Preserve source references and the session evidence boundary; validate user needs and controls with actual owners and users. |

## Rollback / Exit Strategy

If the selected Entra integration cannot be approved or does not meet the verified access requirements, do not enable member-specific data or actions. A public-information-only mode may be considered only after product owners approve that scope and its user-facing behavior. Replacing Entra with another provider requires a new decision or a revision approved through the ADR process. No production rollout or rollback sequence is specified by this workshop draft.

## Affected Components

* The existing mobile application, whose identity and integration behavior have not been inspected.
* The chat-based insurance-services assistant, including its public/member request boundary.
* The proposed Azure AI/RAG and approved-knowledge path, with service choices, content governance, and citation rules unresolved.
* Microsoft Entra identity configuration, with tenant, product variant, protocol, and lifecycle unresolved.
* Member-service and proposed SAP/API integrations, with authoritative contracts and role enforcement unresolved.
* Monitoring and audit surfaces for access decisions, with event scope, retention, and ownership unresolved.

## More Information

* [Business requirements draft](../../../.copilot-tracking/brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)
* [Product requirements draft](../../../.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)
* [UX journey draft](../../../.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/map-journey.md)
* [Non-production UX prototype](../../../.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prototype.html)
* [ADR session state](../../../.copilot-tracking/adr-plans/bfsi-use-case-enhancement/state.json)

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive tool only. It does not provide legal, regulatory, architectural, or
> compliance advice and does not replace architecture review boards, design authorities, technical leadership, legal
> counsel, or other qualified human reviewers. The output consists of suggested decisions, considered options,
> consequences, and lineage metadata to support a user's own architecture decision-making. All Architecture Decision
> Records, supersession lineage, ASR trigger evaluations, and handoff work items generated by this tool must be
> independently reviewed and validated by appropriate architecture and engineering reviewers before adoption. Outputs
> from this tool do not constitute architectural approval, design sign-off, or compliance certification.

- [ ] Reviewed and validated by a qualified human reviewer
