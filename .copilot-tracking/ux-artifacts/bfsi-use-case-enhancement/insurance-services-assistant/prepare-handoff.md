<!-- markdownlint-disable-file -->
# UX Artifact: Insurance Services Conversational Assistant

## Artifact Context

* Project: `bfsi-use-case-enhancement`
* Subject: Insurance Services Conversational Assistant
* Mode: `prepare-handoff`
* Status: partial
* Sources: `.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md` findings F14-F17 and evidence U1-U3; `.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md`; `.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md`; `.copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-plan.md` P03-T01; `.copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-backlog-outline.md` decision D16; `.copilot-tracking/research/workshop-input/leancanvas.md`; [experience RAI plan](../../../dt/bfsi-use-case-enhancement/experience-rai-plan.md); user-provided Use Case.docx represented by research U2.

## Observed

* None. No user interviews, usability sessions, production analytics, journey observation, interface inspection, accessibility testing, or implementation test evidence was supplied or conducted.

## Reported

* U1 reports a proposed insurance-services assistant in an existing mobile application, English and Filipino interaction, public general information, member-specific information after authentication, approved knowledge with citations, proposed SAP/ERP integration, and requested privacy, security, governance, AI safety, monitoring, and audit controls.
* U2 reports seven sample scenarios and ten proposed target thresholds. The document's own labels do not establish validated customer needs, measured results, or a confirmed customer/API.
* U3 and plan D10 authorize the scenarios and thresholds for workshop planning only. They do not establish production authority, API behavior, control effectiveness, or compliance.
* The draft PRD records English/Filipino responses, approved-source citations, uncertainty, authorization, explicit transaction confirmation, and backend-confirmed outcomes as proposed requirements.

## Assumed

* The flow rows below are future-state design hypotheses based on U1 and the draft requirements, not observed user behavior or approved screen designs.
* Public general inquiries are a candidate first slice only. The sequence follows backlog decision D16 as a reversible proposal; it is not an approved release priority.
* The experience should fail closed for member data, eligibility, and transactions when identity, authorization, source authority, or backend confirmation is unavailable. Product and system owners must validate this behavior.
* No pilot window or response-time percentile is accepted. The PRD leaves both measurement decisions pending (DD-004 and DD-005).
* The RAI safeguards below are candidate design requirements and mitigation ideas. No risk tier, likelihood, severity, standards mapping, or control effectiveness has been established.

## Unresolved

* No current app, interface, identity provider, user journey, support workflow, current-state workaround, or representative participant group has been verified.
* Product, content, system, service, Accessibility, and Responsible AI owners are not named. Role-holder assignments and decision authority remain open.
* The customer identity, member roles, personal-data categories, approved knowledge sources, freshness policy, API contracts, eligibility authority, transaction scope, and escalation route are unconfirmed.
* The applicable accessibility standard and conformance level, target mobile platforms, test owner, bilingual acceptance method, and assistive-technology test coverage are unresolved.
* Philippine Data Privacy Act applicability and compliance have not been assessed; no compliance claim is made.
* For UC03 loan-eligibility guidance, the Product Owner role (individual not identified), with the Responsible AI lead and system owner (both individuals not identified), must decide whether a separate RAI assessment is required before product approval. No such assessment is represented as performed or passed.
* The formal RAI plan remains at Phase 1 scoping. Risk classification, full standards mapping, threat analysis, and impact assessment are pending.

## Experience Flow

