<!-- markdownlint-disable-file -->
# RPI Plan: Insurance Assistant First MVP

## Task Metadata

* Task ID: `insurance-assistant-mvp`
* Task slug: `insurance-assistant-mvp`
* Session: `hve-innovation-a`
* Plan date: `2026-12-10`

## Executive Summary

* Bottom line: Plan one read-only, authenticated claim-status job in the chat-based mobile assistant, with grounded answers, source citations, permission-aware retrieval, clear uncertainty, and human escalation. No external write action is in this MVP.
* Why this matters: A narrow job lets the team validate a safe, useful workflow before expanding to other scenarios, while keeping unsupported answers, unauthorized data access, and unconfirmed actions out of scope.
* Planning result: The plan is complete and ready to begin `P07` evidence work. `P08` is gated on customer-need evidence, an owner-verified source/access/confirmation contract, and an authorized product repository and non-production environment.
* Confidence and uncertainty: High confidence in the requested safeguards and the user's selection of read-only claim-status lookup for planning. Customer need, claim-status source/API, account and role rules, and publication route remain unverified.

### What You May Not Know

* The earlier backlog outline recommends public general inquiries (`UC01`) only as a Product Manager proposal. The user selected claims status (`UC04`) for this plan, but the source material labels it a sample scenario and provides no customer-validation evidence, claims API, or source authority.
* The workshop approval applies to planning scenarios and proposed goals, not to validated customer needs, measured outcomes, system behavior, or compliance. The `UC04` 80% self-service-resolution target is a workshop goal, not a measured result or approved release threshold.
* Microsoft 365 Copilot distribution is not the same as the existing mobile-app channel. Current documentation distinguishes public Marketplace submissions, organization catalogs, direct sharing, agent packages, and external runtime services; Partner Center and tenant state have not been checked.

## Phase Checklist

The map is a logical workflow, not a code-location claim. The target product repository and the current claim-status path are not supplied; SAP is only a candidate source until its authority is verified in `P07`.

### Before

```mermaid
flowchart LR
    accTitle: Before: claim-status source and access path are unverified
    accDescr: The workshop use case names an existing mobile app and SAP, but no current claim-status source, permission path, or connection is verified.
    subgraph app["`<code>target mobile-app repository (path not supplied)</code>`"]
        mobile["Existing mobile application"]
    end
    sap["Existing SAP application; claim-status authority unverified"]
```

### After

```mermaid
flowchart LR
    accTitle: After: one confirmed, authorized, read-only claim lookup
    accDescr: The chat confirms a single lookup, validates identity and access, reads an owner-approved source, and presents a cited status or routes an unresolved case to support.
    subgraph app["`<code>target mobile-app repository (path not supplied)</code>`"]
        mobile["Existing mobile application"]
        chat["`**Claim-status chat**
        confirms and displays the cited status or uncertainty
        new · P08, P09`"]
    end
    subgraph service["`<code>target identity and integration codebase (path not supplied)</code>`"]
        auth["`**Entra identity and access gate**
        checks the approved member-to-claim rule
        new · P08`"]
        lookup["`**Read-only claim lookup**
        calls the verified source after confirmation
        new · P08`"]
    end
    subgraph tracking["`<code>.copilot-tracking/changes/2026-12-10/insurance-assistant-mvp-changes.md</code>
    new document · P07, P10, P11"]
        contract["`**Need, source, access, and confirmation record**
        records evidence and owner-approved boundaries
        new · P07`"]
        tests["`**Validation evidence**
        records non-production results and pilot gates
        new · P10`"]
        route["`**Distribution-route assessment**
        records provisional Marketplace and Agent Store evidence
        new · P11`"]
    end
    sap["Owner-verified claim-status source; SAP only if P07 confirms"]
    support["Owner-approved human support route; not yet identified"]
    mobile -->|hosts| chat
    chat -->|sends confirmed request to| auth
    auth -->|authorizes one lookup| lookup
    lookup -->|reads approved status from| sap
    chat -->|routes unresolved cases to| support
    contract -.->|describes| auth
    contract -.->|describes| lookup
    tests -.->|tests| auth
    tests -.->|tests| lookup
    tests -.->|tests| chat
    route -.->|assesses applicability to| chat
    classDef new stroke-dasharray: 6 4,stroke-width:2px
    class auth,lookup,contract,tests,route,chat new
```

Key: arrows point from a part to what it uses; dotted arrows, tests and docs; dashed border, new; each tag names the phases that make the change.

The existing mobile application hosts the new claim-status chat in `P08` and `P09`. Before `P08`, `P07` confirms the user need, source authority, access rules, and confirmation contract; the new identity/access gate and read-only lookup then call only the verified source. `P09` presents the sourced result or uncertainty and escalation. `P10` records test and pilot evidence, while `P11` assesses distribution routes without building or publishing a Copilot agent.

<!-- rpi:phase id=P07 -->
### [ ] P07: Confirm the claim-status source and access contract

Goals:
* Establish an owner-verified, read-only claim-status contract and member-access boundary before any integration work begins.

Dependencies:
* The user-selected `UC04` planning scope and the existing workshop evidence.

Changes in the map: Add the job-need, source, access, and confirmation evidence record; resolve the owner-approved source and permission contract.

<!-- rpi:task id=P07-T01 -->
#### [ ] P07-T01: Verify the claim-status source and response contract

Goals:
* A system owner confirms whether an authoritative claim-status source is available and defines the result fields, source reference, freshness, and failure states needed for one-claim lookup.

Requirements:
* Satisfy `FR-008`, `FR-009`, `FR-011`, and `NFR-005`; preserve `BRD-2026-12-10-001` `BR-002`, `BG-004`, and `FR-002` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)) and `PRD-2026-12-10-001` `FR-002`, `GOAL-004`, `AC-003`, and `AC-005` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)).
* Research `F15` and `D7` show the scenarios are workshop candidates; research `F16` and `D8` show `UC04`'s 80% target is a planning goal with undefined measurement details. Research `F17` concerns the named GSIS eligibility API and does not establish a claims API.
* The source owner confirms the source's authority for claim status, permitted fields, one-claim lookup contract, source timestamp/reference, freshness, and unavailable/ambiguous-result behavior. If no authoritative source or contract can be verified, stop before `P08-T02` and return for owner direction; do not substitute an unrelated API or synthetic response as production evidence.

