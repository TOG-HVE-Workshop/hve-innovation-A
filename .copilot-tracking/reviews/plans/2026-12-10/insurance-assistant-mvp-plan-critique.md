<!-- markdownlint-disable-file -->
# RPI Plan Critique: Insurance Assistant First MVP

## Metadata

* Task ID: `insurance-assistant-mvp`
* Critique date: `2026-12-10`
* Plan: .copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md
* Critique execution: Complete
* Critique depth: standard
* Depth provenance: default
* Critique type: initial
* Earlier critique: not_applicable

## Inputs and Criterion Boundary

* Task context and caller requirements: Plan one user-selected claim-status job with grounded cited answers, permission-aware retrieval, uncertainty, human escalation, and confirmation before any external actions; include provisional Marketplace and Microsoft 365 Copilot Agent Store readiness; do not implement or publish.
* Research and evidence considered: .copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md and the prior-work summary supplied in the conversation. Evidence paths cited by the plan were not independently opened for this critique.
* Decisions, dependencies, task Goals, and task Requirements considered: User decision `D17`; requirements `FR-008` through `FR-012`, `NFR-005` and `NFR-006`; phases `P07` through `P11`; tasks `P07-T01` through `P11-T02`; all task Goals, Requirements, Details, References, Dependencies, risks, and readiness record.
* Assessment boundary: Assess the supplied plan against its stated requirements and the prior-work summary only. No unreferenced artifact inspection, external research, implementation, or account/tenant verification was performed; claims requiring those sources remain evidence limitations.

## Lens Assessments

| Lens | Scope | Reasoning effort and source | Status | Candidates |
|------|-------|-----------------------------|--------|------------|
| Coverage | Requirements, goals, acceptance conditions, every task | direct | Complete | 1 adopted; 0 rejected: P10-T01 names test scenarios but not observable pass/fail outcomes, including the owner-approved audit/logging conditions |
| Evidence | Plan claims, decisions, Details, and References | direct | Complete | 0 adopted; 0 rejected: supplied prior-work summary supports the selected scope and evidence caveats; source/API and partner-specific readiness remain unverified gates |
| Executability | Phases `P07`-`P11`, dependencies, tools, environments, and checks | direct | Complete | 1 adopted; 0 rejected: target repository/environment is a global dependency and risk but is absent from the `P08` phase entry gate |
| Risk | Decisions, material risks, side effects, and readiness gates | direct | Complete | 1 adopted; 0 rejected: the plan narrows the user's confirmation requirement to future writes while the selected MVP still calls an external claim-status source |

## Coverage Assessment

| Requirement, research, phase, or task ID | Coverage | Evidence or concern |
|------------------------------------------|----------|---------------------|
| `D17`, `P07`, `P09`, `P11` | Covered | User-selected read-only claim-status planning scope, source/permission gates, user-facing uncertainty/escalation, and provisional publication readiness are represented in phase/task requirements. |
| `FR-008` through `FR-012`, `NFR-005`, `P10-T01` | Partial | P10-T01 lists useful security, language, citation, failure, and escalation scenarios but does not state the observable pass/fail result for each; its logging/audit condition also depends on rules that have no explicit definition/approval step. The task also does not preserve confirmation before a read-only external lookup. |
| `NFR-006`, `P11-T01`, `P11-T02` | Covered | Route-specific readiness, Partner Center and tenant checks are planned without claiming partner-specific status or publication readiness. |
| `P08`, `P08-T01`, `P08-T02` | Partial | A Product Owner must identify and authorize the target application repository before implementation, but that prerequisite is recorded only in the global dependency/risk sections, not as an explicit `P08` phase entry gate. |

## Verdict

* Verdict: Revise
* Rationale: `PC-001` through `PC-003` identify material plan changes needed before implementation; all four standard lenses are complete.

## Findings

<!-- rpi:critique id=PC-001 -->
### PC-001 [Medium]: Define observable acceptance outcomes for MVP verification

