<!-- markdownlint-disable-file -->
# RPI Plan Critique: BFSI Use-Case Enhancement Workshop

## Metadata

* Task ID: bfsi-use-case-enhancement
* Critique date: 2026-12-10
* Plan: .copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-plan.md
* Critique execution: Complete
* Critique depth: standard
* Depth provenance: default
* Critique type: initial
* Earlier critique: not applicable

## Inputs and Criterion Boundary

* Task context and caller requirements: Deliver the user-authorized, sequential partner workshop for the approved insurance-services conversational-assistant scope. Produce local, draft-marked workshop artifacts using synthetic or public evidence only; do not make production, external-tracker, publication, performance, API-readiness, or compliance claims.
* Research and evidence considered: .copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md; .copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md; .copilot-tracking/research/workshop-input/leancanvas.md; docs/getting-started/partner-workshop.md; docs/getting-started/partner-workshop-role-tracks.md; docs/getting-started/partner-workshop-solution.md; docs/getting-started/partner-workshop-implementation.md; docs/getting-started/partner-workshop-publishing.md; .github/skills/project-planning/requirements-author/templates/brd/brd-full.md; .github/skills/project-planning/requirements-author/templates/prd/prd-full.md.
* Decisions, dependencies, task Goals, and task Requirements considered: User-approved scope and targets; the local-only evidence boundary; role order SME → Project Management → Design → Technical → cross-role validation; plan decisions D10-D16; FR-001–FR-007; NFR-001–NFR-004; task-level dependencies and outputs.
* Assessment boundary: Assess the current plan and only the listed evidence for requirements coverage, evidence support, executability, and material risk. Do not perform open-ended research, infer API/control/legal facts, or treat user-approved targets as measured outcomes.

## Lens Assessments

| Lens          | Scope                                      | Reasoning effort and source                 | Status | Candidates |
|---------------|--------------------------------------------|---------------------------------------------|--------|------------|
| Coverage      | Goals, scope, FR/NFR, P01-P05 and all tasks | direct (parent assesses the lens itself)    | Complete | 3 adopted; 0 rejected |
| Evidence       | Claims, decisions, details, and references across P01-P05 | direct (parent assesses the lens itself) | Complete | 1 adopted; 0 rejected |
| Executability | Phase order, task dependencies, templates, output roots, and handoff | direct (parent assesses the lens itself) | Complete | 1 adopted; 0 rejected |
| Risk          | Data, transaction, external-write, publication, and control boundaries | direct (parent assesses the lens itself) | Complete | 1 merged into PC-002; 2 duplicates merged into PC-001 and PC-005 |

## Coverage Assessment

| Requirement, research, phase, or task ID | Coverage | Evidence or concern |
|------------------------------------------|----------|---------------------|
| FR-001 through FR-007 | Covered | Tasks P01-T01 through P05-T02 map the workshop behavior, traceability, and handoff requirements. |
| NFR-001 through NFR-004 | Partial | P02-T02 and P04-T01/P04-T02/P05-T01 cover the metrics and control gates, but P03-T01 lacks checkable accessibility evidence and the eligibility RAI route remains conditional. |
| Workshop publication plan | Missing | The workshop guide includes a publication-readiness step, route evaluation, owners, and a publication plan; the plan records only provisional assumptions. |
| Design accessibility and responsible-AI requirements | Partial | P03-T01 names accessibility and responsible AI in its goal, but no checkable requirement or output condition covers them. |
| P01-T01 approval update | Partial | The task adds a decision note but does not explicitly reconcile the current research/canvas statements that scenarios and targets remain unapproved. |
| P02-T02 metric and API claims | Partial | The p95 latency definition and "approved" API wording conflict with the plan's own pending-decision and evidence statements. |
| Backlog output root | Partial | P02-T03 targets .copilot-tracking/github-issues/ before the session context's review and facilitator-approval condition is met. |

## Verdict

* Verdict: Revise
* Rationale: Core requirements map across the phases, but the plan omits the publishing follow-up deliverable and leaves material gaps in design accessibility/RAI outputs, approval reconciliation, PRD evidence language, and the gated backlog output root.

## Findings

<!-- rpi:critique id=PC-001 -->
### PC-001 [High]: Workshop publication plan is not covered

* Related IDs: P04, P05, FR-007
* Evidence: docs/getting-started/partner-workshop.md; docs/getting-started/partner-workshop-publishing.md; .copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-plan.md
* Concern: The workshop guide makes publication readiness and a publication plan core outcomes, including route selection/evaluation, approval gates, and assigned owners. P04-T02 records only provisional publication assumptions, and P05-T02 mentions publication inputs without a publication-readiness artifact or plan.
* Impact: The sequential workshop could finish without the publication outcome and follow-up ownership required by the repository's workshop completion standard.
* Smallest useful change: Add a local, Draft-marked publication-readiness plan under .copilot-tracking/details/ that compares the relevant routes, records gates, owners, and unresolved evidence, and explicitly avoids claiming readiness or publishing; alternatively, record an explicit scope reduction before continuing.
* Action owner: Planning parent
* Exact resolving evidence: A human-reviewable publication-readiness plan exists and names the evaluated routes, open gates, owners, and next evidence without claiming current readiness or publication.
* Decision route: Direct planner correction; the user's request authorizes the workshop sequence and no new publication action is implied.

<!-- rpi:critique id=PC-002 -->
### PC-002 [Medium]: Design accessibility and responsible-AI outcomes are not checkable