Details:
* `UC04` is selected as the planning job, not validated customer demand. No claims system, API contract, or source authority was supplied. Use synthetic or approved non-production evidence only; do not put member data or production identifiers in the plan or test artifacts.
* For the read-only member claim lookup, obtain explicit user confirmation before sending a request to an external source; the initial question alone is not treated as confirmation.
* The workshop goal of at least 80% self-service resolution may inform a later pilot, but the owner must approve the eligible population, numerator, denominator, baseline, measurement window, sample sufficiency, and source before it is treated as an evaluation threshold.

References:
* [`.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md`](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): `F15`-`F17` and `D7`-`D9` preserve scenario, target, customer-identity, and API limitations.
* [`.copilot-tracking/brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md`](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md): `BR-002`, `BG-004`, and `FR-002` record member authorization and the claims-status workshop goal.
* [`.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md`](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md): `FR-002`, `GOAL-004`, `AC-003`, `AC-005`, and `AC-011` describe the draft member-result and measurement behavior.

Dependencies:
* None.

<!-- rpi:task id=P07-T02 -->
#### [ ] P07-T02: Define the member authorization contract

Goals:
* Product and system owners define which authenticated member can retrieve which claim status, when the external read-only request requires explicit confirmation, and what the assistant does when authorization cannot be established.

Requirements:
* Satisfy `FR-010` and `NFR-005`; preserve `BRD-2026-12-10-001` `BR-001` and `BR-002` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)) and `PRD-2026-12-10-001` `FR-002`, `FR-004`, `AC-002`, `AC-003`, `AC-004`, and `AC-013` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)).
* Use the user's Microsoft Entra identity direction and chat-based experience, recorded in proposed `ADR-0001` ([ADR](../../../docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md)); the tenant, Entra product variant, sign-in flow, role/claim mapping, and app ownership are not selected or verified.
* Define the backend-enforced member-to-claim authorization rule, minimum fields, denial behavior, and identity/session failure behavior. Missing or insufficient permission must not expose claim existence or initiate a request to protected data.
* Obtain explicit user confirmation before the external read-only claim lookup; cancellation or decline results in no protected-data request.

Details:
* Treat Entra as a user-confirmed identity direction, not as an accepted ADR or an implemented control. Keep the specific identity flow and role model open until the app and identity owners verify them.
* Use an owner-approved access matrix and synthetic test identities. Do not infer access from the chat transcript, client state, or an agent's instructions.

References:
* [`.copilot-tracking/brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md`](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md): `BR-001` and `BR-002`.
* [`.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md`](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md): `FR-002`, `FR-004`, `NFR-001`, `AC-002`-`AC-004`, and `AC-013`.
* [`docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md`](../../../docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md): proposed identity direction; `status: proposed`.

Dependencies:
* `P07-T01`.

<!-- rpi:task id=P07-T03 -->
#### [ ] P07-T03: Validate the selected member need with approved evidence

Goals:
* Product and customer representatives confirm that authenticated claim-status self-service is a relevant job for an identified member segment, or keep it as an unvalidated planning hypothesis.

Requirements:
* Satisfy `FR-008` and `NFR-005`; preserve `BRD-2026-12-10-001` `BG-004` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)) and `PRD-2026-12-10-001` `GOAL-004` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)).
* Research `F15` and `D7` identify `UC04` as a workshop scenario; `D17` records the user's selection for planning, not customer validation.
* Before `P08`, record an approved evidence pointer that supports the target member segment, need, and current job context. Separate evidence-backed findings from assumptions and open questions; if only the workshop scenario or planning assumption is available, stop before integration and request owner/customer evidence.

Details:
* The supplied UX and requirements are drafts, not observed journey or demand evidence. Use an approved, non-sensitive source and retain only a summary and evidence pointer in the changes record; do not copy member records, claim data, or sensitive customer material into this repository.
* No target segment, frequency, baseline, or business impact is established by the current materials. Do not invent one.

References:
* [`.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md`](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): `F15` and `D7` distinguish workshop scenario selection from customer-validated need.
* [`.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md`](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md): future-state journey is a hypothesis and has no observed research evidence.

Dependencies:
* None.

<!-- rpi:phase id=P08 -->
### [ ] P08: Implement the authenticated, read-only claim lookup

Goals:
* Retrieve one authorized member's claim status through the verified source without exposing other members' data or initiating a write action.

Dependencies:
* `P07-T01` confirms an authoritative source and contract; `P07-T02` confirms the access and confirmation rules; `P07-T03` supports the user need.
* The Product Owner identifies and authorizes the target app repository and non-production environment before this phase starts.

Changes in the map: Add Entra identity/access and read-only lookup components, and gate work on the authorized target repository and environment.

<!-- rpi:task id=P08-T01 -->
#### [ ] P08-T01: Enforce member identity and authorization

Goals:
* Protected claim retrieval is available only after the backend validates the member identity and the approved access rule for the requested claim.

Requirements:
* Satisfy `FR-010` and `NFR-005`; preserve `BRD-2026-12-10-001` `BR-001` and `BR-002` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)), `PRD-2026-12-10-001` `FR-004`, `AC-002`-`AC-004`, and `AC-013` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)), and proposed `ADR-0001` ([ADR](../../../docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md)).
* Before protected data retrieval, validate authentication and authorization against the owner-approved identity and access contract. Denied, expired, missing, or unverifiable identity must fail closed without revealing protected information.