* Related IDs: `FR-008` through `FR-012`, `NFR-005`, `P10-T01`
* Evidence: `.copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md`, task `P10-T01`
* Concern: `P10-T01` names cases to test and requires logs and telemetry to follow owner-approved rules, but it does not specify the observable pass/fail outcomes for positive access, denied access, citations, stale/unavailable results, language behavior, escalation, or logging. The plan also does not assign a preceding step to define and approve the audit/logging rules that the tests must validate.
* Impact: Different reviewers could treat the same test evidence as passing or failing, and pilot readiness could be asserted without proving the security and audit behaviors the plan requires.
* Smallest useful change: Add non-numeric acceptance outcomes to `P10-T01`: only an authorized member receives one allowed claim result with an approved supporting citation; denied or unverifiable identity returns no protected data and makes no protected-data request; stale, conflicting, or unavailable results are labeled unverified and use the approved escalation route; no write endpoint is called; and logs are checked against owner-approved data-minimization, access, retention, and audit rules. Make approval of those rules a prerequisite to the test.
* Action owner: Planning parent
* Exact resolving evidence: Revised `P10-T01` with explicit pass/fail outcomes and an identified owner approval artifact for the audit/logging rules, without inventing metric thresholds.
* Decision route: direct planner correction

<!-- rpi:critique id=PC-002 -->
### PC-002 [Medium]: Make the product-repository gate explicit before integration

* Related IDs: `P08`, `P08-T01`, `P08-T02`
* Evidence: `.copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md`, `P08` Dependencies; Risks and Open Questions; Dependencies
* Concern: The plan says the Product Owner must identify and authorize the target mobile-app repository before implementation, but this prerequisite is not in the `P08` phase dependencies or task dependencies. A phase implementer following only the phase entry conditions could start identity/API integration planning or coding without an approved codebase and non-production environment.
* Impact: Work could be attempted in the HVE Core planning repository or an assumed product codebase, creating rework or an unauthorized change.
* Smallest useful change: Add Product Owner authorization of the target app repository and non-production environment as an explicit prerequisite for entering `P08`, and retain the current no-product-code-map limitation until the paths are known.
* Action owner: Planning parent
* Exact resolving evidence: `P08` Dependencies explicitly names the authorized target repository and non-production environment as a gate, with no product component paths invented.
* Decision route: direct planner correction

<!-- rpi:critique id=PC-003 -->
### PC-003 [Medium]: Preserve confirmation before the external claim lookup

* Related IDs: `FR-012`, `P07-T02`, `P08-T02`, `P10-T01`
* Evidence: User request supplied to the critique: “confirmation before external actions”; `.copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md`, `FR-012`, `P07-T02`, `P08-T02`, and `P10-T01`
* Concern: The plan says no external write action is in the MVP and reserves explicit confirmation for future writes. However, the selected read-only claim lookup still calls an external source, and the task requirements do not say whether the member must explicitly confirm that call before it is sent.
* Impact: Implementers could skip the user's requested confirmation for the external claim request, potentially exposing sensitive member context or failing the stated interaction requirement.
* Smallest useful change: State in `P07-T02`/`P08-T02` whether explicit confirmation is required before the read-only external lookup. To preserve the direct user requirement without assuming that a chat question is consent, require a clear confirmation before the claim request and include “no source call before confirmation” in `P10-T01`; keep all write actions out of scope.
* Action owner: Planning parent
* Exact resolving evidence: Revised `FR-012`, `P07-T02`/`P08-T02`, and `P10-T01` explicitly require confirmation before the read-only external request and test that no call occurs until confirmation is given.
* Decision route: direct planner correction

## Strengths and Residual Risk

* The selected job is explicitly treated as a planning assumption rather than validated customer demand, and source, permission, and publication gates are preserved.
* The phase dependencies gate claim integration on source authority and member authorization; the target repository and confirmation gates should be made phase-local and testable.

## Questions or Blocking Evidence Gaps

* The exact source/API contract, permission mapping, and partner-specific publication readiness remain correctly identified as evidence gates; their contents cannot be verified within the supplied critique boundary.
* The supplied prior-work summary supports the key research distinctions in the plan: `UC04` is a sample scenario, the 80% figure is a workshop goal, and `F17` concerns eligibility rather than claim status. The plan records the selected job as a user planning choice, not validated demand.

## Limitations

* The supplied prior-work summary is not a substitute for source artifact review. Microsoft documentation links are recorded in the plan, but were not reopened or independently re-verified in this bounded critique.

## Recommended Next Action

* Highest-impact finding: `PC-001`
* Action owner: Planning parent
* Smallest next action: Add explicit pass/fail outcomes and audit-policy approval to `P10-T01`, add the authorized repository/environment gate to `P08`, and preserve confirmation before the external claim lookup.
* User response required: no
