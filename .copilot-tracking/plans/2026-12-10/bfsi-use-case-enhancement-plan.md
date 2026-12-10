# RPI Plan: BFSI Use-Case Enhancement Workshop

## Task Metadata

* Task ID: `bfsi-use-case-enhancement`
* Task slug: `bfsi-use-case-enhancement`
* Plan date: `2026-12-10`

## Executive Summary

Status: Draft - human review required.

Planning produced a complete draft and one standard critique. The user confirmed that the currently documented scope, assumptions, metrics, and outcomes are approved and in scope. All five critique findings have evidence-supported planner dispositions, and the plan is ready for the local workshop-artifact implementation sequence. It does not authorize product-code changes, external tracker writes, offer submission, deployment, publication, or compliance claims.

* Bottom line: Create a traceable local workshop pack for the insurance-services conversational assistant, from the approved SME context through requirements, design, architecture, publication-readiness planning, and cross-role validation.
* Why this matters: The partner team can run role exercises against one bounded, reviewable outcome without confusing workshop drafts with production readiness.
* Planning result: Draft complete; initial critique returned `Revise`, and all findings are now resolved in the plan. Ready for Implementation of local workshop artifacts.
* Confidence and uncertainty: The role sequence is grounded in the repository's workshop guidance and existing evidence. Outcomes, baselines, API behavior, and control effectiveness still need their own evidence.
* Task ID: `bfsi-use-case-enhancement`
* Session: `Partner workshop assets`
* Planning goal: produce a traceable, human-reviewable workshop solution pack for the proposed insurance-services conversational assistant.
* Decision participation: user-owned; apply the user's settled workshop direction without reopening it, and retain user authority for any new material decision.
* Plan path: `.copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-plan.md`

### What You May Not Know

* The user has now approved the current scenarios, targets, outcomes, and assistant-stated assumptions for workshop planning. The approval is planning authority, not independent evidence that the underlying customer outcomes have been measured.
* The ten thresholds remain goals rather than measured results. Baselines and technical performance must be established through an approved pilot or evaluation.
* Treat the named GSIS eligibility API as a proposed design dependency; its availability, contract, and authority remain unverified.
* Security, privacy, governance, AI safety, monitoring, audit logging, and Philippine Data Privacy Act obligations remain requirements. Do not represent the user's approval of scope as proof of control effectiveness or legal compliance.
* A repository search found no approved BRD/PRD or ADR source; only BRD/PRD templates were present. The workshop outputs below will be new drafts for human review.

## Phase Checklist

### Before

```mermaid
flowchart LR
    accTitle: Before: workshop context and lean canvas
    accDescr: The workshop has a context pack, research record, and lean canvas, with no role outputs linked yet.
    subgraph evidence["`<code>.copilot-tracking/research/</code>`"]
        context["session context<br/>existing"]
        research["`**use-case research**
        changed · P01`"]
        canvas["`**lean canvas**
        changed · P01`"]
    end
    classDef changed stroke-width:3px
    class research,canvas changed
```

### After

```mermaid
flowchart LR
    accTitle: After: sequential single-team workshop solution pack
    accDescr: Approved context grounds PM requirements, design, architecture, and cross-role traceability.
    subgraph evidence["`<code>.copilot-tracking/research/</code>`"]
        context["session context"]
        research["`**use-case research**
        records the approval
        changed · P01`"]
        canvas["`**lean canvas**
        records approved scope
        changed · P01`"]
    end
    subgraph outputs["`<code>.copilot-tracking/</code>`"]
        brd["`**BRD draft**
        captures business outcomes
        new · P02`"]
        prd["`**PRD draft**
        makes targets testable
        new · P02`"]
        backlog["`**plans/ backlog outline**
        sequences candidates
        new · P02`"]
        experience["`**ux-artifacts/ experience**
        defines user journeys
        new · P03`"]
        prototype["`**ux-artifacts/ prototype**
        demonstrates synthetic states
        new · P03`"]
        architecture["`**details/ architecture**
        shows conceptual boundaries
        new · P04`"]
        publication["`**details/ publication plan**
        evaluates routes and gates
        new · P06`"]
        solution["`**details/ solution handoff**
        traces and hands off
        new · P05`"]
    end
    context -->|grounds| brd
    research -->|records| brd
    canvas -->|frames| brd
    brd -->|defines| prd
    prd -->|sequences| backlog
    prd -->|guides| experience
    experience -->|prototypes| prototype
    prd -->|constrains| architecture
    experience -->|informs| architecture
    brd -->|traces into| solution
    prd -->|traces into| solution
    backlog -->|traces into| solution
    experience -->|traces into| solution
    architecture -->|traces into| solution
    solution -->|hands off| publication
    prd -->|informs| publication
    classDef new stroke-dasharray: 6 4,stroke-width:2px
    classDef changed stroke-width:3px
    class brd,prd,backlog,experience,prototype,architecture,publication,solution new
    class research,canvas changed
```

Key: arrows point from a part to what it uses; dashed border, new; thick border, changed; each tag names the phase that makes the change.

