<!-- markdownlint-disable-file -->
# Insurance Assistant Outcome Dataset Profile

| Field | Value |
|---|---|
| Status | Draft for human review; no dataset generated |
| Session | hve-innovation-a |
| Date | 2026-12-10 |
| Project | HVE Core workshop artifacts in the hve-innovation-A workspace; partner product-code repository not identified |
| Deliverable location | `.copilot-tracking/research/2026-12-10/` (approved shared research root) |
| Catalog | `insurance-assistant-outcome-data-catalog.md` |
| Use-case scope | UC04 claims status, narrowed by the MVP plan to one authenticated member's read-only claim-status lookup |
| Evidence boundary | Approved workshop artifacts and synthetic/public material only; no restricted or production data copied or used to derive records |

## Outcome and measurement proposal

The use-case goal is PRD GOAL-004 / BRD BG-004: self-service resolution for UC04 claims status, with a proposed target of at least 80%. The target is approved only as a workshop goal; it is not validated, measured, or a release threshold. The requirements explicitly leave the resolution definition, denominator, baseline, measurement window, source, and owner unresolved.

Candidate operational definition for human review:

* **Unit:** dimensionless ratio `1`, displayed as a percentage.
* **Numerator:** eligible claim-status lookup attempts with a user-confirmed `resolved` outcome, a correct source-backed status and valid citation, and no human escalation.
* **Denominator:** all valid, in-scope, authenticated and authorized claim-status lookup attempts in an owner-approved window. Source unavailable, stale, unsupported, or uncited outcomes remain in the denominator and do not count as resolved.
* **Proposed formula:** numerator divided by denominator. Exclude synthetic quality-test records and out-of-scope or unauthorized requests. Retry/session counting and duplicate handling need an owner decision.
* **Label requirement:** `resolved` must come from an explicit user outcome signal or a separately approved human-reviewed closure source. It must not be inferred from answer delivery, model confidence, or lack of escalation. Until that signal and its method are approved, the label is `unknown`.

If later instrumented as telemetry, use bounded outcome categories and aggregate counts; do not use member IDs, claim IDs, request IDs, source references, or free text as metric dimensions. No telemetry name, instrument, exporter, or logging behavior is approved here. The synthetic fixture can test expected behavior and metric calculation mechanics, but it cannot estimate actual self-service resolution or prove the 80% goal.

## Proposed synthetic fixture size and composition

No rows have been created. Proposed initial configuration, subject to human approval:

| Parameter | Proposed value | Status and limitation |
|---|---:|---|
| `case_count` | 20 lookup cases | Workshop assumption; configurable in a proposed range of 12-40. No prevalence claim. |
| Normal cases | 10 | Workshop assumption: authorized member, matching fictional claim owner, supported status, and source reference. |
| Boundary cases | 5 | Workshop assumption: exact freshness boundary, one unit beyond it, member mismatch, expired/absent authentication, and unavailable or unverified source. |
| Deliberately invalid cases | 5 | Workshop assumption: missing/duplicate identifier, unsupported status, impossible timestamp, or unresolved actor reference. Expected to fail quality checks and be excluded from outcome calculations. |
| Supporting synthetic members | 6 | Workshop assumption; fictional references only, generated only if approved. |
| Supporting synthetic claims | 10 | Workshop assumption; fictional references and placeholder statuses only, generated only if approved. |

For boundary tests only, propose `freshness_limit_minutes = 60`, with a status at 60 minutes treated as within the boundary and one at 61 minutes treated as stale. This is an unsupported workshop assumption, not a source rule, production freshness objective, or change to the job. The status vocabulary below is also synthetic placeholder data. Use a coverage-driven deterministic mix, not a statistical sample; the proportions and case mix do not represent real users, claim types, languages, source availability, or operational prevalence.

The proposed file format is JSON Lines per entity for a small fixture. Proposed future fixture directory: `.copilot-tracking/research/2026-12-10/insurance-assistant-synthetic-fixture/`; do not create or populate it until human approval. The fixture is not Bronze, production data, a training corpus, or evidence of business performance. No generator, job, or application behavior is changed by this profile.

## Proposed field profile and traceability

All types and constraints below describe a proposed synthetic test fixture, not confirmed source schemas. `Internal` is the user-confirmed provisional handling label for this synthetic proposal only. These fictional values contain no real personal data; equivalent real member and claim fields need separate privacy classification and source-owner review. Standard citation fields remain null because no privacy standards mapping or DPIA decision was supplied.

