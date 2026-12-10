<!-- markdownlint-disable-file -->
<!-- markdown-table-prettify-ignore-start -->
# PRD Analysis - Insurance Assistant MVP

* **Artifact(s)**:
  * `.copilot-tracking/prd-sessions/2026-12-10/bfsi-use-case-enhancement-prd.md`
  * `.copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md`
  * `.copilot-tracking/plans/2026-12-10/bfsi-use-case-enhancement-backlog-outline.md`
  * `.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md`
  * `.copilot-tracking/dt/bfsi-use-case-enhancement/experience-rai-plan.md`
* **Repository**: `TOG-HVE-Workshop/hve-innovation-A`
* **Framework lens**: Generic platform-native
* **Autonomy**: partial

## Source Status and Scope

* The PRD has `status: draft`, version 0.2.0, unidentified accountable owners, and no recorded approval date or release sign-off. Its checked human-review box does not establish approval.
* The user explicitly selected one initial MVP job: authenticated, read-only claim-status lookup. This is planning direction, not customer-need validation or release authorization.
* The older backlog outline's UC01 public-inquiry suggestion is superseded for this requested scope. Do not retain UC01 as the MVP or infer that D16 was approved.
* The RPI plan identifies P07 evidence gates, P08 implementation gates, P09 response/recovery, P10 validation and pilot readiness, and P11 provisional publication assessment. It records that the partner identity, claim-status source/API, permission contract, product repository, environment, support route, and publication route are not confirmed.
* The session evidence boundary is controlling for artifacts: do not copy sensitive, confidential, regulated, or production evidence. Use only synthetic or approved public/non-production material.
* The experience RAI plan is still a draft hypothesis, despite its checked qualified-human-review box. That checkbox does not establish validated UX, controls, compliance, or release readiness.

## Codebase and Tracker Context

* Current workspace is `TOG-HVE-Workshop/hve-innovation-A`, a workshop/planning repository; the target mobile-app repository and non-production environment are not supplied. No implementation path or architecture is inferred.
* The user-provided ordinary GitHub issue listing returned no open or closed issues (total count zero).
* Scoped semantic search for claim-status lookup, member authorization, explicit confirmation, and sourced status returned zero results. Similarity: no candidates to assess; no existing issue requires update or merge.
* GitHub identity preflight completed for the destination repository.
* Read-only issue-type discovery for `TOG-HVE-Workshop/hve-innovation-A` returned enabled `Feature`, `Task`, and `Bug`. Planned types are only `Feature` (parent) and `Task` (children).
* No labels, milestone, assignee, or optional workflow fields are proposed.
* Sub-issue capability and parent linkage are not yet confirmed. There are no existing issues on which to inspect parent/child behavior, and the available reads do not independently prove write/link capability. Proposed relations are `needs_review`; do not execute Link operations unless a later read-only validation confirms support.

## Candidate Hierarchy

| Ref | Level/type | Working summary | Planned relation | Validation |
|---|---|---|---|---|
| IS001 | Parent / `Feature` | Authenticated read-only claim-status MVP | Root | Type validated; hierarchy link capability pending |
| IS002 | Child / `Task` | Validate the claim-status need and owner-approved source/access contract | IS001 | Type validated; parent link `needs_review` |
| IS003 | Child / `Task` | Enforce backend identity and claim authorization | IS001 | Type validated; parent link `needs_review` |
| IS004 | Child / `Task` | Integrate one confirmed, read-only claim-status lookup | IS001 | Type validated; parent link `needs_review` |
| IS005 | Child / `Task` | Deliver cited bilingual status, uncertainty, and human escalation | IS001 | Type validated; parent link `needs_review` |
| IS006 | Child / `Task` | Validate the MVP and define evidence-based pilot gates | IS001 | Type validated; parent link `needs_review` |
| IS007 | Child / `Task` | Assess Marketplace and Agent Store readiness provisionally | IS001 | Type validated; parent link `needs_review` |

The root/child structure is a candidate planning view only. If sub-issue capability remains unconfirmed, flatten the branch and seek human direction before execution; do not assume hierarchy or send unvalidated linkage fields.

## Requirement Traceability