With P01, the research and canvas record approval alongside the existing context. Those sources ground the P02 BRD, which defines the PRD; the PRD sequences the backlog and guides the P03 experience, whose prototype and journeys inform P04 architecture. P05 validates and hands off the role outputs; P06 evaluates Marketplace and Agent Store routes as a local readiness plan. No product code, external issue, deployment, or publication changes.

<!-- rpi:phase id=P01 -->
### [x] P01: Record approved SME context

Goals: Preserve the user's approval alongside the existing source evidence so each later role uses the same in-scope scenarios and target assumptions.

Dependencies: Existing session context, research, and canvas; the user's confirmation in this conversation.

Changes in the map: Update the research record and lean canvas with the approval decision and planning-only evidence boundary.

<!-- rpi:task id=P01-T01 -->
#### [x] P01-T01: Record approved scope and outcomes

Goals: Make the user's approval of the currently documented scenarios, outcomes, and assumptions traceable without presenting them as independently measured facts.

Requirements:

* Satisfy `FR-001` by recording all seven documented scenarios as in scope for workshop planning.
* Satisfy `FR-002` by recording the ten current target thresholds as user-approved workshop goals while keeping baselines and measured results distinct.
* Ground the approval record in research F13-F17 and research D7-D9; preserve the earlier evidence rather than overwriting it.

Details: Add a dated decision note to the existing research and lean-canvas artifacts, and update their current-status summaries to say the scenarios and targets are approved for workshop planning. Cite the user's confirmation as the approval source. Preserve U2's original sample/proposed labels and prior findings as historical source evidence; distinguish the current workshop decision from independently measured outcomes, verified API behavior, control effectiveness, or legal compliance. Treat GSIS and its eligibility API as planned design inputs, with API availability and authority still to be verified before an actual integration. Keep both artifacts labeled as workshop drafts for any new content.

References: [.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): findings F13-F17 and decisions D7-D9; [.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md](../../research/2026-12-10/hve-innovation-a-session-context.md): evidence boundary; [.copilot-tracking/research/workshop-input/leancanvas.md](../../research/workshop-input/leancanvas.md).

Dependencies: None.

<!-- rpi:phase id=P02 -->
### [x] P02: Create Project Management outputs

Goals: Translate the approved workshop scope into a business case, testable product requirements, and a prioritized backlog outline for one first outcome slice.

Dependencies: P01; approved role scope and target goals.

Changes in the map: Add BRD, PRD, and local backlog outline under the approved workshop output roots.

<!-- rpi:task id=P02-T01 -->
#### [x] P02-T01: Draft business requirements

Goals: Capture the problem, users, business outcomes, assumptions, scope, constraints, and decision owners in one reviewable BRD.

Requirements:

* Satisfy `FR-001`, `FR-002`, and `NFR-001` in the BRD, with the approved scope and the remaining evidence limits visible.
* Use research F13-F17 and plan D10 as planning inputs; distinguish user-approved goals from measured outcomes.

Details: Use the repository's canonical BRD template. Distinguish user-approved workshop goals from independently measured evidence. Keep commercial unknowns as follow-up questions rather than inventing revenue, cost, or competitive claims. Save under `.copilot-tracking/brd-sessions/2026-12-10/` and mark Draft; human review required.

References: [.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): approved evidence and remaining gaps; [.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md](../../research/2026-12-10/hve-innovation-a-session-context.md): output boundary; [.github/skills/project-planning/requirements-author/templates/brd/brd-full.md](../../../.github/skills/project-planning/requirements-author/templates/brd/brd-full.md): canonical BRD structure.

Dependencies: P01-T01.

<!-- rpi:task id=P02-T02 -->
#### [x] P02-T02: Draft product requirements and metric definitions

Goals: Define observable bilingual public and member capabilities, safe boundaries, acceptance criteria, and a repeatable measurement plan for the approved targets.

Requirements:

* Satisfy `FR-001` through `FR-005` and `NFR-001` through `NFR-004` in the PRD.
* Use research F13-F17 and plan D10; leave proposed operational definitions and measurement windows reviewable rather than treating them as customer-approved facts.

Details: Use the canonical PRD template. Operationalize each target: UC01 containment as eligible general-inquiry sessions resolved without human escalation; treat p95 response time from question submission to complete answer as a candidate definition for PM/SME review, not an approved percentile. UC02 measures successful API retrieval per eligible loan-balance request and navigation-step reduction against a documented baseline task. UC03 measures agreement with a candidate GSIS eligibility API on a labeled evaluation set, not proof of correctness; keep the API dependency open until system owners verify availability, contract, and authority. Also define UC04 claims-status self-service resolution per eligible session; UC05 successful pension-inquiry completion per started eligible inquiry; UC06 backend-confirmed completion per eligible, user-confirmed transaction attempt; and UC07 valid citations per answerable factual response and grounded accuracy per SME-adjudicated response claim. Identify each numerator, denominator, source, accountable owner, and pilot measurement window; baseline values remain to be measured, not invented. Include the approved target values from U2 and link each to its user confirmation. Save under `.copilot-tracking/prd-sessions/2026-12-10/` and mark Draft; human review required.

