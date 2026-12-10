<!-- markdownlint-disable-file -->
# UX Artifact: Insurance Services Assistant Workshop Journey

## Artifact Context

* Project: `bfsi-use-case-enhancement`
* Subject: Insurance Services Assistant
* Mode: `map-journey`
* Status: partial
* Sources: [session context](../../../research/2026-12-10/hve-innovation-a-session-context.md), [latest BFSI research](../../../research/2026-12-10/bfsi-use-case-enhancement-research.md), [workshop lean canvas](../../../research/workshop-input/leancanvas.md), [draft PRD](../../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md), and [existing UX handoff](prepare-handoff.md).

## Observed

* No user interviews, usability sessions, analytics, current-state journey observations, or tests with users were supplied or conducted. No current app or support workflow was inspected.

## Reported

* U1 describes a proposed assistant in an existing mobile application, with English and Filipino questions, public information, and authenticated-member requests for personalized information, statuses, eligibility guidance, and supported transactions. These are brief-stated product intentions, not verified customer behavior.
* U2 records seven *sample* problem statements and proposed benefits/targets. The latest research and lean canvas summarize the attachment; the original `Use Case.docx` is outside the session's approved workshop-input location and was not reviewed directly.
* U3 authorizes the scenarios and targets for workshop planning only. It does not validate customer pain, outcomes, API authority, or compliance.

## Assumed

* The journey below is a possible future-state sequence assembled from U1 and U2, not a measured or approved current-state journey.
* Public general questions and member-specific requests can be routed to different information and authorization paths. The actual interaction, identity flow, and permitted roles are unknown.
* If a source or integration cannot support a reliable result, the experience should not present an unverified answer as confirmed. Product and service owners must validate the recovery behavior.

## Unresolved

* Which partner and user groups are represented, and which U2 sample problems occur in their actual workflows?
* What are the current entry point, steps, workarounds, support channels, pain frequency, and impact?
* Which member roles, data categories, approved sources, APIs, transactions, and escalation routes are in scope?
* What do users think or feel at each stage? No direct reports or observations were supplied.
* Which mobile platforms, accessibility standard, and English/Filipino evaluation methods apply?

## Scenario

* Users: Public users and authenticated members, as proposed in U1. Representative user segments are not established.
* Starting context: A person needs information about a service or, as a member, a personal account or service result. The actual trigger and current channel are unknown.
* Intended outcome: The person receives an answer or service result supported by an approved source; a member receives only information authorized for that request. This is a proposed outcome, not a validated user need.

## Reported Problem Themes

These are problem statements labelled as samples in U2 and summarized in the research and canvas. They are reported workshop inputs, not verified pain points or claims about how often people experience them.

| U2 sample theme | Evidence boundary |
|-----------------|-------------------|
| General benefit, policy, or service questions rely on manual support. | Current support process, volume, and user impact are unknown. |
| Loan-balance information requires navigation across multiple screens. | The actual app path and affected users have not been observed. |
| Users may have difficulty understanding loan eligibility. | No user research or authoritative eligibility source is supplied. |
| Users may need to track claims and requirements. | Current claim-status process and unmet need are unverified. |
| Pension information and schedules may be difficult to find. | The represented member segment and current access path are unknown. |
| Forms may be difficult to navigate. | The forms, task steps, and abandonment evidence are not supplied. |
| Policies, FAQs, and circulars may be fragmented across repositories. | Repository inventory, ownership, freshness, and user impact are unverified. |

## Experience Outline

Possible future-state outline, based on the reported product brief:

1. A user asks a service question in English or Filipino.
2. The request is treated as public information or, if it needs personalized data, routed through an authenticated and authorized member path.
3. The assistant uses approved knowledge for general answers, or a verified and authorized system for member-specific results.
4. The user receives a source-cited answer or a clearly unverified/unavailable result with an owner-approved next step.
5. If the user requests a transaction, the flow first needs an owner-defined supported-action, permission, confirmation, and outcome policy. The final interaction is unresolved.

This sequence is an assumption for workshop discussion. It does not describe the current app or prescribe screen designs.

## Journey Stages

| Stage | User actions | Thoughts or questions | Pain points | Opportunities | Basis and source |
|-------|--------------|-----------------------|-------------|---------------|-----------------|
| Need and entry | A public user or member seeks service information. Where the person starts is unknown. | Unknown; no direct user report. | U2 samples manual support for general questions, but the actual trigger and support experience are unverified. | Learn how people currently find help and which entry points they use before selecting a design direction. | Reported sample problem, U2 in research/canvas; current journey not observed. |
| Ask and identify request | User asks a question in English or Filipino. Whether input is typed, spoken, or another method is unknown. | Unknown; no direct user report. | No evidence establishes difficulty composing a question or choosing a language. | Validate actual phrasing, language preference, and whether users distinguish general from member-specific needs. | U1 reports language and question-answer scope; interaction sequence is Assumed. |
| Resolve a general question | Proposed assistant looks for approved knowledge and returns an answer with a citation. | Unknown; no direct user report. | U2 samples fragmented information repositories; no evidence establishes the effect on finding or trusting an answer. | Validate source ownership, freshness, citation usefulness, and what users need when sources conflict or do not answer. | U1 reports approved knowledge and citations; U2 sample theme; retrieval experience is Assumed. |
| Resolve a member request | Member-specific information would require authentication and authorization before a permitted source is used. | Unknown; no direct user report. | U2 samples multiple screens for loan balance, eligibility difficulty, claims tracking, and pension information; current paths and impact are unverified. | Map one real member task with the member and system owner, including data permission and source authority. | U1 reports member self-service; U2 sample themes; access sequence is Assumed. |
| Get a result or next step | User receives a supported answer/result, or encounters an unsupported/unavailable case. Transaction initiation is a separate unresolved branch. | Unknown; no direct user report. | No evidence describes users' response to uncertain answers, API failures, or transaction states. | Agree transparent uncertainty and escalation behavior; define transaction confirmation and completion with owners before testing. | User-stated accuracy and integration goals in U1; recovery and transaction behavior are Assumed and unresolved. |

## Cross-Journey Findings

* The supplied sample problems cluster around finding service information, understanding eligibility, tracking a service request, and navigating a task. Their real-world frequency, consequences, and affected users remain unknown.
* The brief describes different public and member information boundaries, but provides no observed interaction flow, role model, or named authoritative source.
* There is no evidence about user thoughts, emotions, abandonment, satisfaction, or accessibility experience. Do not infer these from the proposed solution or prototype.

## Validation Priorities

* Ask the partner SME to confirm the customer identity and which sample problems reflect actual users.
* Observe or interview representative public users and members completing their current information and service tasks; record actual steps, workarounds, questions, and impact rather than relying on the sample labels.
* Confirm member roles, authoritative sources/APIs, allowed transactions, and recovery/escalation owners with product and system owners.
* Test the proposed journey and language handling with users only after the current app/platform and approved content are available; agree accessibility and evaluation criteria with qualified owners.

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
