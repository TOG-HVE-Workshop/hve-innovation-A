<!-- markdownlint-disable-file -->
# Lean Canvas: hve-innovation-a

| Field | Value |
|-------|-------|
| Status | Draft - human review required |
| Session name | hve-innovation-a |
| Topic | BFSI Use-Case Enhcnacement |
| Date | 2026-12-10 |
| Evidence location | .copilot-tracking/research/workshop-input/ |

This is a workshop input draft based on the user-provided scenario brief and Use Case.docx. The user approved the currently documented scenarios, thresholds, and assumptions as in-scope goals for the sequential workshop. This approval does not validate customer pain, realized outcomes, measurements, feasibility, API authority, or compliance. Preserve the attachment's original sample/proposed labels as source attribution. No generic starter scenario has been adopted.

| Canvas dimension | Evidence-based entry | Follow-up needed |
|------------------|----------------------|------------------|
| Problem | Workshop-approved scope includes seven sample problem statements from Use Case.docx: manual support for general benefit/policy/service questions; multiple screens for loan balances; difficulty understanding loan eligibility; tracking claims and requirements; finding pension information and schedules; navigating forms; and fragmented policy/FAQ/circular repositories. They remain sample statements, not verified customer pain. | Use the workshop to identify which problems occur for actual users, with frequency, impact, current workflow, and cost of inaction. |
| Target customer segments | U1 proposes public users and authenticated members. U2's examples focus on members, with pensioners specifically in UC05. The partner identity, precise member segments, payer, and decision-maker are unconfirmed; UC01/UC03 name GSIS but do not confirm it as the customer. | Confirm the partner, affected member groups, public-user scope, payer, and decision-maker. |
| Value proposition | U1 proposes bilingual English/Filipino cited assistance and authenticated member self-service. U2 lists expected benefits: 24/7 self-service, easier natural-language loan access, eligibility guidance, claim visibility, pension accessibility, guided transactions, and more consistent approved/current information. The user approved these for workshop planning; no realized benefit is demonstrated. | Test which benefits matter to each segment and how they could be measured against current performance. |
| Core offering | Workshop-approved concept: an assistant in the existing mobile app using Azure AI/RAG, approved knowledge with citations, and SAP/ERP APIs. U2 details seven scenarios: general inquiries, loan balance, loan eligibility, claims status, pension inquiries, guided transactions, and knowledge management across policies, FAQs, circulars, and other repositories. GSIS identity/API authority and technical feasibility remain unverified. | Examine the approved scope, knowledge sources, member-data boundaries, transaction list, authoritative eligibility source, integration feasibility, and escalation paths with the relevant owners. |
| Channels | User-stated channel: the customer's existing mobile application. App identity, discovery, onboarding, and support channels are unknown. | Confirm the app and how users access and get help with the assistant. |
| Revenue model | Unknown. No payer, revenue stream, pricing, or value-capture model is supplied. | Confirm who pays and how the service creates or captures value. |
| Costs | No cost estimates are supplied. Potential cost drivers inferred from the proposed components include Azure AI usage, knowledge-source preparation, SAP/ERP integration, and safety/monitoring/audit operations. | Validate cost drivers, estimates, dependencies, and operational ownership. |
| Success metrics | U2 proposes these targets, which the user approved as workshop goals only: UC01 >=70% inquiry containment and <=5-second response; UC02 >=90% successful API retrieval and >=30% fewer navigation steps; UC03 >=95% agreement with GSIS eligibility API results; UC04 >=80% self-service resolution; UC05 >=85% successful inquiry completion; UC06 >=60% guided transaction completion; UC07 >=95% citation coverage and >=90% grounded-answer accuracy. They are not measured results or complete operational success measures. Baselines, denominators, measurement windows, owners, and general methods are absent. | SME/PM define each population, denominator, baseline, timeframe, source, owner, and method; clarify resolution/containment, latency boundaries, answer evaluation, API authority, and whether to retain or revise each goal. |
| Unique advantage | Potential differentiators to test: existing-app access, bilingual cited answers from approved knowledge, member self-service, and lower-friction workflows. U2 states expected benefits but provides no comparison or evidence of durable uniqueness. | Compare with current alternatives and provide evidence for any durable advantage. |

## Facts and Assumptions

* User-provided brief (U1; not independently verified): U1 proposes an assistant in an existing insurance-services app, with bilingual public information and additional authenticated-member capabilities, using approved sources, citations, Azure AI/RAG, and SAP/ERP APIs.
* User-provided attachment (U2; not independently verified): `Use Case.docx` labels seven entries as sample business problems, expected business value, and proposed success metrics. It names GSIS in UC01 and UC03; this does not confirm the partner's identity or an authoritative/available API.
* User direction (U3; not independent evidence): The documented scenarios, thresholds, and assumptions are approved as in-scope goals for the sequential workshop. Keep U2's source labels; this does not make customer claims verified, targets measured, APIs authoritative, or controls compliant.
* The U2 targets are approved for workshop planning only, not validated or measured success results. They lack baselines and most operational measurement details; use the workshop to define and assess these gaps.
* Assumption for review: Public users are limited to general information, while personalized member data and member transactions are restricted to authenticated, authorized roles. Confirm the exact access matrix and controls.
* Potential cost drivers above are hypotheses derived from the proposed components, not estimates.
* Compliance status: Philippine Data Privacy Act compliance and enhanced security are requirements stated by the user, not assessed or verified here.
* Evidence boundary: Do not copy sensitive, regulated, confidential, or production evidence into the repository. Use only approved material when resolving open items.

## Open Questions for Human Review

* Can the partner/SME validate customer identity and which sample scenarios reflect actual needs?
* Which current workflow problems occur, for whom, and with what frequency, impact, and cost of inaction?
* For each workshop goal, what are the population, denominator, baseline, timeframe, owner, source, and method, and should the threshold be retained or revised?
* Which knowledge sources are approved, and what are the public/member access boundaries?
* Which eligibility API is authoritative, and which exact eligibility guidance and transactions may be provided or initiated, with what authorization, confirmation, and failure handling?
* Who pays or decides, what are the operating costs, and which benefits are expected to justify them?
* What concrete security and privacy acceptance criteria and qualified review evidence are required before making a compliance claim?

## Not Adopted

The repository's Relationship Manager Intelligence scenario is a fallback for participants who do not bring a project. The session context does not select it, so it is not evidence for this canvas.

## Source Notes

* `.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md` `Evidence Boundary`; `Production Output Roots`
* `.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md` Findings F9-F17; Evidence C11-C21 and U1-U3
* `docs/getting-started/partner-workshop-role-tracks.md` `Marketplace Lean Canvas as Workshop Input`