References: [.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): scenario evidence; [.copilot-tracking/research/workshop-input/leancanvas.md](../../research/workshop-input/leancanvas.md): target values and unknowns; [.github/skills/project-planning/requirements-author/templates/prd/prd-full.md](../../../.github/skills/project-planning/requirements-author/templates/prd/prd-full.md): canonical PRD structure.

Dependencies: P02-T01.

<!-- rpi:task id=P02-T03 -->
#### [x] P02-T03: Prepare a non-mutating backlog outline

Goals: Sequence a low-risk first outcome slice and retain the other approved scenarios as later work without creating external issues.

Requirements:

* Satisfy `FR-006` by tracing backlog candidates to PRD requirements and their approved outcome measures.
* Use research F14 and plan D10; identify the UC01 first-slice ordering as a proposal for the PM exercise, not a confirmed priority.
* Keep plan D16 as a proposal for the PM to confirm, amend, or reject.

Details: Use a lightweight epic/feature/story/task hierarchy. Recommend bilingual, cited general inquiries (UC01) as the first slice because it exercises approved knowledge and RAG without member-account or transaction access; keep this as a sequencing recommendation, not a change to the user's seven-scenario scope. Record dependencies on approved content, bilingual evaluation, and security review. Save a Draft for human review at `.copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-backlog-outline.md`, an approved pre-review output root; do not create or update GitHub issues.

References: [docs/getting-started/partner-workshop-role-tracks.md](../../../docs/getting-started/partner-workshop-role-tracks.md): PM role outputs; [.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): approved scenarios and constraints.

Dependencies: P02-T02.

<!-- rpi:phase id=P03 -->
### [x] P03: Create the Design outputs

Goals: Express the approved use cases as an inclusive experience, with uncertainty, permissions, citations, and human escalation visible to users.

Dependencies: P02 requirements and backlog outline; synthetic or public-only prototype content.

Changes in the map: Add the experience draft and a mock-response prototype under `.copilot-tracking/ux-artifacts/`.

<!-- rpi:task id=P03-T01 -->
#### [x] P03-T01: Draft user journeys and experience requirements

Goals: Define public and authenticated-member journeys, core states, assumptions, and accessibility and responsible-AI requirements for the first slice and later scenarios.

Requirements:

* Satisfy `FR-001` through `FR-005`, `NFR-001`, `NFR-003`, and `NFR-004` in the experience draft.
* Use research F14 and plan D10; keep unobserved user behavior and current-state conditions explicitly unknown.
* Record checkable mobile and bilingual accessibility needs with the applicable review standard, owner, or explicit unresolved question.
* Record an owner-assigned responsible-AI disposition for loan eligibility guidance, including whether a separate RAI assessment is required before product approval; do not claim either assessment has passed.

Details: Cover English and Filipino interaction, approved-source answers and citations, uncertainty, source freshness, authentication/authorization failure, escalation, API/model outage, transaction preview and explicit confirmation, cancellation, and confirmed outcome. Specify testable mobile and bilingual accessibility needs and identify the review standard and owner, or record what remains unknown. Capture responsible-AI risks and a named decision owner for the loan-eligibility scenario, including the need for any separate assessment before product approval. Mark current-state observations as unavailable unless present in approved evidence; keep the experience draft assumption-labeled for human review and do not claim user research occurred.

References: [docs/getting-started/partner-workshop-role-tracks.md](../../../docs/getting-started/partner-workshop-role-tracks.md): Design role outputs; [.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md](../../research/2026-12-10/hve-innovation-a-session-context.md): evidence boundary; [.copilot-tracking/research/workshop-input/leancanvas.md](../../research/workshop-input/leancanvas.md): approved workshop scope and open assumptions.

Dependencies: P02-T02.

<!-- rpi:task id=P03-T02 -->
#### [x] P03-T02: Build a synthetic-data mock prototype

Goals: Provide a reviewable prototype of the first-slice journey without connecting to production services or storing real member data.

Requirements:

* Satisfy `FR-001`, `FR-004`, and `NFR-003` in the prototype's supported states and visible feedback.
* Use plan D10 as the workshop scope authority; keep the prototype's member values and service responses synthetic.

Details: Create a lightweight local prototype with mock answers and synthetic member values. Include citation display, clear uncertainty, public/member mode boundaries, a mock loan/claim status response, transaction preview/confirmation, failure, and escalation states. Clearly label it as a non-production draft UX prototype for human review; do not implement authentication, SAP, real AI, or production performance claims.

References: [docs/getting-started/partner-workshop.md](../../../docs/getting-started/partner-workshop.md): prototype completion guidance; [docs/getting-started/partner-workshop-implementation.md](../../../docs/getting-started/partner-workshop-implementation.md): production boundary.

Dependencies: P03-T01.

<!-- rpi:phase id=P04 -->
### [x] P04: Create the Technical outputs