| Step or state | User intent and action | System response | Success or exit condition | Recovery path | Basis and source |
|---------------|------------------------|-----------------|---------------------------|---------------|-----------------|
| Open assistant and submit a question | Public user or member asks an in-scope question in English or Filipino. Whether input is typed, spoken, or selected is undecided. | The proposed assistant accepts a supported question and preserves the user's intended language. | The request is recognized as an in-scope information need. | If language or intent is unclear, ask a clarifying question or offer a human support route; exact interaction is unresolved. | Assumed future flow from Reported U1; PRD FR-001. |
| Retrieve public knowledge (UC01) | Public user asks a general service, policy, benefit, loan, pension, or claims question. | Retrieve only content that a named owner has approved, marked current under a defined review rule, and linked to a citation. | A supported answer can be traced to an approved source. | If the source is missing, unapproved, or outside its review status, do not present it as current; use the unsupported-answer flow. | Reported scope U1/U2; Assumed governance flow from PRD FR-001/FR-005 and AC-008. |
| Return supported public answer | Public user asks a question with approved source support. | Return a concise, language-appropriate answer and an accessible citation to the supporting source. | User can inspect the answer and source. | If a citation cannot be resolved or is not relevant, withhold the unsupported claim and state the limitation. | Reported U1; Assumed future behavior from PRD FR-001 and AC-001. |
| Unsupported, stale, or ambiguous information | User asks a question that has no approved source, conflicts with current content, or lacks enough context. | State what cannot be verified; do not fill the gap with a plausible answer. | User understands that the answer is not confirmed. | Offer the approved escalation route or a safe request for clarification; owner and route are unresolved. | Assumed safe behavior from PRD FR-001/FR-005 and AC-009; U1 requests accurate, context-aware responses. |
| Public user requests member information | Public user asks for an account balance, claim status, personal pension detail, eligibility result, or other member-specific information. | Do not reveal member data. Offer only an approved sign-in path if the product owner approves it; the exact navigation is unknown. | No member-specific data is disclosed. | If sign-in is unavailable, stop the request and provide a non-sensitive support path. | Reported access distinction U1; assumed flow from PRD FR-002/FR-004 and AC-002/AC-004. |
| Member authentication and authorization | Member requests permitted account or service information. | Verify identity and authorization for the requested data category before retrieval or display. | The request is authorized for this member and category. | For expired, failed, or insufficient authorization, deny without exposing whether protected data exists; offer an approved re-authentication or support route. | Reported U1; assumed states from PRD FR-002/FR-004 and AC-003/AC-004. |
| Minimize member data | Member requests a supported account or service result. | Retrieve and display only the personal data needed for that authorized request; do not collect or reveal unrelated member details. | The member receives the requested, permitted result without unnecessary personal-data exposure. | If the data purpose, category, or permission is not defined, stop retrieval and ask the privacy and product owners to define the rule. | Assumed privacy requirement from PRD NFR-001/AC-013; personal-data categories and purposes are unresolved. |
| Member information retrieval (UC02, UC04, UC05) | Authorized member requests a loan balance, claim status, or pension inquiry. | Query only a system and API that the system owner has verified as available, approved, and authoritative for that result. | A scoped, request-matched result is available from the approved source. | If the source is unavailable, stale, or non-authoritative, report that the result could not be verified and use the approved escalation route. | Reported U1/U2; assumed integration behavior from PRD FR-002 and AC-005. API details are unresolved (F17). |
| Loan-eligibility guidance (UC03) | Member asks for eligibility guidance. | Until the Product Owner and system owner verify the comparator's authority, present no final eligibility decision as established. If later approved, explain the source and uncertainty boundary for guidance. | The user receives only owner-approved, source-grounded guidance with the decision authority made clear. | On missing, conflicting, or unavailable evidence, state the limitation and route to an accountable human decision owner. | Reported sample U2; assumed safety boundary from PRD GOAL-003/FR-002 and research F17. |
| Transaction preview (UC06) | Authorized member requests a supported transaction. | Before any initiation, show the selected action and relevant details for review; do not imply completion. The supported transaction list is unresolved. | Member can confirm or cancel before an external action. | If details cannot be verified or permission is lost, stop before initiation and explain the limitation. | Reported U1 requests supported transaction initiation; assumed behavior from PRD FR-004 and AC-006. |
| Transaction confirmation or cancellation (UC06) | Member reviews the preview and explicitly confirms or cancels. | Initiate only the supported action after explicit confirmation; cancellation causes no initiation. | Confirmed action proceeds once, or cancelled action exits without change. | If confirmation state is ambiguous, expired, or repeated, do not submit; ask the user to review or contact support. Idempotency and timeout behavior need system-owner design. | Assumed from PRD FR-004 and AC-007; transaction capability and system response remain unverified. |
| Backend-confirmed result (UC06) | Member waits for a confirmed transaction outcome. | Report success only when the authoritative backend confirms it. For pending or failed outcomes, report that state without describing it as completed. | Member sees the confirmed result or a clearly unresolved/pending state. | On API/model outage, timeout, or unknown result, do not retry an external action without a safe system rule; provide status-check or human escalation after system-owner approval. | Assumed from PRD FR-004/AC-007 and user-stated integration requirement U1. |
| Model or API unavailable | User submits a question or member request while a required model or integration cannot respond. | State that the answer or result could not be verified; do not fabricate an answer, disclose protected data, or describe an unconfirmed action as complete. | User understands the service limitation and no unsupported outcome is presented. | Offer a safe retry only where the system owner approves it; otherwise use the approved escalation route. | Assumed failure behavior from PRD FR-001/FR-002/FR-004 and AC-005/AC-009; outage policy and owner are unresolved. |
| Content freshness and source change (UC07) | Content owner publishes or reviews a knowledge item. | The proposed experience uses only items meeting owner-approved approval and freshness rules. Monitoring, expiry behavior, and owner notifications are not defined. | The source is eligible for retrieval and its citation can be reviewed. | Treat stale or withdrawn items as unavailable until re-approved; exact freshness thresholds and operator flow remain unresolved. | Reported governance need U1; assumed behavior from PRD FR-005 and AC-008. |
| Monitoring and audit evidence | Service owners need to understand answer, access, and transaction events. | Record only owner-approved monitoring and audit events, with privacy-preserving data handling. Exact event fields, access, retention, and redaction are not defined. | Qualified owners can review evidence without unnecessary personal-data exposure. | If required audit evidence is unavailable, preserve the event as an unresolved control gap; do not claim monitoring or compliance succeeded. | Reported U1 control request; assumed product behavior from PRD NFR-001 and AC-013. |