Details:
* The exact Entra tenant, protocol, app registration, token flow, and role mapping remain subject to the identity and mobile-app owners' confirmation. Implementers choose the supported local pattern only after that contract is approved; the ADR is not an accepted implementation decision.
* Include negative tests for no identity, expired identity, insufficient role, and a claim not belonging to the authenticated member. Avoid live member records in development and test evidence.

References:
* [`.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md`](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md): `FR-004`, `AC-002`-`AC-004`, and `AC-013`.
* [`.copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-control-publication-gates.md`](../../details/2026-12-10/bfsi-use-case-enhancement-control-publication-gates.md): authentication and role-based authorization evidence remains open.
* [`docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md`](../../../docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md): proposed direction and unresolved identity decisions.

Dependencies:
* `P07-T02`, `P07-T03`, and Product Owner authorization of the target app repository and non-production environment.

<!-- rpi:task id=P08-T02 -->
#### [ ] P08-T02: Integrate one read-only claim-status request

Goals:
* An authorized member can request the status of one claim and receive only the owner-approved status fields from the verified source.

Requirements:
* Satisfy `FR-008`-`FR-010`, `FR-012`, and `NFR-005`; preserve `BRD-2026-12-10-001` `BR-002`, `BG-004`, and `FR-002` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)) and `PRD-2026-12-10-001` `FR-002`, `FR-004`, `AC-003`, `AC-005`, and `AC-007` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)).
* Research `F15`, `F17`, and `D9` show the use case is a sample and that the named GSIS eligibility API does not establish a claim-status source.
* Call only the source and API verified in `P07-T01`, enforce the access contract from `P07-T02` and `P08-T01`, and return one claim's allowed status data. The MVP has no external write or transaction path.
* Make no external request until the member explicitly confirms the one-claim lookup after a clear disclosure; a decline or cancellation makes no request and returns to chat without exposing claim data.
* If the API is unavailable, the result is ambiguous, or the owner-approved source cannot establish a current status, do not present a status as confirmed and do not silently substitute a different source.

Details:
* Preserve source time/reference for the response and audit evidence according to the owner-approved data-minimization rules. Avoid exposing internal endpoint names or identifiers unless a product owner explicitly approves their user-facing use.
* If the source contract or permission mapping cannot be implemented as approved, stop and return for re-planning rather than using a mock as evidence of production readiness.

References:
* [`.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md`](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): `F15`-`F17` and `D9` distinguish sample scenarios from verified customer/API facts.
* [`.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md`](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md): future-state claim retrieval and outage flows are hypotheses; no API integration is verified.

Dependencies:
* `P07-T01`, `P07-T02`, `P07-T03`, `P08-T01`, and Product Owner authorization of the target app repository and non-production environment.

<!-- rpi:phase id=P09 -->
### [ ] P09: Deliver a grounded chat response and safe recovery

Goals:
* Members receive a clear English or Filipino answer with source support, and understand when the claim status cannot be verified or requires human follow-up.

Dependencies:
* `P08-T02` returns only an authorized result from the verified source.

Changes in the map: Change the chat flow and add cited status, uncertainty, and human escalation behavior.

<!-- rpi:task id=P09-T01 -->
#### [ ] P09-T01: Present the claim status with an approved citation

Goals:
* The chat presents the authorized claim status and a usable source reference without adding unsupported policy or account details.

Requirements:
* Satisfy `FR-009` and `NFR-005`; preserve `BRD-2026-12-10-001` `BR-003` and `FR-001` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)) and `PRD-2026-12-10-001` `FR-001`, `FR-005`, `NFR-003`, `AC-001`, `AC-008`, `AC-009`, and `AC-012` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)).
* Present the status in English or Filipino and cite the owner-approved source/result reference and time in a form users can understand. Each factual statement must be supported by the returned approved result or an approved knowledge source.
* Do not expose internal data or add eligibility, benefit, legal, or transaction advice beyond this read-only claim-status job.

Details:
* The source reference/citation format, language quality criteria, and approved explanation content require the relevant source and language owners. The current UX describes hypotheses, not validated interface behavior.
* Validate that citations resolve and support the associated claim; citation presence alone is not evidence that the source is authoritative or the answer correct.

References:
* [`.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md`](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md): `FR-001`, `FR-005`, `NFR-003`, `AC-001`, `AC-008`, and `AC-012`.
* [`.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md`](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md): citations and bilingual response are proposed future behavior, not tested UX.
* [`.copilot-tracking/rai-plans/bfsi-use-case-enhancement/rai-plan.md`](../../rai-plans/bfsi-use-case-enhancement/rai-plan.md): grounded-response and citation risks remain unverified.

Dependencies:
* `P08-T02`.

<!-- rpi:task id=P09-T02 -->
#### [ ] P09-T02: Handle uncertainty, failures, and human escalation

Goals:
* Unsupported or failed claim-status requests are clearly marked unverified and routed through an owner-approved human-support path.

Requirements:
* Satisfy `FR-011` and `NFR-005`; preserve `BRD-2026-12-10-001` `BR-003` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)), `PRD-2026-12-10-001` `AC-005`, `AC-009`, and `AC-013` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)), and the future-state failure cases in the UX handoff ([UX](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md)).
* Missing, stale, conflicting, unavailable, or non-authoritative results must not be presented as confirmed. The assistant states the limitation and offers only the human escalation route approved by the support owner.
* If the escalation route or owner is not defined, do not claim end-to-end readiness or pilot completion.

Details:
* Define behavior for expired sign-in, authorization denial, API timeout, unknown status, source conflict, and unavailable human support. Do not invent support contacts, service levels, retry rules, or status meanings.
* Keep transaction initiation and all other write actions out of this phase. Any proposed action requires a separate plan update and explicit confirmation design.