Goals: Connect the requirements and experience into a conceptual Azure/SAP solution and record the security, operations, and publication assumptions that still require validation.

Dependencies: P02 PRD and P03 experience draft; system-owner validation remains a later integration gate.

Changes in the map: Add conceptual architecture notes and a Mermaid diagram under `.copilot-tracking/details/`.

<!-- rpi:task id=P04-T01 -->
#### [x] P04-T01: Draft conceptual architecture and data flows

Goals: Show the user, mobile app, identity boundary, approved knowledge retrieval, Azure AI/RAG, SAP/API integration, monitoring, and audit paths without asserting unverified service choices.

Requirements:

* Satisfy `FR-003`, `FR-004`, `FR-005`, `NFR-001`, and `NFR-002` in architecture notes and diagram.
* Use research F14 and plan D12; identify the named API as a planned dependency pending system-owner verification.

Details: Use the user-stated Azure AI, RAG, and SAP/API direction. Keep individual Azure service selections, API contracts, identity provider, data residency, network topology, and deployment model as candidate decisions until system owners verify them. Include public/member trust boundaries, retrieval and ingestion flows, transaction confirmation, failure paths, secret handling, privacy-conscious telemetry, and operational owners. Record an explicit, owner-assigned determination of whether the named loan-eligibility guidance requires a separate Responsible AI assessment before product approval; if unresolved, keep it as an open gate and do not claim readiness. Save the notes and Mermaid diagram under `.copilot-tracking/details/` as a Draft for human review.

References: [docs/getting-started/partner-workshop-role-tracks.md](../../../docs/getting-started/partner-workshop-role-tracks.md): Technical role outputs; [.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): technology direction and evidence limits; [.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md](../../research/2026-12-10/hve-innovation-a-session-context.md): output roots.

Dependencies: P02-T02; P03-T01.

<!-- rpi:task id=P04-T02 -->
#### [x] P04-T02: Record control and publication assumptions

Goals: Identify the required security, privacy, AI-safety, accessibility, operational, and publication gates without representing them as passed.

Requirements:

* Satisfy `NFR-001` through `NFR-004` by assigning each gate an owner, evidence requirement, and status.
* Use research F14 and plan D13; record controls as requirements and verification gates, not achieved controls.

Details: Record authentication, role-based access, data minimization, approved-content governance, grounded responses, prompt-injection resistance, human escalation, monitoring, audit logging, retention, and qualified privacy/security review as requirements. Add only provisional Marketplace and Agent Store assumptions; no publication route, tenant readiness, pricing, certification, or offer status is confirmed. Mark the control and publication notes Draft for human review; do not publish, deploy, or claim legal compliance.

References: [docs/getting-started/partner-workshop-solution.md](../../../docs/getting-started/partner-workshop-solution.md): cross-role integration; [docs/getting-started/partner-workshop-publishing.md](../../../docs/getting-started/partner-workshop-publishing.md): publication assumptions; [.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): control and API evidence limits.

Dependencies: P04-T01.

<!-- rpi:phase id=P05 -->
### [x] P05: Validate and hand off the workshop solution pack

Goals: Reconcile the role outputs into a traceable solution draft and handoff with named owners for remaining gaps.

Dependencies: P01 through P04 outputs.

Changes in the map: Add a solution traceability matrix and handoff record under `.copilot-tracking/details/`.

<!-- rpi:task id=P05-T01 -->
#### [x] P05-T01: Build the cross-role traceability matrix

Goals: Connect approved context and outcomes to BRD/PRD requirements, experience states, backlog candidates, architecture components, evaluation evidence, and release gates.

Requirements:

* Satisfy `FR-006` by recording each in-scope scenario and requirement's traceability or an explicit gap with an owner.
* Satisfy `NFR-004` by mapping every approved target to its measurement source, owner, and evaluation gate.
* Use research F13-F17 and plan D10-D13 to preserve the evidence boundary and workshop approvals in the traceability record.

Details: Use the SME context as the domain source. Check terminology consistency, observable acceptance criteria, access/error/escalation states, architecture coverage, and the owner for each unresolved technical, commercial, or publication input. Save the matrix under `.copilot-tracking/details/` as a Draft for human review.

References: [docs/getting-started/partner-workshop-solution.md](../../../docs/getting-started/partner-workshop-solution.md): cross-role solution review; all P01-P04 artifacts: source material for traceability.

Dependencies: P02-T01, P02-T02, P02-T03, P03-T01, P04-T01, P04-T02.

<!-- rpi:task id=P05-T02 -->
#### [x] P05-T02: Prepare the workshop handoff record

Goals: Present the complete local artifact set, distinguish workshop approval from production readiness, and identify the next accountable owners and evidence gates.

Requirements:

* Satisfy `FR-007` by listing artifact owners, human-review status, outstanding evidence, and the allowed next action.
* Use plan D10-D14 to reflect the approved workshop scope and deferred or excluded external actions.