## Design Rationale

* The public general-inquiry slice is proposed before member or transaction flows because it can exercise approved knowledge, citations, bilingual answers, uncertainty, and measurement without requiring member-account access. This is a sequencing recommendation from backlog-outline decision D16, not a confirmed priority.
* Eligibility guidance is treated as a consequential, unresolved decision because the only named comparator is an unverified API in a sample scenario. Agreement with an unverified comparator is not proof of correctness.
* Transaction completion is separated from a user click or assistant message. A backend-confirmed result is needed before the experience describes an action as complete; the source system and failure behavior remain open.
* The brief names English and Filipino but does not show that either language, current interface, or assistive technology has been tested. Accessibility and language-quality checks are proposed requirements, not user-research findings.

## Inclusion and Accessibility Handoff

* Inclusion decisions: The supplied scope names public users and authenticated members only. No disability, demographic, age, literacy, or other cohort has been validated or excluded. Affected populations beyond the reported roles remain Unknown.
* Technical conformance questions for `accessibility`:
  * Proposed check: On the confirmed mobile platform(s), every interactive control in the conversation, language handling, citation, sign-in/error, transaction preview, confirmation, and cancellation flows is operable with the supported keyboard/switch and exposes a visible, logical focus state. Test on the actual application when available; the platform and test owner are unresolved.
  * Proposed check: English and Filipino response content, citations, errors, loading/status changes, and transaction outcomes expose meaningful names, language metadata, and assistive-technology announcements. Define an English/Filipino SME test set and run a human-led screen-reader check on the selected mobile platforms; reviewer and pass criteria are unresolved.
  * Proposed check: Conversation content and controls remain readable and operable when text is enlarged and the viewport is narrow; verify reflow, no clipped content, and no obscured confirmation/cancel actions. Accessibility must select the exact conformance checks and test environments.
  * Candidate reference: WCAG 2.2 may be assessed for applicability. The required standard, conformance level, legal/contractual basis, mobile platform coverage, and accountable Accessibility owner are not selected. Do not claim conformance.
* Build-checkable surface meaning: None exists or was supplied. `accessibility` owns any future Design Intent Record; do not invent an intent identifier here.

## Responsible-AI Disposition: UC03 Loan Eligibility

| Item | Current disposition |
|------|---------------------|
| Potential harm | Assumed risk: an incorrect, stale, or overconfident eligibility explanation could mislead a member or affect a consequential service decision. The actual decision impact and affected users are not established. |
| Comparator and evidence | GSIS is named in U2, but the partner relationship, API availability, contract, and authority are unresolved (research F17). Agreement with its output alone is not proof of correctness. |
| Interim experience boundary | Assumed guardrail: do not present an unverified API result as a final eligibility decision. Surface the source and uncertainty only after owners approve the source; otherwise state that the answer cannot be verified and escalate. |
| Decision owner | Accountable role: Product Owner, individual not identified. Required consultation: Responsible AI lead and system owner, both individuals not identified. |
| Separate RAI assessment | Unresolved owner decision: determine whether a separate RAI assessment is required before product approval. Recommendation for review: assess the eligibility flow's potential harms and mitigations before approval; this handoff does not assert that a separate assessment is required, has occurred, or has passed. |
| Gate | Record the named decision owner and decision before product approval. Until then, retain eligibility guidance as conditional and do not claim RAI approval. |