References:
* [`.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md`](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md): `AC-005`, `AC-009`, and unresolved failure/escalation behavior.
* [`.copilot-tracking/rai-plans/bfsi-use-case-enhancement/rai-plan.md`](../../rai-plans/bfsi-use-case-enhancement/rai-plan.md): source, uncertainty, and human escalation risks are not yet covered by validated controls.

Dependencies:
* `P09-T01`.

<!-- rpi:phase id=P10 -->
### [ ] P10: Verify the MVP and prepare a controlled pilot

Goals:
* Demonstrate the selected read-only job's acceptance conditions with approved non-production evidence and establish owner-reviewed gates before any pilot.

Dependencies:
* `P08` and `P09` produce the claim-status flow and its safe response states.

Changes in the map: Add non-production verification, audit, and pilot evidence to the implementation record.

<!-- rpi:task id=P10-T01 -->
#### [ ] P10-T01: Validate access, response, and failure behavior

Goals:
* Test evidence demonstrates that authorized requests return grounded claim status and that unauthorized or uncertain requests fail safely.

Requirements:
* Satisfy `FR-009` through `FR-012` and `NFR-005`; preserve `BRD-2026-12-10-001` `CON-003` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)) and `PRD-2026-12-10-001` `NFR-001`, `NFR-003`, `NFR-004`, `AC-002` through `AC-005`, `AC-008`, `AC-009`, `AC-012`, and `AC-013` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)).
* Use synthetic or approved non-production data to test authorized and denied member access, cross-member access, expired identity, source/API outage, stale or unknown status, missing/invalid citations, English/Filipino response behavior, and approved escalation.
* The verification passes only when an authorized member receives one allowed claim result supported by the approved source reference; denied or unverifiable identity exposes no protected data and makes no protected-data request; stale, conflicting, or unavailable results are labeled unverified and use the approved escalation route; and no write or transaction endpoint is invoked.
* Verify that an external source call occurs only after explicit user confirmation and that cancellation or decline makes no call.
* Citation checks confirm that each status statement is supported by its source reference and timestamp. Language checks confirm the selected English or Filipino response preserves the source meaning. Audit checks confirm the approved minimum event data, access, retention, and audit rules are followed; the accountable owners must approve and record those rules before testing.
* Obtain qualified security, privacy, Responsible AI, accessibility, and product review evidence required by the owners before pilot authorization.

Details:
* The RAI plan is a draft for human review and the control/publication gates remain open. No accessibility conformance level, security control effectiveness, Philippine Data Privacy Act compliance, or RAI approval is claimed.
* Keep raw member data and sensitive test evidence out of workshop artifacts. The target product repository and test environment must be separately authorized.
* Product engineering owns automated checks; product QA owns acceptance evidence; source, identity, security, and privacy owners approve expected behavior and audit rules. The target repository and canonical test locations are unknown until the Product Owner supplies the authorized app repository.
* Test removals: none. Use existing test suites and locations; add at most one focused test module per changed layer when no existing suite can hold the required cases. Do not add a test framework or generated test target. Semantic coverage is the selected claim-status behavior, citations, authorization, uncertainty, language, escalation, and audit rules; regression coverage is the existing member sign-in and chat flow as identified by product QA.
* Canonical code and test targets are not identified until the Product Owner supplies the repository. No generated targets are planned; record exact canonical paths and generated-file status after repository inspection and before `P08`.
* Validation evidence: run the target repository's existing local-safe tests with synthetic or approved non-production data, and record exact commands and results in `.copilot-tracking/changes/2026-12-10/insurance-assistant-mvp-changes.md`. Do not run CI-owned lanes or use production/member data.

References:
* [`.copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-control-publication-gates.md`](../../details/2026-12-10/bfsi-use-case-enhancement-control-publication-gates.md): current owner-assigned evidence gaps.
* [`.copilot-tracking/rai-plans/bfsi-use-case-enhancement/rai-plan.md`](../../rai-plans/bfsi-use-case-enhancement/rai-plan.md): candidate risks and controls remain a draft, not a validation result.
* [`.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md`](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md): accessibility, language, and failure handling are proposed checks.

Dependencies:
* `P08-T01`, `P08-T02`, `P09-T01`, and `P09-T02`.

<!-- rpi:task id=P10-T02 -->
#### [ ] P10-T02: Define pilot measures and release gates

Goals:
* A Product Owner and QA/Analytics owner approve a measurable, privacy-conscious pilot protocol for claim-status self-service before any pilot result is reported.

Requirements:
* Satisfy `FR-008`, `FR-011`, and `NFR-005`; preserve `BRD-2026-12-10-001` `BG-004` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)) and `PRD-2026-12-10-001` `GOAL-004` and `AC-011` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)).
* Research `F16` and `D8` record that the 80% figure is a workshop goal with undefined measurement details; approve its definition before using it as a pilot threshold.
* Treat at least 80% UC04 self-service resolution as a workshop goal only. Before using it as a pilot target, approve its eligible population, numerator, denominator, baseline, measurement window, sample sufficiency, source, and accountable owner.
* Use aggregate or cohort-level reporting by default; do not claim target attainment without measured evidence and the approved evaluation method.
* Pilot authorization depends on passing `P10-T01` and separate human approval; no pilot date or production-data use is authorized by this plan.

Details:
* The PRD proposes eligible claims-status sessions resolved without human escalation divided by eligible sessions, but abandonment, exclusions, retry handling, and measurement window still need owner decisions.
* Keep latency and reliability targets specific to the selected channel. The five-second UC01 workshop goal is not a UC04 goal and must not be transferred to this job.

References:
* [`.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md`](../../research/2026-12-10/bfsi-use-case-enhancement-research.md): `F16` and `D8` record target definitions and measurement gaps.
* [`.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md`](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md): `GOAL-004` and `AC-011`.

Dependencies:
* `P10-T01`.

<!-- rpi:phase id=P11 -->
### [ ] P11: Assess Marketplace and Agent Store readiness