Details: Summarize decisions, traceability gaps, prototype limitations, integration dependencies, and publication inputs. Mark the handoff Draft for human review and keep human-review checkboxes unchecked. The current workspace is the HVE Core workshop repository, not the partner's mobile-app implementation repository; hand off implementation rather than altering unrelated product code.

Guidance:

* Use the completed solution matrix at [.copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-traceability-matrix.md](../../details/2026-12-10/bfsi-use-case-enhancement-traceability-matrix.md) and the P04 architecture and control/publication gate notes in the same folder.

References: [docs/getting-started/partner-workshop.md](../../../docs/getting-started/partner-workshop.md): workshop completion standard; [docs/getting-started/partner-workshop-implementation.md](../../../docs/getting-started/partner-workshop-implementation.md): implementation handoff boundary; [.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md](../../research/2026-12-10/hve-innovation-a-session-context.md): session output roots.

Dependencies: P05-T01.

<!-- rpi:phase id=P06 -->
### [x] P06: Plan Marketplace and Agent Store readiness

Goals: Turn the completed workshop solution pack into an evidence-bounded follow-up plan for the applicable publication paths, without publishing or claiming readiness.

Dependencies: P05 solution validation and handoff; the publishing guide and session evidence boundary.

Changes in the map: Add a local publication-readiness plan under `.copilot-tracking/details/`.

<!-- rpi:task id=P06-T01 -->
#### [x] P06-T01: Prepare publication-readiness follow-up

Goals: Evaluate Marketplace and Microsoft 365 Copilot Agent Store paths at a planning level and identify the evidence, approvals, and owners needed for a future decision.

Requirements:

* Satisfy `FR-007` by recording candidate routes, current unknowns, accountable owners, required evidence, and the next review action without claiming readiness.
* Use the supplied publishing guide; treat volatile policy, account-specific eligibility, commercial terms, pricing, and tenant readiness as verification items.

Details: Create a side-by-side draft of the Marketplace and Agent Store routes, including the first route decision as open, provisional product/offer assumptions, publisher and tenant prerequisites, security/privacy/accessibility/Responsible AI/legal/support gates, commercial evidence owners, and the specific current guidance or Partner Center evidence that must be checked later. Mark unknowns and owners; do not invent prices, account status, policy eligibility, certification, or readiness. Save as `.copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-publication-readiness.md` and mark Draft; human review required. Do not publish, submit, or configure an offer.

References: [docs/getting-started/partner-workshop-publishing.md](../../../docs/getting-started/partner-workshop-publishing.md): publication-readiness workshop outcome and route-specific evidence; [.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md](../../research/2026-12-10/hve-innovation-a-session-context.md): approved output root and evidence boundary; P04-T01/P04-T02 and P05-T02: architecture, control, and solution-handoff evidence.

Dependencies: P05-T02.

## User Decisions and Requirements

### Confirmed User Direction

* User confirmation: “We have everything approved, in-scope, with all assumed metrics and outcomes specified via your assistance, push through with the workshop, sequential as what was started off from this state.” This approves the currently documented workshop scope and targets for planning; it does not assert measured results, verified API behavior, or legal compliance.
* Keep the existing mobile-app assistant direction, English and Filipino support, approved-source answers with citations, authenticated member capabilities, Azure AI/RAG, and SAP/API integration in the workshop scope.
* Treat all seven scenarios and ten target thresholds in U2 as approved workshop scope and goals. Operational definitions and baselines must be recorded or measured; do not present targets as achieved results.
* Continue with the repository's single-team sequence: SME, Project Management, Design, Technical, then cross-role validation. The multi-team route remains unselected.
* The user authorized sequential local workshop drafting and continuation from the saved state. Do not create external issues, deploy, publish, or copy sensitive/production evidence.

### Planning Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Planning impact |
|-------|---------------------------|--------|-------|---------------------------|----------|-----------------|
| D10 | Treat the seven documented scenarios and ten target thresholds as in-scope workshop goals | Confirmed | User | Direct user confirmation; retain their distinction from measured results | User message 2026-12-10; U2 | P01 records approval; P02 operationalizes targets |
| D11 | Continue with the sequential single-team role path and publishing follow-up | Confirmed for this workshop | User | User asked to proceed sequentially; the repository guide places publication readiness after solution validation | User message; workshop guide | P01-P06 follow SME, PM, Design, Technical, solution validation, publishing |
| D12 | Use the named GSIS eligibility API as a planned design input | Confirmed for planning; verification open | User / system owner | User approval establishes scope, but not API availability, contract, or authority | User message; U2 | P04 records technical verification gate |
| D13 | Treat the requested security, privacy, AI safety, governance, monitoring, and audit controls as in-scope requirements | Confirmed for planning; review open | User / qualified reviewers | Approval is not evidence that controls are effective or legally compliant | User message; U1 | P03/P04 capture controls and qualified review gates |
| D14 | Create external backlog issues, deploy, publish, or use sensitive production evidence | Deferred / excluded | User / accountable owners | These actions need separate target-system, access, and publication approvals | Session evidence boundary; workshop guides | No external or production action in P01-P06 |
| D15 | Confirm payer, operating costs, value capture, and unique advantage | Deferred unless required for investment approval | Business owner and Product Manager | Not specified in the current evidence and not needed to produce the workshop pack | Research F13; lean canvas | Follow-up only |
| D16 | Recommend UC01 as the first backlog slice | Proposed for PM review; not a user-approved priority | Planning agent / Product Manager | It exercises approved knowledge retrieval without member-account or transaction access; PM may choose another slice using the approved criteria | Research F14; workshop role guide | P02-T03 presents a reversible recommendation only |

