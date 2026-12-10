<!-- markdownlint-disable-file -->
<!-- markdown-table-prettify-ignore-start -->
# Issues Plan - Insurance Assistant MVP

* **Repository**: `TOG-HVE-Workshop/hve-innovation-A`
* **Source scope**: Draft insurance-assistant PRD plus user-confirmed claim-status MVP plan
* **Autonomy**: partial
* **Framework lens**: Generic platform-native
* **Operation boundary**: Planning only; no tracker mutation

## Hierarchy and Field Validation

* Read-only issue-type discovery confirmed enabled `Feature`, `Task`, and `Bug` for this repository. Only `Feature` and `Task` are proposed.
* The PRD hierarchy reference models one tracking issue as a Feature and deliverable issues as Task children.
* Actual sub-issue capability/parent linkage is **needs_review**: no existing issue was available to inspect, and no read-only response has confirmed support. The desired parent relation below is a planning hypothesis, not a validated API field.
* `title` and `body` are the standard issue create fields. `type` is proposed only with the exact discovered values. Labels, milestone, assignees, priority/status custom fields, and any unvalidated parent field are omitted.
* No parent or child issue has been created. Every identifier below is workflow-local and must not be sent to GitHub.

## IS001 - Create - Feature Parent - Authenticated read-only claim-status MVP

* **item_key**: `{{TEMP-1}}`
* **item_type**: `Feature` (validated)
* **parent**: none
* **needs_review**: true — candidate hierarchy cannot be linked until sub-issue support is confirmed.
* **summary**: Deliver a narrowly scoped, authenticated member claim-status lookup in the chat-based mobile experience. The MVP is read-only and requires an owner-verified source, backend-enforced permission, explicit user confirmation before external lookup, a supported citation, English/Filipino response, clear uncertainty, and owner-approved human escalation.
* **labels/milestone/assignees**: omitted (optional; not validated or required).

### body

```markdown
Plan and deliver one authenticated member claim-status lookup in the chat-based mobile experience. This is a read-only MVP; the customer need, authoritative source, access rules, product repository, environment, support route, and release approval must be verified by accountable owners before implementation or pilot claims.

## Children

- Validate the claim-status need and owner-approved source/access contract
- Enforce backend identity and claim authorization
- Integrate one confirmed, read-only claim-status lookup
- Deliver cited bilingual status, uncertainty, and human escalation
- Validate the MVP and define evidence-based pilot gates
- Assess Marketplace and Agent Store readiness provisionally

## Acceptance Criteria

- [ ] One claim-status lookup is available only to an authenticated and authorized member, after the source and access contract are owner-approved.
- [ ] The user explicitly confirms before the external read-only lookup; a decline or cancellation makes no external request.
- [ ] The assistant presents only an owner-approved result with a supporting source citation, or states that it cannot verify the result and offers only an approved human-support route.
- [ ] English and Filipino response behavior and the relevant failure/access states are validated with synthetic or approved non-production evidence.
- [ ] No external write action is exposed or invoked; no production readiness, compliance, customer validation, or target attainment is claimed without evidence.
- [ ] Any pilot or publication-readiness claim remains gated on separate qualified human approval and verified owner evidence.

## Related

- This parent/child outline is a proposed hierarchy only; sub-issue capability is pending validation.
- The target product repository and non-production environment must be identified and authorized before implementation.
```

### payload

```json
{
  "owner": "TOG-HVE-Workshop",
  "repo": "hve-innovation-A",
  "title": "feat: plan authenticated read-only claim-status MVP",
  "type": "Feature"
}
```

## IS002 - Create - Task - Validate need and owner-approved source/access contract

* **item_key**: `{{TEMP-2}}`
* **item_type**: `Task` (validated)
* **parent**: candidate `{{TEMP-1}}` — **needs_review**, no link operation until capability is confirmed.
* **source trace**: RPI P07-T01, P07-T02, P07-T03; PRD FR-002, FR-004, AC-003–AC-005, AC-011, AC-013; user-selected D17 planning scope.
* **body**:

```markdown
Before any integration work, validate the selected claim-status job with approved evidence and obtain owner confirmation of the authoritative source/result contract, member authorization boundary, and explicit-confirmation rule. The current scenario is a planning hypothesis; do not treat it as customer-validated need or assume an API.

## Acceptance Criteria

- [ ] An approved evidence pointer supports the identified user need and member segment, or the result is explicitly retained as an unvalidated planning hypothesis and implementation remains blocked.
- [ ] A system/source owner confirms whether an authoritative claim-status source is available and defines the permitted result fields, source reference/time, freshness, and unavailable or ambiguous-result behavior.
- [ ] Product and system/identity owners define the backend-enforced member-to-claim authorization rule and fail-closed behavior.
- [ ] The member must explicitly confirm before the external read-only request; decline or cancellation results in no protected-data request.
- [ ] No member or production data is copied into workshop artifacts.

## Related

- Depends on owner evidence before implementation.
```