Goals:
* Determine whether a distinct Microsoft 365 Copilot distribution route is needed and what current product, package, account, tenant, and human-review evidence would be required without making a publication commitment.

Dependencies:
* A defined MVP boundary from `P07` and an owner-reviewed pilot/readiness result from `P10`.

Changes in the map: Add provisional Marketplace and Agent Store route-assessment evidence without selecting or publishing a route.

<!-- rpi:task id=P11-T01 -->
#### [ ] P11-T01: Assess the exact Marketplace and Copilot route

Goals:
* Product and technical owners have a current, evidence-backed comparison of the mobile-only MVP and any separate Marketplace or Copilot Agent Store experience.

Requirements:
* Satisfy `NFR-006`; preserve `BRD-2026-12-10-001` `CON-001` through `CON-003` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)), `PRD-2026-12-10-001` `FR-001`, `FR-002`, `FR-004`, and `NFR-001` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)), and proposed `ADR-0001` ([ADR](../../../docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md)).
* Recheck current Microsoft guidance for the exact artifact, authoring tool, package, audience, and experience. Distinguish public Marketplace submission, organization catalog publication, and direct sharing; do not apply a plugin procedure to a standalone agent or infer that a mobile-app feature is an eligible Copilot offer.
* Compare applicable route-specific package, identity, permission, privacy, RAI, accessibility, operational, and test requirements. Keep route choice, offer type, commercial model, and publication status open until owners approve the product boundary and evidence.

Details:
* Microsoft Learn guidance retrieved `2026-12-10` distinguishes offer types and warns that offer type cannot be changed after selection. The retrieved Agent Store validation guidance lists route-specific response-time and reliability criteria, and Marketplace policy requires explicit user permission for applicable API/MCP calls. Verify current applicability to the exact package before translating those criteria into tests; do not transfer them to the mobile-only MVP.
* The existing mobile app remains the user-stated channel. An Agent Store surface is a separate hypothesis until the Product Owner confirms its audience and value. Do not develop or publish a companion agent in this plan.