### Planning participation and critique

* The user authorized this sequential workshop continuation. The session remains manual; this direction applies to the current workshop sequence and does not authorize unrelated follow-up work.
* Workshop format: single-team as the evidence-backed default for one product outcome. The facilitator can change this if multi-team ownership is established.
* Critique setting is `standard`. Run one critique after the complete workshop-output plan is stable and before Implementation.
* Do not create a full RAI, accessibility, privacy, or security assessment in this plan. Capture their design/control needs in the role outputs and preserve qualified specialist review as a production gate.

## Planning Readiness and Next Step

**Planning status: Ready for Implementation of local workshop artifacts; the full plan is now complete.** The initial standard critique returned `Revise`; the planning parent resolved all five findings with evidence-supported edits. The user's approval establishes workshop scope, not baselines, API behavior, control effectiveness, qualified privacy/security review, publication readiness, or external product implementation. The publication-readiness follow-up remains a draft and does not authorize submission or publication.

| Field | Record |
|-------|--------|
| Planning execution and readiness | Initial standard critique complete (`Revise`); all five findings resolved; full local workshop-artifact plan implemented; Review has not been run |
| Decision participation | User-owned; settled workshop scope is applied, while new material choices remain with the user |
| Blockers | None for the local artifact sequence; API, control-effectiveness, publication, and production-readiness evidence remain open gates |
| Latest critique | Complete; `Revise` with all findings resolved in the plan: [.copilot-tracking/reviews/plans/2026-12-10/bfsi-use-case-enhancement-plan-critique.md](../../reviews/plans/2026-12-10/bfsi-use-case-enhancement-plan-critique.md) |
| Relevant research | [.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md](../../research/2026-12-10/bfsi-use-case-enhancement-research.md) and [.copilot-tracking/research/workshop-input/leancanvas.md](../../research/workshop-input/leancanvas.md) |
| Plan | `.copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-plan.md` |
| Changes-record role | `.copilot-tracking/changes/2026-12-10/bfsi-use-case-enhancement-changes.md` records workshop artifact implementation evidence |
| Continuation owner | User-authorized sequential RPI Agent; session remains manual |
| Required gates or confirmations | Keep each output as a draft for human review; preserve system-owner, qualified-review, commercial, and publication gates before product approval or release |
| Next action | Await explicit `/rpi-review` request; keep all outputs local and marked as drafts for human review |

## Goals

* Produce a connected, human-reviewable single-team workshop solution pack using the user's approval for the current scenarios and target goals.
* Keep technical verification, measured outcomes, and production/release gates explicit so draft workshop decisions are not mistaken for validated implementation evidence.

## Scope and Non-Goals

### In Scope

This plan covers the SME context update, BRD/PRD and backlog outline, experience draft and mock prototype, conceptual architecture, local Marketplace and Agent Store publication-readiness planning, and cross-role solution review. It uses synthetic or public material only.

### Non-Goals

* Implementing the production mobile assistant, RAG pipeline, SAP/ERP integration, or security controls.
* Treating target goals as measured results, or the user's workshop approval as API verification or proof of customer performance.
* Making a legal/compliance determination or claiming the Philippine Data Privacy Act requirements are satisfied.
* Submitting or publishing an offer, making commercial commitments, creating or updating external GitHub issues, deploying, or copying sensitive/production evidence into this repository.

## Functional Requirements

The user approved this scope for workshop planning; the eventual product requirements remain draft until reviewed.

* FR-001: Public users and authenticated members can ask in-scope questions in English or Filipino and receive context-aware answers grounded in approved knowledge with source citations.
* FR-002: Authenticated members can retrieve only their permitted personal account information and supported loan, claim, pension, transaction-status, and eligibility information through approved integrations.
* FR-003: The assistant supports the seven approved scenarios: general inquiries, loan balance, loan eligibility, claims status, pension inquiries, guided transactions, and knowledge management.
* FR-004: Public users cannot access member data; personalized or transactional actions require authenticated authorization, a clear preview, explicit confirmation, and a backend-confirmed result or safe failure/escalation.
* FR-005: Knowledge content has an approved source, owner, freshness/update process, and citation path; the assistant expresses uncertainty and escalates unsupported or high-impact questions.
* FR-006: The workshop backlog and solution matrix trace each approved scenario and metric to requirements, design states, architecture components, evaluation evidence, and an owner.
* FR-007: The workshop handoff identifies artifact status, open verification gates, next owners, and the boundary between workshop drafts and production implementation; its publication-readiness follow-up records candidate Marketplace and Agent Store routes, required evidence, owners, and next actions without claiming readiness.