| Source requirement/area | Planned item(s) | Treatment |
|---|---|---|
| PRD FR-001: supported English/Filipino answer grounded in approved knowledge with citation | IS004, IS005, IS006 | Applied to one claim-status result only; citations must support each factual statement. Other question categories are deferred. |
| PRD FR-002: authorized member information from owner-approved source | IS002, IS003, IS004, IS006 | Applied to one claim-status lookup. Loan balance, eligibility, and pension use are deferred. |
| PRD FR-003: seven scenario categories | IS001, IS004 | Narrowed by user direction to UC04 claim status; remaining six scenarios are explicitly deferred below. |
| PRD FR-004: authentication and role authorization before disclosure/action | IS002, IS003, IS004, IS006 | Enforce authorization before protected retrieval; no external write action in MVP. |
| PRD FR-005: approved sources and citations | IS002, IS004, IS005, IS006 | Owner-verified source and citations required; knowledge-base management beyond the claim-status result is not assumed. |
| PRD NFR-001: security/privacy for member information and actions | IS002, IS003, IS004, IS006 | Owner-approved access contract and privacy/security evidence required; no effectiveness or compliance claim. |
| PRD NFR-002: proposed UC01 five-second response target | Explicit gap/deferred | UC01-only workshop proposal; not transferred to UC04 or adopted as an MVP threshold. |
| PRD NFR-003: English and Filipino quality | IS005, IS006 | Validate both languages using an approved method; no parity or quality claim absent evidence. |
| PRD NFR-004: monitoring and audit | IS006 | Define and review minimum event data, access, retention, and audit rules before pilot; do not invent fields or retention periods. |
| PRD AC-001 | IS005, IS006 | Scoped to supported claim-status answers and an owner-approved source/reference. |
| PRD AC-002 | IS003, IS006 | No member-specific disclosure to an unauthorized public user. |
| PRD AC-003 | IS003, IS004, IS006 | Return only information allowed for the authenticated member/request from an owner-approved source. |
| PRD AC-004 | IS003, IS004, IS006 | Missing/insufficient auth must not disclose protected information or initiate a request. |
| PRD AC-005 | IS004, IS005, IS006 | Unavailable or non-authoritative integration result is not reported as confirmed. |
| PRD AC-006 | Deferred / gap | Eligibility guidance is outside this MVP. |
| PRD AC-007 | IS004, IS006 | No unsupported or unauthorized action is initiated; MVP exposes no external write action. |
| PRD AC-008 | IS002, IS004, IS006 | Use only source meeting owner-approved approval/citation rules. |
| PRD AC-009 | IS005, IS006 | Unsupported, stale, conflicting, or insufficient result is not presented as verified. |
| PRD AC-010 | Explicit gap/deferred | UC01 response-time evaluation; not a claim-status target. No latency threshold invented. |
| PRD AC-011 | IS006 | Record metric definition, baseline, window, source, and owner as available or explicitly unavailable; UC04 80% remains workshop-only. |
| PRD AC-012 | IS005, IS006 | Evaluate English and Filipino separately unless an aggregation method is approved; not compliance evidence. |
| PRD AC-013 | IS002, IS003, IS006 | Qualified owner evidence for access, privacy, AI safety, governance, monitoring, and audit required before approval/pilot. |
| P07-T01/T02/T03 | IS002 | Validate need, source authority, result contract, access rules, and explicit-confirmation contract before P08. |
| P08-T01/T02 | IS003, IS004 | Backend-enforced identity/access, then one authorized read-only lookup, only after P07 and target repository/environment authorization. |
| P09-T01/T02 | IS005 | Cited bilingual result, visible uncertainty, and only owner-approved human-support route. |
| P10-T01/T02 | IS006 | Synthetic/non-production validation, no write endpoint, metric contract and human pilot gate. |
| P11-T01/T02 | IS007 | Current route assessment and authorized Partner Center/tenant verification; publication readiness remains provisional. |

## Explicitly Deferred PRD Scope and Gaps

1. **Six non-selected scenarios:** UC01 public general inquiries, UC02 loan balance, UC03 eligibility, UC05 pension inquiries, UC06 guided transactions, and UC07 knowledge management. PRD FR-003 remains broader than this MVP; none are silently claimed as delivered.
2. **External write actions and transactions:** transaction initiation, previews, confirmation for writes, cancellation, retry, duplicate prevention, pending/unknown completion, and backend-confirmed transaction completion are out of MVP scope. No write endpoint or external action is permitted.
3. **Eligibility decisions or advice:** no eligibility determination, approval/denial, or use of the named eligibility API as an authority. PRD AC-006 is deferred.
4. **Other member data and account categories:** no loan, pension, or unrelated member account lookup.
5. **Customer need and segment:** selected claim-status job remains a workshop/planning hypothesis until approved evidence validates the need and target member segment.
6. **Source/API authority and access contract:** no claim-status API, SAP contract, field list, freshness rule, permission matrix, or data source authority is assumed. P07 gates any P08 integration.
7. **Implementation repository and environment:** target mobile-app repository, canonical code/test locations, and non-production environment are unknown and must be authorized before implementation.
8. **Operational/security/privacy/RAI controls:** no identity flow, tenant, role map, data categories, consent rules, telemetry schema, retention, audit control, compliance result, control effectiveness, or risk tier is invented. Qualified owner review remains required.
9. **Human support and language/accessibility:** no support contact, service level, escalation owner, accessibility standard/conformance, or validated language-quality threshold is supplied. Use only owner-approved escalation; no support route is invented.
10. **Metrics:** UC04's 80% self-service-resolution figure remains a workshop goal, not an accepted threshold or measured result. The UC01 five-second response target is excluded. No new performance or outcome target is added.
11. **Publication:** public Marketplace or Agent Store route, artifact eligibility, offer type, commercial model, Partner Center status, and tenant feasibility are unconfirmed. P11 is an assessment only; no configuration, submission, publication, or readiness claim.
12. **All release decisions:** priority, timeline, release boundary, product approval, implementation authorization, and pilot authorization remain with accountable owners.

## Open Decisions and Gates

* Product/customer owners supply approved evidence of need and segment before P08.
* System/content owners verify authoritative claim source, permitted fields, result citation/reference, freshness, and failure semantics.
* Product/identity/system owners approve backend authorization and explicit confirmation before the external read-only request; decline/cancel must make no external call.
* Product Owner authorizes the target product repository and non-production environment.
* Support owner identifies an approved escalation route; until then, do not claim end-to-end readiness.
* Qualified privacy, security, Responsible AI, accessibility, product, source, and QA reviewers define evidence/acceptance rules before pilot approval.
* Publication claims remain provisional until route-specific evidence, Partner Center state, tenant feasibility, and owner approvals are verified.
* GitHub sub-issue capability remains `needs_review`; do not link parent and child issues until read-only validation confirms it.

## Similarity Assessments

| Existing issue | Status/type | Category | Evidence and action |
|---|---|---|---|
| None found | n/a | No candidate pairs | User-provided issue list and scoped semantic search both returned zero; no updates or merges planned. |

<!-- markdown-table-prettify-ignore-end -->