References:
* [`.copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-publication-readiness.md`](../../details/2026-12-10/bfsi-use-case-enhancement-publication-readiness.md): prior route comparison and open readiness gates.
* [Publishing guide by offer type — Microsoft Marketplace](https://learn.microsoft.com/partner-center/marketplace-offers/publisher-guide-by-offer-type): current offer-type and route distinctions.
* [Build and publish Microsoft 365 Copilot plugins for customers](https://learn.microsoft.com/plugins/isv-publisher-guide): package lifecycle and public-distribution boundaries.
* [Agent Store Validation Guidelines](https://learn.microsoft.com/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/review-copilot-validation-guidelines) and [Microsoft Marketplace certification policies, section 1140](https://learn.microsoft.com/legal/marketplace/certification-policies#1140-apps-and-agents-for-microsoft-365-and-copilot): current agent-specific validation and policy requirements.

Dependencies:
* `P07-T01`, `P10-T01`, and `P10-T02`.

<!-- rpi:task id=P11-T02 -->
#### [ ] P11-T02: Verify Partner Center and tenant feasibility with administrators

Goals:
* Authorized administrators provide an account- and tenant-specific readiness disposition for any selected Microsoft distribution route.

Requirements:
* Satisfy `NFR-006`; preserve `BRD-2026-12-10-001` `CON-003` ([BRD](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md)) and `PRD-2026-12-10-001` `NFR-001` and `AC-013` ([PRD](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md)).
* An authorized publisher administrator verifies applicable Partner Center enrollment, publisher verification, seller account/roles, and exact route eligibility in Partner Center. An authorized tenant administrator verifies licensing, policies, approvals, installation/assignment, identity, consent, and governance for the intended tenant.
* Record only a readiness disposition and evidence references; do not store credentials, account identifiers, tax/banking data, or sensitive tenant configuration in this plan. Keep readiness provisional when verification is unavailable or inconclusive.
* Do not configure, upload, submit, publish, or make a commercial commitment.

Details:
* Microsoft Learn guidance retrieved `2026-12-10` describes Partner Center enrollment prerequisites for Microsoft Marketplace and the Microsoft 365 and Copilot program, and separate admin/user agent installation and governance paths. Documented program guidance does not establish this partner's enrollment, tenant entitlement, package eligibility, or approval.
* Commercial, legal, tax, support, publisher, and qualified security/privacy/Responsible AI/accessibility decisions remain with their accountable owners. Pricing, fees, co-sell, certification, and launch timing are not determined here.

References:
* [Create a Microsoft Marketplace offer for your AI agents extended with Microsoft Agent 365 in Partner Center](https://learn.microsoft.com/microsoft-agent-365/developer/submit-agent-partner-center): program and publisher prerequisites for that route.
* [Enroll in Microsoft Marketplace or Microsoft 365 and Copilot](https://learn.microsoft.com/partner-center/account-settings/create-account): enrollment and verification guidance.
* [Agent installation in Microsoft Copilot](https://learn.microsoft.com/copilot/manage/copilot-agent-install): admin- and user-installed agent governance.
* [`.copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-control-publication-gates.md`](../../details/2026-12-10/bfsi-use-case-enhancement-control-publication-gates.md): human-review and control evidence remains open.

Dependencies:
* `P11-T01`.

## User Decisions and Requirements

### Confirmed User Direction

* Plan the first MVP around one user-selected workshop scenario, not the full set of scenarios. This selection is a planning assumption, not customer validation.
* Include grounded responses, source citations, permission-aware retrieval, clear uncertainty, and human escalation. Require explicit user confirmation before the read-only external claim lookup and before any future external write action.
* Use Microsoft Entra as the identity direction for authenticated users and keep the user experience chat-based; the exact tenant, identity flow, and role mapping remain unverified.
* The selected first job is an authenticated member checking one claim's status, read-only. External write actions are out of scope for this MVP; any future write action needs separate approval and explicit confirmation.
* Address Microsoft Marketplace and Microsoft 365 Copilot Agent Store readiness. Keep publication claims provisional until current Microsoft guidance, Partner Center state, and tenant feasibility are verified.
* Use the workshop session context, approved inputs, latest relevant research, requirements, and experience artifacts. Preserve their evidence boundary and use the approved output roots.
* Do not implement, publish, submit, or claim that customer, API, legal, privacy, security, or publication readiness has been validated.
* Treat the workshop scenarios and target values as planning inputs only; do not invent customer facts, policy requirements, metrics, or implementation commitments.

### Planning Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Planning impact |
|-------|---------------------------|--------|-------|---------------------------|----------|-----------------|
| `D17` | Select the one MVP user job and whether any external write action is in scope | Resolved: authenticated claim-status lookup, read-only | User | User selected option A and stated the job is applicable to the use case; this does not verify the customer need, claims source, or API contract | User response to `D17`; draft BRD/PRD; backlog outline `D16`; research findings on scenario and API limits | Defines `P07` through `P10`; source authority and permission rules remain explicit implementation gates |

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Planning execution and readiness | Complete; ready to begin `P07` evidence work only. `P08` remains gated on a validated need, verified source/access contract, and authorized target repository/environment. |
| Decision participation | `user-owned`; standalone `/rpi-plan` invocation |
| Blockers | No open user decision; customer-need evidence, source/API authority, permission/confirmation contract, and target product repository must be verified before `P08` |
| Latest critique | [`.copilot-tracking/reviews/plans/2026-12-10/insurance-assistant-mvp-plan-critique.md`](../../reviews/plans/2026-12-10/insurance-assistant-mvp-plan-critique.md) with `Revise`; all three findings are resolved in Critique Disposition. No follow-up critique was run. |
| Relevant research | [`.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md`](../../research/2026-12-10/bfsi-use-case-enhancement-research.md) and [`.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md`](../../research/2026-12-10/hve-innovation-a-session-context.md) |
| Plan | `.copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md` |
| Changes-record role | `.copilot-tracking/changes/2026-12-10/insurance-assistant-mvp-changes.md` will be implementation evidence only if this plan is later advanced |
| Continuation owner | User, in this standalone planning session |
| Required gates or confirmations | Complete `P07` evidence and owner checks before `P08`; verify route-specific Partner Center and tenant prerequisites before any publication claim |
| Next action | Begin `P07` evidence and access validation; stop before `P08` if the need, source, permission, consent, repository, or test-environment gate is unmet |

## Goals

* Define an implementation sequence for one bounded, workshop-supported job while requiring evidence of customer need before integration and distinguishing the selected planning assumption from validated demand.
* Make the selected read-only job safe through authorized retrieval, grounded cited responses, uncertainty handling, and human escalation; keep external writes out of scope.
* Define testable acceptance conditions without treating workshop targets as measured outcomes or inventing new thresholds.
* Identify the current evidence and owner checks needed before making Marketplace or Microsoft 365 Copilot Agent Store readiness claims.

## Scope and Non-Goals

### In Scope

* One user job: an authenticated member checks one claim's status, read-only.
* The product and service boundaries needed for the selected job, including source approval, authorization, grounding, citations, uncertainty, escalation, failure handling, and explicit confirmation before the external read-only lookup.
* Testable acceptance conditions, dependencies, and owner-assigned evidence gates for implementation and a controlled pilot.
* Provisional Marketplace and Microsoft 365 Copilot Agent Store readiness work, including current route guidance, Partner Center verification, tenant feasibility, and qualified review gates.

### Non-Goals

* Implementing or deploying the mobile assistant, AI/RAG services, identity integration, APIs, or production controls.
* Publishing, submitting, configuring an account, creating external backlog items, or testing against production/member data.
* Expanding the first MVP to all seven workshop scenarios.
* Selecting an offer type, public distribution route, agent type, commercial model, price, or launch date without the required owner evidence.
* Claiming measured customer outcomes, legal compliance, security/privacy/RAI effectiveness, certification, or publication readiness.

## Functional Requirements

* FR-008: The first MVP supports one claim-status lookup for an authenticated member in the chat-based mobile experience, in English or Filipino; other scenarios remain out of scope unless safely routed to human support.
* FR-009: The assistant uses only owner-approved, eligible sources for the selected job and provides a citation that supports each factual answer.
* FR-010: Retrieval and result disclosure respect the requesting user's applicable permissions before accessing member-specific information; missing or insufficient authorization fails closed.
* FR-011: When an approved source is missing, stale, conflicting, unavailable, or insufficient, the assistant states that it cannot verify the result and offers the approved human escalation path.
* FR-012: The MVP exposes no external write action. Before its read-only external claim-status request, the assistant obtains explicit user confirmation and makes no call if the user declines. Any later write action requires separate approval, an authorized request, a clear disclosure or preview, and explicit user confirmation; without an approved action contract and authoritative outcome, it is not initiated or described as complete.

## Non-Functional Requirements

* NFR-005: Acceptance evidence is repeatable and traceable to the selected job, approved sources, language, authorization state, and failure mode; no new numeric outcome or performance target is introduced without owner approval.
* NFR-006: Marketplace and Agent Store readiness remains provisional until current route requirements, the authorized Partner Center account/program state, and the intended tenant's technical and governance feasibility are verified.

## Risks and Open Questions

| Priority | Type | Risk, question, or planning item | Affected work | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|---------------|--------|------------------------------------|-------|
| High | Risk | `UC04` is a sample scenario and no authoritative claims source/API or contract is verified | `P07-T01`, `P08-T02` | A read-only member flow could return stale, wrong, or unauthorized results | System owner verifies source authority, contract, availability, and permitted data before `P08-T02` | Product and system owners |
| Low | Risk | BRD and PRD are drafts and the Entra ADR is proposed, not accepted | `P07-T01`, `P07-T02`, `P08-T01` | Workshop proposals could be mistaken for approved requirements or an accepted identity decision | Preserve source status; obtain required product, system, identity, security, and privacy review | Accountable owners |
| Medium | Risk | The selected `UC04` job is a workshop sample and has no customer-need validation in the supplied evidence | `P07-T03`, `P08` | Integration could be built for an assumed need that the target member segment does not prioritize | Obtain an approved evidence pointer for the need and segment; stop before `P08` if it remains an assumption | Product Owner and customer representative |
| Medium | Risk | The target product repository is not identified in this HVE Core workspace | `P08-T01`, `P08-T02` | Implementation cannot safely begin in this workshop repository or an assumed product codebase | Product Owner identifies and authorizes the target application repository before implementation | Product Owner |
| Medium | Risk | Marketplace or Agent Store rules may not apply to the existing mobile-app MVP, and route-specific prerequisites remain unknown | `P11-T01`, `P11-T02` | A mobile release or agent route could be incorrectly described as eligible or ready | Confirm exact package, experience, audience, authoring tool, program/account state, and tenant feasibility using current evidence | Product Owner, publisher administrator, tenant administrator |
| Medium | Risk | The proposed five-second UC01 response goal may be incorrectly transferred to UC04 or a Copilot channel | `P10-T02`, `P11-T01` | A channel-specific target could be misapplied as a general MVP commitment | Define separate acceptance conditions only after the channel and route are selected; do not claim attainment | Product Manager and QA |
| Low | Open question | Approved content, language evaluation, escalation ownership, accessibility platform coverage, and baseline measurement remain unresolved | `P09-T01`, `P09-T02`, `P10-T01`, `P10-T02` | The team cannot establish answer quality or pilot readiness from drafts alone | Name accountable owners and evidence needed before pilot authorization | Product, content, support, accessibility, and QA owners |

## Dependencies

* [`.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md`](../../research/2026-12-10/hve-innovation-a-session-context.md): establishes the evidence boundary and approved output roots.
* A system owner must verify the claims source/API and access contract in `P07` before the integration task `P08-T02` can proceed.
* Product and customer representatives must provide approved, non-sensitive evidence that the selected job matters to an identified member segment before `P08`; the current selection is a planning assumption.
* The Product Owner must identify and authorize the target mobile-app repository before implementation begins; this workspace contains the planning artifacts, not the partner's application code.
* Authorized Partner Center and Microsoft 365 tenant administrators: required for account- and tenant-specific publication checks; no such state was accessed.
* Qualified product, system, identity, security, privacy, Responsible AI, accessibility, and legal reviewers: required for their respective approval evidence; no human-review checkbox is treated as complete.

## Sources

| Source | Status and use |
|--------|----------------|
| [`.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md`](../../research/2026-12-10/hve-innovation-a-session-context.md) | Draft for human review; establishes session identity, evidence boundary, and approved output roots. |
| [`.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md`](../../research/2026-12-10/bfsi-use-case-enhancement-research.md) | Latest relevant research; distinguishes workshop-approved scenarios and targets from customer validation, measurement, and verified API evidence. |
| [`.copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-backlog-outline.md`](bfsi-use-case-enhancement-backlog-outline.md) | Existing first-slice proposal `D16`: public inquiries (`UC01`) is suggested, not approved. |
| [`.copilot-tracking/brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md`](../../brd-sessions/2026-12-10/bfsi-use-case-enhancement-brd.md) | `BRD-2026-12-10-001`, status `draft`, no supersession recorded; `BR-001` through `BR-003`, `BG-004`, and `FR-002` describe public/member separation, authorized member information, approved knowledge/citations, and the claims-status workshop goal. |
| [`.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md`](../../prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md) | `PRD-2026-12-10-001`, status `draft`, no supersession recorded; `FR-001`, `FR-002`, `FR-004`, `FR-005`, `GOAL-004`, and `AC-001` through `AC-009` inform the proposed job and safeguards. |
| [`.copilot-tracking/ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md`](../../ux-artifacts/bfsi-use-case-enhancement/insurance-services-assistant/prepare-handoff.md) | Partial future-state hypothesis; explicitly reports no observed journeys, verified API, approved content corpus, or usability evidence. |
| [`.copilot-tracking/rai-plans/bfsi-use-case-enhancement/rai-plan.md`](../../rai-plans/bfsi-use-case-enhancement/rai-plan.md) | Draft for human review; risk and control evidence remains incomplete and is not an approval or implementation result. |
| [`docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md`](../../../docs/planning/adrs/0001-use-microsoft-entra-id-for-authenticated-member-access.md) | `ADR-0001`, status `proposed`, `superseded-by: null`; identity direction only. Product variant, tenant, flow, role mapping, API, and reviewer approvals remain unresolved. |
| [`.copilot-tracking/details/2026-12-10/bfsi-use-case-enhancement-publication-readiness.md`](../../details/2026-12-10/bfsi-use-case-enhancement-publication-readiness.md) | Prior route assessment; publication and tenant readiness are `Not ready`, with no account-specific verification. |
| [Publishing guide by offer type — Microsoft Marketplace](https://learn.microsoft.com/partner-center/marketplace-offers/publisher-guide-by-offer-type) | Microsoft Learn, retrieved `2026-12-10`; current offer types depend on solution/deployment and affect technical and commerce requirements. |
| [Create a Microsoft Marketplace offer for your AI agents extended with Microsoft Agent 365 in Partner Center](https://learn.microsoft.com/microsoft-agent-365/developer/submit-agent-partner-center) | Microsoft Learn, retrieved `2026-12-10`; agent-specific Marketplace route requires applicable Partner Center enrollment and verification; applicability to this product is not established. |
| [Enroll in Microsoft Marketplace or Microsoft 365 and Copilot](https://learn.microsoft.com/partner-center/account-settings/create-account) | Microsoft Learn, retrieved `2026-12-10`; describes enrollment and verification prerequisites, not this partner's account status. |
| [Build and publish Microsoft 365 Copilot plugins for customers](https://learn.microsoft.com/plugins/isv-publisher-guide) | Microsoft Learn, retrieved `2026-12-10`; distinguishes package, offer, catalog, and external runtime responsibilities and route-specific publication methods. |
| [Agent Store Validation Guidelines](https://learn.microsoft.com/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/review-copilot-validation-guidelines) and [Microsoft Marketplace certification policies, section 1140](https://learn.microsoft.com/legal/marketplace/certification-policies#1140-apps-and-agents-for-microsoft-365-and-copilot) | Microsoft Learn, retrieved `2026-12-10`; route-specific package, experience, security, response, citation, and action-confirmation checks must be verified for the selected agent. |
| [Agent installation in Microsoft Copilot](https://learn.microsoft.com/copilot/manage/copilot-agent-install) | Microsoft Learn, retrieved `2026-12-10`; distinguishes admin- and user-installed agent governance; tenant feasibility remains unverified. |
| Business-source search | Searched Markdown frontmatter under `.copilot-tracking/` and `docs/` for `brd_id` and `prd_id`, and checked `docs/planning/adrs/` for `.adr-config.yml` and Markdown ADRs. Found the cited BRD, PRD, and `ADR-0001`; no other matching BRD/PRD sources or ADR documents were found. |

## Critique Disposition

* Critique setting and provenance: `standard`; default, no user override.
* Critique status: Complete; verdict `Revise`.
* Latest critique and verdict: [`.copilot-tracking/reviews/plans/2026-12-10/insurance-assistant-mvp-plan-critique.md`](../../reviews/plans/2026-12-10/insurance-assistant-mvp-plan-critique.md); `Revise`.
* Earlier critiques: None for this plan.
* Limitations: The critique used the supplied prior-work summary and plan; BRD, PRD, and ADR status metadata was checked afterward, but external Microsoft pages were not reopened. The customer-need gate `P07-T03` was added after the critique from the evidence boundary; no follow-up critique was run under the one-critique-per-plan rule. Partner-specific source/API and account/tenant feasibility remain gates in `P07` and `P11`.

| Critique run and finding | Disposition | Action owner | Exact resolving evidence | Decision route | Plan response or residual risk |
|--------------------------|-------------|--------------|--------------------------|---------------|--------------------------------|
| Initial `PC-001`: define observable MVP acceptance outcomes | resolved | Planning parent | `P10-T01` Requirements and Details specify observable access, citation, failure, language, escalation, audit, test ownership, and validation evidence conditions | Direct correction | No metric threshold or compliance claim was introduced. |
| Initial `PC-002`: make target repository and environment a `P08` gate | resolved | Planning parent | `P08` and `P08-T01`/`P08-T02` now require Product Owner authorization of the target app repository and non-production environment | Direct correction | Component paths remain intentionally unknown until the repository is supplied. |
| Initial `PC-003`: preserve confirmation before the external read-only lookup | resolved | Planning parent | `FR-012`, `P07-T02`, `P08-T02`, and `P10-T01` require explicit confirmation before the external call and no call on cancellation or decline | Direct correction | No user decision is needed; the plan follows the direct confirmation requirement. |

## Artifact Self-Check

* [x] Executive Summary, What You May Not Know, and Phase Checklist lead and explain the plan.
* [x] Confirmed direction, decisions, readiness, goals, scope, requirements, risks, and dependencies are consistent.
* [x] Decision participation and provenance are recorded; the user-selected scenario is explicitly not treated as customer validation.
* [x] Every `FR-nnn` and `NFR-nnn` is cited by at least one task's Requirements.
* [x] Every phase has Goals, Dependencies, and a Changes in the map line; every task has Goals, Requirements, Details, References, and Dependencies in order.
* [x] Task goals state outcomes; details preserve evidence boundaries and implementation judgment.
* [x] Risks and open questions name affected tasks, owners, and smallest evidence/actions.
* [x] Existing internal links resolve relative to the plan; paths not created yet remain in backticks.
* [x] The logical map shows the requested workflow, its evidence record, and the known uncertainty without inventing code paths or current source authority.
* [x] Map arrows and tags match the phase lines; the diagrams have accessible titles and descriptions and avoid fills, fonts, and renderer initialization.
* [x] Test ownership, no removals, test-addition limit, semantic/regression coverage, canonical/generated target boundary, and validation evidence are recorded in `P10-T01`.
* [x] Critique setting, provenance, execution, verdict, and all three finding dispositions are recorded. No finding remains open.
* [x] Planning readiness, continuation owner, gates, next action, and changes-record path are consistent.
* [x] Follow-up items remain outside active phase and task completion.
* Checked sections: plan structure, requirements coverage, task dependencies, source status, internal links, critique dispositions, and evidence boundaries.
* Missing or limited sections: mobile-app and service repository paths are not supplied; Microsoft documentation was not reopened after the critique; Mermaid light/dark rendering was not checked.

## Follow-Up Items

* Revisit the remaining six workshop scenarios only after the claim-status MVP has owner-reviewed evidence; they are outside the current single-job scope. Product Owner owns the prioritization.
* If a transactable Marketplace or Agent Store route is selected, create or update the shared monetization plan through the Marketplace workflow; this plan does not set prices, fees, terms, or commercial approvals. Product and finance owners decide whether to start that work.

## Handoff

* No implementation or publication was performed. The plan is ready to start `/rpi-implement` at `P07`; `P08` must not begin until the customer-need, authoritative source, access/confirmation, target-repository, and non-production-environment gates are satisfied. Record approved evidence and any implementation results in `.copilot-tracking/changes/2026-12-10/insurance-assistant-mvp-changes.md`.