* Related IDs: P03-T01, NFR-001, FR-001
* Evidence: docs/getting-started/partner-workshop-role-tracks.md; .copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-plan.md
* Concern: The Design track calls for accessibility and responsible-AI requirements, but P03-T01 only names these in its goal. Its Requirements and Details do not require a checkable accessibility output or review evidence. P04-T01 makes the RAI route conditional even though loan eligibility is a named use case, leaving the assessment trigger and owner unresolved.
* Impact: The design exercise could produce journeys without capturing the workshop's inclusion and responsible-AI outputs, leaving the PM and Technical artifacts with unowned requirements.
* Smallest useful change: Add a binding P03-T01 condition to record mobile and bilingual accessibility needs, the applicable review standard/owner or unresolved question, and an explicit RAI assessment disposition for eligibility guidance; do not claim either assessment has passed.
* Action owner: Planning parent
* Exact resolving evidence: P03-T01's completed draft records testable accessibility needs and a named review route/owner, and P04 records whether a separate RAI assessment is required for the named eligibility use case and its owner.
* Decision route: Direct planner correction; the workshop guide supplies the role-output expectation.

<!-- rpi:critique id=PC-003 -->
### PC-003 [Medium]: P01 does not reconcile earlier unapproved-status statements

* Related IDs: P01-T01, plan D10, research F15-F17, research D7-D9
* Evidence: .copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md; .copilot-tracking/research/workshop-input/leancanvas.md; .copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-plan.md
* Concern: Existing research and canvas text says the scenarios are samples and the targets are not approved, with D7 rejected and D8 deferred. P01-T01 only requires appending a dated decision note, so the current artifact summaries may continue to present an unqualified contradiction after the user's workshop approval.
* Impact: Downstream PM and Design outputs could rely on stale status language or fail to distinguish current workshop approval from historical sample labels and unmeasured outcomes.
* Smallest useful change: Require P01-T01 to update the current-status summaries to "approved for workshop planning" with the user message as provenance, while retaining U2's original sample/proposed labels and the unmeasured/API/compliance limitations as historical evidence.
* Action owner: Planning parent
* Exact resolving evidence: The updated research and canvas state the dated workshop approval and distinguish it from measured outcomes, verified APIs, and control or compliance evidence; the prior U2 evidence remains intact.
* Decision route: Direct planner correction; the approval is already explicit.

<!-- rpi:critique id=PC-004 -->
### PC-004 [Medium]: PRD task hard-codes unapproved latency and API assumptions

* Related IDs: P02-T02, NFR-002, plan D12, research F16-F17
* Evidence: .copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-plan.md; .copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md
* Concern: P02-T02 specifies p95 response time as the operationalization, while NFR-002 and the UC01 measurement row leave the percentile for the PRD to define. The same task calls the GSIS eligibility API "approved" even though plan D12 and research F17 leave its availability, contract, and authority unverified.
* Impact: The PRD could turn an unapproved latency definition or unverified API into a binding acceptance criterion or design dependency.
* Smallest useful change: Mark p95 as a candidate for PM/SME review and require a decision or explicit open gap; refer to a candidate GSIS API pending system-owner verification.
* Action owner: Planning parent
* Exact resolving evidence: P02-T02 no longer presents p95 or API authority as approved, and the PRD records the latency decision and verified API status or its open evidence gap.
* Decision route: Direct planner correction; preserve both items as proposals until the accountable owners decide.

<!-- rpi:critique id=PC-005 -->
### PC-005 [Medium]: Backlog draft is scheduled in a gated output root

* Related IDs: P02-T03, plan D14
* Evidence: .copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md; docs/getting-started/partner-workshop-role-tracks.md; .copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-plan.md
* Concern: The session context makes .copilot-tracking/github-issues/ applicable only after backlog review and facilitator approval, while P02-T03 directs the initial draft outline to that root before either gate is recorded.
* Impact: The workshop could create an artifact in a root whose session-specific use condition has not been met, despite avoiding external GitHub issue writes.
* Smallest useful change: Keep the pre-review backlog outline under the already-approved .copilot-tracking/plans/ root, or make review and facilitator approval explicit prerequisites before writing under .copilot-tracking/github-issues/.
* Action owner: Planning parent
* Exact resolving evidence: P02-T03 and the After map name an allowed pre-review output location, or the plan records facilitator approval before the gated root is used.
* Decision route: Direct planner correction; no external backlog mutation is authorized.

## Strengths and Residual Risk

* The core functional scope is traced across all five phases, and the plan consistently excludes production deployment, external tracker mutation, publication, sensitive evidence, and unsupported compliance claims.
* User approval is mostly distinguished from measured outcomes, API verification, and control effectiveness; the identified wording gaps are directly correctable.

## Questions or Blocking Evidence Gaps

* No user-owned decision is needed to correct the findings. API availability, authority, and commercial or publication facts remain appropriately unresolved evidence gates, not facts to infer.

## Limitations

* The assessment is limited to the plan and evidence listed above; no open-ended research or external verification was performed.

## Recommended Next Action

* Highest-impact finding: PC-001 (High), the plan lacks the publication-readiness follow-up deliverable required by the workshop sequence.
* Action owner: planning parent.
* Smallest next action: add a local Draft publication-readiness plan under the approved `.copilot-tracking/details/` root, then directly resolve the other findings in the plan.
* User response required: no; all findings have an evidence-supported planner correction.