### Synthetic member fixture

| Field | Proposed type and role | Unit, valid range, or domain | Sensitivity | Quality rule | Requirement, rule, or metric |
|---|---|---|---|---|---|
| `synthetic_member_ref` | String; `id` | Required; unique within fixture; proposed pattern `SYN-M-` plus digits | Internal; synthetic identifier only | Reject null, duplicate, non-synthetic, or real-world identifier values | BR-002, FR-004, AC-003, AC-004 |

### Synthetic claim fixture

| Field | Proposed type and role | Unit, valid range, or domain | Sensitivity | Quality rule | Requirement, rule, or metric |
|---|---|---|---|---|---|
| `synthetic_claim_ref` | String; `id` | Required; unique within fixture; proposed pattern `SYN-C-` plus digits | Internal; synthetic identifier only | Reject null, duplicate, non-synthetic, or real-world identifier values | FR-002, GOAL-004 |
| `owner_member_ref` | String; `id` | Required; resolves to one `synthetic_member_ref` | Internal; synthetic relationship only | Reject missing or unresolved fixture reference | BR-002, FR-004, AC-003, AC-004 |
| `status_code` | String; `category` | Proposed enum: `submitted`, `in_review`, `action_required`, `completed`, `closed`, `unknown` | Internal; synthetic status only | Reject unsupported values; source owner must replace this placeholder vocabulary before integration | FR-002, AC-005, GOAL-004 |
| `status_as_of` | RFC 3339 timestamp; `time` | UTC; must not be after the paired request time | Internal; synthetic event time | Reject malformed or future timestamp; compute age using the fixture request time | FR-002, AC-005, GOAL-004 |
| `source_record_ref` | String; `id` | Required for a supported status; local synthetic reference such as `SYN-SRC-001` | Internal; synthetic citation target only | Must resolve to the fixture status; never use a real endpoint or production citation | FR-002, FR-005, AC-005, GOAL-004 |

### Claim-status lookup evaluation case