## Responsible-AI Design Requirements and Candidate Harms

The following refinements are proposed for experience and evaluation. They are not confirmed controls or formal risk findings. See the [experience RAI plan](../../../dt/bfsi-use-case-enhancement/experience-rai-plan.md) for the broader candidate harm and validation list.

| Requirement or concern | Potential harm | Proposed experience mitigation | Draft status and evidence |
|------------------------|----------------|---------------------------------|---------------------------|
| Approved, current, traceable answers | A plausible, stale, conflicting, or mis-cited answer may mislead a user about a policy, benefit, claim, or service step. | Use only owner-approved sources under a freshness rule; expose a usable citation; state when the answer cannot be verified; offer an approved escalation route. | Proposed in U1 and PRD FR-001/FR-005, AC-001/AC-008/AC-009; source owners and freshness rules unresolved. |
| Guidance is not a decision | A member may mistake eligibility guidance for an official approval or denial. | Keep eligibility guidance conditional; name the approved source and limits; do not imply a final decision; route unresolved cases to an accountable human decision owner. | Candidate guardrail from PRD FR-003/AC-006 and research F17; source authority and human decision boundary unresolved. |
| Private data follows the authorized request | A wrong-person result or public/member context mix-up may expose member information. | Authenticate and authorize before retrieval; scope each request; minimize returned information; fail closed on missing, expired, or insufficient authorization. | Proposed in BRD BR-001/BR-002 and PRD FR-004/NFR-001; Entra is a proposed identity direction, not an implemented control. |
| Actions are deliberate and accurately reported | An accidental or repeated action, or a false completion message, may change or misstate a member's service state. | Restrict actions to an owner-approved list; show details before explicit confirmation; support cancellation before initiation; distinguish pending, failed, and backend-confirmed outcomes. | Proposed in PRD FR-004 and AC-007; transaction contract and duplicate/outcome behavior unresolved. |
| Language quality is evaluated in both languages | A difference in answer quality, citations, or refusal behavior may give English and Filipino users unequal service. | Evaluate the two languages separately with a bilingual, SME-reviewed set; ask for clarification when intent or language support is uncertain; set acceptance thresholds before release. | Proposed in PRD NFR-003/AC-012; no evaluation results or thresholds supplied. |
| Privacy-safe monitoring and audit | Conversation text, account details, or identifiers in logs may expose personal information. | Minimize recorded content; do not place raw prompts or account values in routine metrics; define redaction, access, retention, and audit purpose before release. | User-stated monitoring/audit request and PRD NFR-004/AC-013; exact event fields and policy unresolved. |
| Retrieved content cannot authorize model actions | Untrusted, inaccurate, or instruction-like retrieved text could distort an answer or trigger an unsafe action. | Treat retrieved content as data; keep authentication, authorization, and transaction validation outside model-generated content; provide owner-controlled source withdrawal and incident handling. | Candidate secure/resilient safeguard; retrieval controls and operational owners are not specified in the workshop evidence. |
| Chat states remain understandable and operable | A user may misunderstand a refusal, citation, outage, or confirmation, or be unable to complete the chat flow. | Test language, accessible names, focus, status announcements, text scaling, and recovery states; retain only an owner-approved alternative support route. | Proposed accessibility handoff; users, platform, standard, and conformance evidence are unresolved. |

## Engineering Questions