### payload

```json
{
  "owner": "TOG-HVE-Workshop",
  "repo": "hve-innovation-A",
  "title": "feat: validate claim-status need and source access contract",
  "type": "Task"
}
```

## IS003 - Create - Task - Enforce backend identity and claim authorization

* **item_key**: `{{TEMP-3}}`
* **item_type**: `Task` (validated)
* **parent**: candidate `{{TEMP-1}}` — **needs_review**, no link operation until capability is confirmed.
* **source trace**: RPI P08-T01; PRD FR-004, NFR-001, AC-002–AC-004, AC-013.
* **body**:

```markdown
After the owner-approved identity and access contract and authorized target repository/environment are available, ensure protected claim retrieval is gated by backend validation of the member identity and permitted claim scope. Do not infer identity or permission from chat text or client state.

## Acceptance Criteria

- [ ] Missing, expired, denied, or insufficient identity/permission fails closed without disclosing protected claim information or revealing claim existence.
- [ ] The backend checks that the requested claim belongs to the authenticated member under the approved access rule before retrieval.
- [ ] Negative tests cover missing identity, expired identity, insufficient permission, and a claim not belonging to the authenticated member using synthetic or approved non-production data.
- [ ] No production member record is used in repository test evidence.

## Related

- Depends on the owner-approved source/access contract and Product Owner authorization of the target product repository and non-production environment.
```

### payload

```json
{
  "owner": "TOG-HVE-Workshop",
  "repo": "hve-innovation-A",
  "title": "feat: enforce backend identity and claim authorization",
  "type": "Task"
}
```

## IS004 - Create - Task - Integrate one confirmed read-only claim lookup

* **item_key**: `{{TEMP-4}}`
* **item_type**: `Task` (validated)
* **parent**: candidate `{{TEMP-1}}` — **needs_review**, no link operation until capability is confirmed.
* **source trace**: RPI P08-T02 and plan FR-012; PRD FR-002, FR-004, AC-003–AC-005, AC-007.
* **body**:

```markdown
Integrate one claim-status request only through the source and API verified by accountable owners. Require authorization and explicit user confirmation before any external read. Keep all external write or transaction paths out of this MVP.

## Acceptance Criteria

- [ ] Only one authorized claim-status lookup is requested from the owner-verified source and only after explicit user confirmation.
- [ ] Decline or cancellation makes no external request and reveals no protected claim information.
- [ ] The response contains only owner-approved status fields and preserves the approved source reference/time needed to support the result.
- [ ] Unavailable, ambiguous, stale, conflicting, or non-authoritative results are not presented as confirmed, and no substitute source is silently used.
- [ ] No external write or transaction endpoint is called.
- [ ] If the source/access contract or authorized product repository/environment is unavailable, implementation remains blocked rather than substituting a mock as production evidence.

## Related

- Depends on the approved source, access, and confirmation contract plus the backend authorization gate.
```

### payload

```json
{
  "owner": "TOG-HVE-Workshop",
  "repo": "hve-innovation-A",
  "title": "feat: integrate one confirmed read-only claim lookup",
  "type": "Task"
}
```

## IS005 - Create - Task - Deliver cited bilingual status and safe recovery

* **item_key**: `{{TEMP-5}}`
* **item_type**: `Task` (validated)
* **parent**: candidate `{{TEMP-1}}` — **needs_review**, no link operation until capability is confirmed.
* **source trace**: RPI P09-T01, P09-T02; PRD FR-001, FR-005, NFR-003, AC-001, AC-005, AC-008, AC-009, AC-012.
* **body**:

```markdown
Present an authorized claim-status result in the user's supported language with a usable owner-approved source citation. When the result cannot be verified, communicate the limitation and provide only the human escalation route approved by the support owner.

## Acceptance Criteria

- [ ] English and Filipino status responses are evaluated against an approved method; language quality or parity is not assumed.
- [ ] Each factual status statement is supported by the owner-approved result and its source reference/time; the citation is usable and supports the statement.
- [ ] Missing, stale, conflicting, unavailable, or insufficient evidence is not presented as verified.
- [ ] An approved human-support route is offered for unresolved cases; no contact, service level, or escalation behavior is invented.
- [ ] The experience does not add eligibility, benefit, legal, or transaction advice beyond the read-only claim-status job.

## Related

- Depends on the owner-approved source contract and the read-only lookup result.
```

### payload

```json
{
  "owner": "TOG-HVE-Workshop",
  "repo": "hve-innovation-A",
  "title": "feat: deliver cited bilingual claim status and recovery",
  "type": "Task"
}
```

## IS006 - Create - Task - Validate MVP and define pilot evidence gates

