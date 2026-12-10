<!-- markdownlint-disable-file -->
# Lean Canvas: hve-innovation-a

| Field | Value |
|-------|-------|
| Status | Draft - human review required |
| Session name | hve-innovation-a |
| Topic | BFSI Use-Case Enhcnacement |
| Date | 2026-12-10 |
| Evidence location | .copilot-tracking/research/workshop-input/ |

This is a workshop input draft based on the user-provided scenario brief. The proposal has not been independently validated and is not evidence that the underlying problem, value, feasibility, or compliance has been established. No generic starter scenario has been adopted.

| Canvas dimension | Evidence-based entry | Follow-up needed |
|------------------|----------------------|------------------|
| Problem | Unknown. The brief requests an app enhancement but does not state the current user pain, frequency, impact, or cost of doing nothing. | Describe the current workflow and pain, with approved evidence and impact. |
| Target customer segments | User-stated audiences: public users and authenticated members. Specific member types, payer, and decision-maker are unknown. | Identify affected member segments, public-user scope, payer, and decision-maker. |
| Value proposition | Proposed value: English/Filipino, context-aware answers with citations plus authenticated member self-service. Achieved accuracy or business benefit is not demonstrated. | State which benefit matters to each segment and how it will be proven. |
| Core offering | User-proposed assistant in the existing mobile app. Public users ask about services, policies, benefits, loans, pensions, and claims. Authenticated members may retrieve personalized information, check transaction status, receive eligibility guidance, and initiate supported transactions. Proposed stack: Azure AI, RAG, APIs to SAP/ERP, approved knowledge with citations. Feasibility is unverified. | Confirm exact knowledge sources, member-data boundaries, supported transactions, eligibility scope, integration feasibility, and escalation paths. |
| Channels | User-stated channel: the customer's existing mobile application. App identity, discovery, onboarding, and support channels are unknown. | Confirm the app and how users access and get help with the assistant. |
| Revenue model | Unknown. No payer, revenue stream, pricing, or value-capture model is supplied. | Confirm who pays and how the service creates or captures value. |
| Costs | No cost estimates are supplied. Potential cost drivers inferred from the proposed components include Azure AI usage, knowledge-source preparation, SAP/ERP integration, and safety/monitoring/audit operations. | Validate cost drivers, estimates, dependencies, and operational ownership. |
| Success metrics | No approved measures, baselines, targets, timeframes, owners, or sources are supplied. Candidate measures for review: answer correctness and citation validity; answer quality in English and Filipino; completion of supported member tasks; access-control test results and audit-log completeness. | SME/PM and qualified reviewers select measures and define baselines, targets, timeframe, source, owner, and method. |
| Unique advantage | Potential differentiators to test: existing-app channel, bilingual interaction, cited approved knowledge, and SAP/ERP-connected member tasks. No comparison establishes that these are unique. | Compare with current alternatives and provide evidence for any durable advantage. |

## Facts and Assumptions

* User-provided brief (U1; not independently verified): The customer wants an assistant in an existing insurance-services app, with bilingual public information and additional authenticated-member capabilities, using approved sources, citations, Azure AI/RAG, and SAP/ERP APIs.
* Assumption for review: Public users are limited to general information, while personalized member data and member transactions are restricted to authenticated, authorized roles. Confirm the exact access matrix and controls.
* Potential metric and cost-driver ideas above are hypotheses derived from the proposed capabilities, not approved success criteria or estimates.
* Compliance status: Philippine Data Privacy Act compliance and enhanced security are requirements stated by the user, not assessed or verified here.
* Evidence boundary: Do not copy sensitive, regulated, confidential, or production evidence into the repository. Use only approved material when resolving open items.

## Open Questions for Human Review

* What current workflow problem and measurable impact motivate the assistant?
* Which member subsegments and public-user tasks are in scope, and who pays or makes the decision?
* Which candidate measures should become approved success metrics, with what baseline, target, timeframe, owner, and source?
* Which knowledge sources are approved, and what are the public/member access boundaries?
* Which exact eligibility guidance and transactions may be performed, with what authorization, confirmation, and failure handling?
* What concrete security and privacy acceptance criteria and qualified review evidence are required before making a compliance claim?

## Not Adopted

The repository's Relationship Manager Intelligence scenario is a fallback for participants who do not bring a project. The session context does not select it, so it is not evidence for this canvas.

## Source Notes

* `.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md` `Evidence Boundary`; `Production Output Roots`
* `.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md` Findings F9-F14; Evidence C11-C20 and U1
* `docs/getting-started/partner-workshop-role-tracks.md` `Marketplace Lean Canvas as Workshop Input`