## Non-Functional Requirements

* NFR-001: Authentication, role-based access, data minimization, privacy, content governance, AI safety, monitoring, and audit logging have explicit acceptance evidence; no compliance claim is made without qualified review.
* NFR-002: The approved response-time goal is at most five seconds; the PRD defines its percentile, timing boundaries, operating conditions, and measurement source before evaluation.
* NFR-003: Bilingual answer quality, citation validity, and grounded accuracy are evaluated using aggregate or cohort-level measures and an SME-adjudicated test set.
* NFR-004: Each approved metric has a numerator, denominator, source, accountable owner, and evaluation window; baselines are measured or explicitly recorded as unavailable before target attainment is claimed.

### Approved target goals and measurement plan

The target values below are approved for workshop planning by the user's latest instruction. Definitions and measurement details are proposed operationalizations to make the targets testable; they must be reviewed in the PRD before a pilot. All measures are aggregate or cohort-level.

| Use case | Approved target goal | Proposed measurement definition |
|-----------|----------------------|--------------------------------|
| UC01 General inquiries | At least 70% inquiry containment; response within 5 seconds | Eligible general-inquiry sessions resolved without human escalation divided by eligible sessions; response-time percentile and start/end boundaries are set in the PRD. |
| UC02 Loan balance | At least 90% successful API retrieval; at least 30% fewer navigation steps | Successful eligible API-backed requests divided by eligible requests; average steps in the same loan-balance task compared with a recorded current-app baseline. |
| UC03 Loan eligibility | At least 95% agreement with the GSIS eligibility API | Matching outputs divided by labeled eligible test cases, after system owners verify the API contract and authority; agreement is not by itself proof of correctness. |
| UC04 Claims status | At least 80% self-service resolution | Eligible claims-status sessions resolved without human escalation divided by eligible sessions. |
| UC05 Pension inquiries | At least 85% successful inquiry completion | Successfully completed eligible pension inquiries divided by eligible started inquiries, with completion criteria defined in the PRD. |
| UC06 Guided transactions | At least 60% guided transaction completion | Eligible, explicitly confirmed transaction attempts with backend-confirmed success divided by eligible confirmed attempts; clicks alone do not count as completion. |
| UC07 Knowledge management | At least 95% citation coverage; at least 90% grounded-answer accuracy | Answerable factual responses with valid citations divided by answerable factual responses; SME-adjudicated correct claims divided by claims evaluated against the approved corpus. |

Product Management owns outcome definitions and evaluation windows; Analytics/QA owns aggregate measurement; the SME owns answer adjudication; system owners provide approved API evidence. The PRD will specify the baseline period or benchmark, pilot window, minimum evaluation sample, and data source before any measurement begins. No baseline value is inferred here.

## Risks and Open Questions

| Priority | Type | Risk or open question | Affected work | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------|---------------|--------|-----------------------------------|-------|
| High | Risk | User approval could be mistaken for measured outcomes or operational proof. | P02-T02, P05-T01 | Target attainment could be claimed without evidence. | Define and measure baselines, denominators, and pilot outcomes before claiming targets are met. | Product Manager and Analytics/QA |
| High | Risk | Eligibility agreement could be mistaken for correctness or an available integration. | P04-T01 | Architecture or backlog could depend on an unavailable or non-authoritative API. | System owner verifies the API contract, availability, and authority. | System owner |
| High | Risk | Member-data or transaction flows could cross authorization boundaries. | P03-T01, P04-T01 | Personal data or unsupported transactions could be exposed or misrepresented. | Document public/member boundaries, confirmation states, failure behavior, and qualified access-control evidence. | Security and system owners |
| High | Risk | Requested controls could be represented as achieved compliance. | P04-T02 | The workshop could imply legal compliance or control effectiveness without evidence. | Obtain qualified security/privacy/legal review before production data use or compliance claims. | Privacy/legal and security reviewers |
| Medium | Open question | Payer, operating cost, value capture, and unique advantage are not specified. | P02-T01, P06-T01 | Investment and publication decisions may lack a business case. | Confirm business inputs if required for investment approval; otherwise retain as follow-up. | Business owner and Product Manager |

## Dependencies

* P02 depends on P01; P03 depends on P02; P04 depends on P02 and P03; P05 depends on P01-P04.
* The product implementation requires a separate target repository and reviewed artifacts; this checkout is the workshop repository.
* API integration and any publication work depend on verification and authorization by the accountable system, tenant, and business owners.

## Sources