* **item_key**: `{{TEMP-6}}`
* **item_type**: `Task` (validated)
* **parent**: candidate `{{TEMP-1}}` — **needs_review**, no link operation until capability is confirmed.
* **source trace**: RPI P10-T01, P10-T02; PRD NFR-001, NFR-003, NFR-004, AC-002–AC-005, AC-008–AC-013, GOAL-004.
* **body**:

```markdown
Validate the selected claim-status workflow with repeatable, traceable synthetic or approved non-production evidence. Define owner-approved measurement and review gates before any pilot; workshop targets are not measured results or release criteria.

## Acceptance Criteria

- [ ] Validation covers authorized and denied access, cross-member access, expired identity, explicit confirmation and cancellation, source outage/uncertainty, citation support, English and Filipino behavior, and approved escalation.
- [ ] The tests verify no external write endpoint is invoked and no external lookup occurs without explicit confirmation.
- [ ] Minimum audit/monitoring data, access, retention, and privacy rules are approved by accountable owners before audit validation; no fields or retention periods are invented.
- [ ] The 80% claim-status self-service-resolution goal remains workshop-only unless its population, numerator, denominator, baseline, window, sample sufficiency, source, and accountable owner are approved.
- [ ] No response-time target from the public-inquiry scenario or other new numeric threshold is transferred to this MVP.
- [ ] Any pilot decision requires separate human approval and required qualified product, security, privacy, Responsible AI, accessibility, source, and QA evidence.

## Related

- Depends on the implemented claim-status flow and its safe response states; does not authorize pilot or production data use.
```

### payload

```json
{
  "owner": "TOG-HVE-Workshop",
  "repo": "hve-innovation-A",
  "title": "test: validate claim-status MVP and pilot evidence gates",
  "type": "Task"
}
```

## IS007 - Create - Task - Assess Marketplace and Agent Store readiness provisionally

* **item_key**: `{{TEMP-7}}`
* **item_type**: `Task` (validated)
* **parent**: candidate `{{TEMP-1}}` — **needs_review**, no link operation until capability is confirmed.
* **source trace**: RPI P11-T01, P11-T02 and plan NFR-006; publication-readiness artifacts.
* **body**:

```markdown
Assess whether a Marketplace or Microsoft 365 Copilot Agent Store route applies to the selected mobile-app MVP. Treat the result as provisional until current route guidance, package applicability, authorized Partner Center state, tenant feasibility, and qualified owner reviews are verified.

## Acceptance Criteria

- [ ] The assessment distinguishes the mobile-app MVP from possible Marketplace, organization-catalog, direct-sharing, or Agent Store experiences without assuming route eligibility.
- [ ] Current route-specific requirements are checked for the exact artifact and intended audience.
- [ ] Authorized publisher and tenant administrators provide account- and tenant-specific feasibility evidence, or readiness remains explicitly unknown/provisional.
- [ ] No account configuration, upload, submission, publication, commercial commitment, or production-readiness claim is made.
- [ ] Credentials, account identifiers, tax/banking data, and sensitive tenant configuration are not copied into the issue or repository.

## Related

- Publication readiness is a separate human decision; this work item is an assessment only.
```

### payload

```json
{
  "owner": "TOG-HVE-Workshop",
  "repo": "hve-innovation-A",
  "title": "docs: assess Marketplace and Agent Store readiness provisionally",
  "type": "Task"
}
```

## Relationships and Execution Dependencies

| Parent | Child | Relationship | Status |
|---|---|---|---|
| `{{TEMP-1}}` | `{{TEMP-2}}` | Candidate sub-issue | `needs_review` — no hierarchy capability confirmation |
| `{{TEMP-1}}` | `{{TEMP-3}}` | Candidate sub-issue | `needs_review` — no hierarchy capability confirmation |
| `{{TEMP-1}}` | `{{TEMP-4}}` | Candidate sub-issue | `needs_review` — no hierarchy capability confirmation |
| `{{TEMP-1}}` | `{{TEMP-5}}` | Candidate sub-issue | `needs_review` — no hierarchy capability confirmation |
| `{{TEMP-1}}` | `{{TEMP-6}}` | Candidate sub-issue | `needs_review` — no hierarchy capability confirmation |
| `{{TEMP-1}}` | `{{TEMP-7}}` | Candidate sub-issue | `needs_review` — no hierarchy capability confirmation |

Implementation dependencies expressed in item bodies:

* IS002 (need/source/access contract) gates IS003 and IS004.
* IS003 (backend authorization) gates IS004.
* IS004 (verified read-only result) gates IS005.
* IS003, IS004, and IS005 gate IS006.
* P07 scope definition and P10 evidence gate the provisional assessment in IS007.

No Link operation is included in the handoff until the parent-child capability is validated. Do not send the `parent` planning relationship or any temporary reference to GitHub as a field value.

<!-- markdown-table-prettify-ignore-end -->