* Which mobile application, supported operating systems, input modes, sign-in states, and navigation routes are in scope? Owner: Product Owner and application owner, names not identified.
* Which public and member knowledge sources are approved, who owns each, how is freshness determined, and what is the citation contract? Owner: content owner and Product Manager, names not identified.
* Which identity and authorization source governs member access, what data categories and roles are permitted, and how are denial and session-expiry states handled? Owner: identity/security and system owners, names not identified.
* Which APIs are available and authoritative for loan balance, eligibility, claims, pension, transaction status, and supported transaction actions? Owner: system owners, names not identified.
* What are the human escalation routes, operating hours, service ownership, and expected response for unsupported or failed requests? Owner: service operations and Product Owner, names not identified.
* What monitoring and audit event fields, redaction, retention, and access rules are approved? Owner: security, privacy, and operations, names not identified.
* Which accessibility standard, conformance level, mobile platforms, language-quality checks, and qualified reviewers apply? Owner: Accessibility lead and Product Owner, names not identified.
* Does loan-eligibility guidance require a separate RAI assessment before product approval, and who records that decision? Owner: Product Owner role with Responsible AI lead consultation; individuals not identified.
* Which source-content validation, prompt-injection handling, source-withdrawal, and incident-response controls are required, and who owns them? Owner: AI safety, content, security, and service operations roles, names not identified.

## Acceptance Inputs

| User-visible outcome or state | Basis and source |
|-------------------------------------------------------------------------|----------------------------------------------|
| Workshop flows cover UC01 general inquiries, UC02 loan balance, UC03 loan eligibility, UC04 claims status, UC05 pension inquiries, UC06 guided transactions, and UC07 knowledge management; UC01 remains only the reversible candidate first slice. | Reported U2/U3; proposed PRD FR-003; backlog-outline decision D16 does not confirm release priority. |
| A public user can ask an in-scope question in English or Filipino and receive an answer grounded in approved knowledge with a citation. | Reported U1; proposed PRD FR-001/AC-001. |
| If approved content is unavailable, stale, or insufficient, the assistant states that it cannot verify the answer and uses an approved escalation route. | Assumed future behavior from PRD FR-001/FR-005 and AC-008/AC-009; escalation owner unresolved. |
| A public or unauthorized user receives no member-specific information. | Reported access boundary U1; proposed PRD FR-004/AC-002/AC-004. |
| An authorized member receives only the requested information supported by a verified, approved integration; outage or uncertainty is not presented as a confirmed result. | Reported U1; proposed PRD FR-002/AC-003/AC-005; API authority unresolved. |
| The experience retrieves and displays only personal data needed for the authorized request; the data categories, purpose, and privacy evidence are approved before product approval. | Assumed minimization requirement from PRD NFR-001/AC-013; privacy and product owners are not identified. |
| A supported transaction is previewed, explicitly confirmed, cancellable before initiation, and described as complete only after backend confirmation. | Reported transaction scope U1; proposed PRD FR-004/AC-006/AC-007. |
| Eligibility guidance identifies its approved source and uncertainty boundary; no unverified comparator is presented as a final decision. | Assumed guardrail from PRD GOAL-003 and research F17; RAI decision owner and assessment requirement unresolved. |
| Conversation controls, citations, errors, and transaction states remain usable on selected mobile platforms with keyboard/switch access, accessible names, language metadata, and screen-reader status announcements. | Assumed accessibility need from reported mobile/bilingual scope U1; standard, platforms, owners, and conformance tests unresolved. |
| English and Filipino answer quality, citations, and grounded accuracy are evaluated using an approved, versioned SME-adjudicated set. | Proposed PRD NFR-003/AC-012; evaluation owner and acceptance threshold review pending. |
| Before product approval or release, accountable owners, verification methods, qualified review, and retained evidence are recorded for authentication, authorization, privacy, data minimization, content governance, AI safety, monitoring, and audit requirements. | Proposed PRD NFR-001/AC-013; owners and control evidence are unresolved; no control effectiveness or compliance is claimed. |
| Before reporting target attainment, each metric has an approved numerator, denominator, source, accountable owner, evaluation window, and measured baseline or an explicit unavailable status. | Proposed PRD NFR-004/AC-011; metric definitions and baselines remain pending. |
| For conflicting, stale, or unsupported material, the assistant does not present an unverified claim as current and uses only an owner-approved recovery route. | Proposed RAI-EXP-01; content authority, freshness rule, and escalation owner unresolved. |
| English and Filipino answer quality, citations, and refusal behavior are assessed separately using an approved evaluation method before any parity claim. | Proposed RAI-EXP-04; evaluation set, thresholds, and reviewers unresolved. |
| Routine monitoring does not retain raw prompts or account values unless an approved purpose and redaction rule explicitly permit it. | Proposed RAI-EXP-07; audit scope, access, retention, and privacy review unresolved. |

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