| Source | Use and status |
|--------|----------------|
| User-provided assistant brief (U1), recorded in the research artifact | Supplies the requested channel, audiences, capabilities, technology direction, and controls; it is not an independent technical or compliance assessment. |
| Attached `Use Case.docx` (U2), recorded in the research artifact | Supplies the seven scenarios and ten target values. Its original sample/proposed labels remain part of the evidence history; the user's later message approves them for workshop planning. |
| User confirmation in this conversation | Approves the currently documented scenarios, target goals, and assumptions as in-scope for the workshop; it does not provide baselines or verify system behavior. |
| [.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md](../../research/2026-12-10/bfsi-use-case-enhancement-research.md) | Findings F13-F17 and decisions D7-D9 describe the source limits at the time of research; the latest user confirmation updates planning direction. |
| [.copilot-tracking/research/workshop-input/leancanvas.md](../../research/workshop-input/leancanvas.md) | Current workshop draft; the approval decision will be recorded in P01 while preserving the distinction between targets and measured outcomes. |
| [.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md](../../research/2026-12-10/hve-innovation-a-session-context.md) | Draft for human review; sets the evidence boundary and identifies `.copilot-tracking/plans/` as the applicable implementation-plan output root. |
| Business-source search | Searched the repository for `brd_id:` and `prd_id:` frontmatter and `.adr-config.yml`, including `docs/` and `.copilot-tracking/`. Only BRD/PRD templates under `.github/skills/project-planning/requirements-author/templates/` were found; these are not approved business sources. No ADR configuration or approved business-requirements/architecture-decision source was available to cite. |

## Critique Disposition

* Critique setting and provenance: `standard`; default, with no user override.
* Critique status: Complete; initial standard critique returned `Revise`; all five findings are resolved by planner-owned corrections.
* Latest critique and verdict: [.copilot-tracking/reviews/plans/2026-12-10/bfsi-use-case-enhancement-plan-critique.md](../../reviews/plans/2026-12-10/bfsi-use-case-enhancement-plan-critique.md); `Revise`, with all findings resolved.
* Earlier critiques: None.
* Limitations: None known; the visual Mermaid preview has not been checked.
* `PC-001` resolution adds P06, a separate local publication-readiness phase after solution validation, as required by the supplied workshop agenda. This preserves the guide's instruction not to create a separate publication artifact during solution review. The user may request a follow-up critique of this phase change; no second critique is run by default.
* Finding dispositions:
  * `PC-001` High — resolved; planning parent; P06-T01 creates a Draft side-by-side Marketplace and Agent Store readiness plan under `.copilot-tracking/details/`, after the P05 solution handoff, with open gates, owners, next evidence, and no readiness claim.
  * `PC-002` Medium — resolved; planning parent; P03-T01 now requires testable mobile and bilingual accessibility needs and an owner-assigned RAI disposition, while P04-T01 requires an explicit assessment-trigger decision and preserves unresolved status as an open product-approval gate.
  * `PC-003` Medium — resolved; planning parent; implemented in P01-T01, which records the dated workshop approval while retaining U2's sample/proposed labels and the unmeasured, unverified, and non-compliance evidence limitations.
  * `PC-004` Medium — resolved; planning parent; P02-T02 now labels p95 as a candidate PM/SME decision and the GSIS API as a candidate dependency pending system-owner verification.
  * `PC-005` Medium — resolved; planning parent; P02-T03 now saves the draft at `.copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-backlog-outline.md`, before any optional GitHub backlog review or facilitator approval.

## Artifact Self-Check

* The plan has six sequential phases and eleven tasks, each with ordered Goals, Requirements, Details, References, and Dependencies blocks.
* The After map tags each new or changed part, including the publication-readiness plan, with its phase; the Before map shows only the existing evidence state.
* Internal Markdown links resolve from the plan directory. User-approved scope remains distinct from measured outcomes, verified API behavior, and control evidence.
* This plan authorizes local workshop drafts using synthetic or public evidence only; it does not authorize product-code changes, external writes, deployment, or publication.
* All output artifacts remain drafts for human review; no human-review checkbox is marked complete.
* Mermaid rendering in light and dark themes is not visually checked in this environment.

## Follow-Up Items

| Item | Status | Rationale | Owner |
|------|--------|-----------|-------|
| Confirm payer/value capture, operating-cost evidence, and comparative advantage if required for investment approval. | Open; not required for this workshop artifact sequence unless the sponsor makes it an approval gate | The lean canvas identifies these dimensions as unknown or hypotheses; they do not block the approved role-exercise outputs. | Business owner and Product Manager |
| Select a product implementation repository and authorize any external backlog or publication work. | Open; post-workshop action | The current workspace is the HVE Core workshop repository and no publication route or external target was specified. | Partner Product and Technical leads |

## Handoff

* The plan remains ready for Implementation; P01 and P01-T01 are complete.
* The initial critique returned `Revise`; its one High and four Medium findings are resolved in this plan. The user-authorized local workshop sequence is implemented through P06-T01; await explicit advancement to Review, preserving the approved scope and local-only boundary.
* `rpi-implement` maintains `.copilot-tracking/changes/2026-12-10/bfsi-use-case-enhancement-changes.md` as implementation evidence for the workshop artifacts, not product deployment evidence.
* Do not claim target attainment, API readiness, control effectiveness, legal compliance, or human approval without the corresponding evidence.