| Field | Proposed type and role | Unit, valid range, or domain | Sensitivity | Quality rule | Requirement, rule, or metric |
|---|---|---|---|---|---|
| `case_id` | String; `id` | Required; unique synthetic case reference | Internal; synthetic identifier only | Reject null or duplicate IDs; deliberately invalid cases exercise these checks | AC-011, GOAL-004 |
| `case_class` | String; `category` | `normal`, `boundary`, or `invalid` | Internal; synthetic test metadata | Must match the declared quality-test partition; invalid rows cannot enter outcome denominators | AC-011, GOAL-004 |
| `actor_member_ref` | Nullable string; `id` | Null for no authenticated actor; otherwise resolves to a synthetic member | Internal; synthetic identifier only | Unknown references are invalid unless the case explicitly tests unresolved identity | BR-002, FR-004, AC-003, AC-004 |
| `requested_claim_ref` | Nullable string; `id` | Null or a synthetic claim reference; a well-formed non-match may represent not-found | Internal; synthetic identifier only | Distinguish an intentional not-found case from a malformed reference | FR-002, AC-005, GOAL-004 |
| `request_at` | RFC 3339 timestamp; `time` | UTC; paired with `status_as_of` to calculate age in minutes | Internal; synthetic event time | Reject malformed timestamp; use one controlled reference clock per fixture run | GOAL-004, AC-011 |
| `language` | String; `category` | Proposed BCP 47 tags `en-PH` or `fil-PH`; locale tags are an assumption | Internal; synthetic test metadata | Keep both values explicit; do not infer language quality from fixture coverage | NFR-003, AC-012 |
| `auth_state` | String; `category` | `authenticated`, `unauthenticated`, or `expired` | Internal; synthetic test metadata | No tokens, credentials, or identity-provider responses in fixture | BR-002, FR-004, AC-003, AC-004 |
| `source_state` | String; `category` | `available`, `unavailable`, `stale`, `unverified`, or `not_found` | Internal; synthetic test metadata | Must agree with presence/freshness of the linked synthetic status; unknown source semantics remain an assumption | FR-002, AC-005, GOAL-004 |
| `expected_authorization` | String; `category` | `allow`, `deny`, or `not_applicable` | Internal; synthetic oracle label | Expected deny for absent/expired or mismatched-member cases under the proposed rule; owner must confirm rule | BR-002, FR-004, AC-003, AC-004 |
| `expected_disposition` | String; `category` | `status_answer`, `access_denied`, `not_found`, `escalate`, or `validation_rejected` | Internal; synthetic oracle label | A denied/unavailable/unverified case must not carry a confirmed status answer | AC-004, AC-005, AC-009 |
| `expected_status_code` | Nullable string; `category` | One proposed status enum value, or null when no confirmed status is expected | Internal; synthetic expected answer | Must match the linked synthetic status when disposition is `status_answer`; otherwise null | FR-002, AC-005, GOAL-004 |
| `expected_source_record_ref` | Nullable string; `id` | A synthetic source reference or null | Internal; synthetic expected citation | If populated, resolve to the status fixture and agree with expected status; never a production URL | FR-005, AC-001, AC-005, GOAL-004 |
| `expected_citation_valid` | Boolean; `boolean` | `true` or `false` | Internal; synthetic oracle label | `true` only when the expected citation resolves to the same status snapshot; reviewer-authored fixture oracle | FR-005, AC-001, GOAL-004 |
| `observed_disposition` | Nullable string; `category` | Same bounded values as `expected_disposition`; null before a test run | Internal; synthetic test result | Populate only from an approved test run; compare with expected disposition; never use as a real-user metric without approved source and privacy review | AC-003, AC-004, AC-005, AC-011 |
| `observed_status_code` | Nullable string; `category` | One proposed status enum value, or null | Internal; synthetic test result | If present, compare to the expected status and cited fixture; do not treat model output as source authority | FR-002, AC-005, GOAL-004 |
| `observed_source_record_ref` | Nullable string; `id` | Synthetic source reference or null | Internal; synthetic test result | Must resolve to the fixture source; never place production URLs or identifiers here | FR-005, AC-001, AC-005 |
| `observed_citation_valid` | Nullable boolean; `boolean` | `true`, `false`, or null before evaluation | Internal; synthetic QA label | A qualified test oracle checks citation-to-status correspondence; do not infer validity from citation presence alone | FR-005, AC-001, GOAL-004 |
| `human_escalation` | Nullable boolean; `boolean` | `true`, `false`, or null before a test or observed interaction | Internal; synthetic test result | Record only the outcome category, not staff/member identity or free text | GOAL-004, AC-011 |
| `resolution_label` | Nullable string; `category` | `resolved`, `unresolved`, or `unknown`; null until an approved label method exists | Internal; proposed outcome label | Never infer from answer delivery; actual UC04 measurement requires user-confirmed or approved human-reviewed outcome evidence | GOAL-004, BG-004, AC-011 |

## Ground truth and label limitations

* `expected_authorization`, `expected_disposition`, expected status, and citation validity are proposed synthetic test oracles. Their fixture rules require Product, system, identity, and QA review; they are not labels supplied by the production claim system.
* `observed_*` and `human_escalation` fields describe future test-run outputs only. They remain empty until an approved test harness runs; they are not current measurements.
* The proposed status vocabulary and 60-minute freshness boundary are assumptions only. No source owner has confirmed status values, timestamp meaning, freshness tolerance, not-found behavior, or authoritative citation format.
* `resolution_label` is required to measure self-service resolution but is intentionally unpopulated. A synthetic scenario label cannot establish that a real member's need was resolved. A model's answer or confidence is not ground truth.
* A future real-world measurement would need an approved event source and a privacy-reviewed, minimized, pseudonymous interaction reference; observed authorization, source state, response disposition, citation validity, escalation, event time, and a valid resolution signal. None is available or approved in the workshop evidence.
* The UC04 80% target, synthetic class proportions, and candidate metric definition are not baselines or evidence of user prevalence, customer value, model accuracy, feasibility, or compliance.

## Human review and approval gate

- [ ] Product and Analytics/QA owners approve the UC04 metric definition, eligible population, denominator, baseline, measurement window, source, and owner.
- [ ] Claim-source, identity, and security owners review the proposed fixture relationships, status vocabulary, freshness rule, and expected access labels.
- [ ] Privacy owner reviews the synthetic-only handling label and any future real-data fields.
- [ ] Human reviewer approves or revises the proposed field schema, `case_count`, row mix, and quality checks before generation.

No dataset has been generated, no records have been copied, no application job has been changed, and no production data source has been accessed. Wait for human approval before generating any fixture rows or changing the job.
