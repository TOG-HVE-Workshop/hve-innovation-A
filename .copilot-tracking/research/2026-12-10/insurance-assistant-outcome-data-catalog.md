---
catalog_version: DS_CATALOG_V1
engagement: hve-innovation-a
generated_at: "2026-12-10T17:22:42+08:00"
last_enriched: "2026-12-10T17:22:42+08:00"
entities:
  - id: synthetic-member
    name: Synthetic member fixture
    description: Fictional principal reference used only to exercise claim-status authorization cases.
    source:
      system: Proposed synthetic fixture; not generated
      location: .copilot-tracking/research/2026-12-10/insurance-assistant-synthetic-fixture/
      format: jsonl
      access_confirmed: false
    tier: sandbox
    grain: One entirely fictional member-principal fixture.
    volume:
      row_estimate: null
      period_covered: null
      update_frequency: One-off fixture if approved
    profile_ref: insurance-assistant-outcome-dataset-profile.md
    classification:
      sensitivity: internal
      contains_personal_data: false
      data_categories:
        - Synthetic test-fixture identifiers
      gdpr_article: null
      ccpa_section: null
      nist_pf_category: null
      nistir8062_objective: null
      owasp_privacy_id: null
      dpia_ref: null
    lineage:
      derived_from: []
      transform_ref: null
    open_questions:
      - Confirm the proposed sandbox tier and internal handling label before any fixture is generated.
      - Confirm the owner-approved member-to-claim authorization rule; no real member mapping is available.
  - id: synthetic-claim
    name: Synthetic claim fixture
    description: Fictional claim and current-status snapshot used to exercise a read-only status lookup.
    source:
      system: Proposed synthetic fixture; not generated
      location: .copilot-tracking/research/2026-12-10/insurance-assistant-synthetic-fixture/
      format: jsonl
      access_confirmed: false
    tier: sandbox
    grain: One fictional claim with one synthetic current-status snapshot.
    volume:
      row_estimate: null
      period_covered: null
      update_frequency: One-off fixture if approved
    profile_ref: insurance-assistant-outcome-dataset-profile.md
    classification:
      sensitivity: internal
      contains_personal_data: false
      data_categories:
        - Synthetic claim-status test data
      gdpr_article: null
      ccpa_section: null
      nist_pf_category: null
      nistir8062_objective: null
      owasp_privacy_id: null
      dpia_ref: null
    lineage:
      derived_from: []
      transform_ref: null
    open_questions:
      - Verify the authoritative claim-status source and its field, status, freshness, and citation semantics.
      - Confirm whether a current snapshot is sufficient or whether status history is required.
  - id: claim-status-lookup-case
    name: Claim-status lookup evaluation case
    description: One fictional request scenario with expected access and response labels for synthetic quality and acceptance checks.
    source:
      system: Proposed synthetic fixture; not generated
      location: .copilot-tracking/research/2026-12-10/insurance-assistant-synthetic-fixture/
      format: jsonl
      access_confirmed: false
    tier: sandbox
    grain: One fictional claim-status lookup test scenario.
    volume:
      row_estimate: null
      period_covered: null
      update_frequency: One-off fixture if approved
    profile_ref: insurance-assistant-outcome-dataset-profile.md
    classification:
      sensitivity: internal
      contains_personal_data: false
      data_categories:
        - Synthetic test-fixture identifiers
        - Synthetic expected-outcome labels
      gdpr_article: null
      ccpa_section: null
      nist_pf_category: null
      nistir8062_objective: null
      owasp_privacy_id: null
      dpia_ref: null
    lineage:
      derived_from: []
      transform_ref: null
    open_questions:
      - Confirm outcome eligibility, denominator, duplicate-attempt handling, measurement window, baseline, and owner for GOAL-004.
      - Do not populate user-resolution labels from model output or scenario expectation alone.
      - Confirm whether synthetic prompt text is needed; no free-form user text is proposed.
relationships:
  - id: rel-member-claim
    from: synthetic-member
    to: synthetic-claim
    cardinality: one-to-many
    from_minimum: one
    to_minimum: zero
    join_keys:
      from_field: synthetic_member_ref
      to_field: owner_member_ref
    confidence: assumed
    basis: Proposed fixture ownership relationship for BR-002 and FR-004 authorization checks; no production identity or source mapping is verified.
  - id: rel-member-lookup-case
    from: synthetic-member
    to: claim-status-lookup-case
    cardinality: one-to-many
    from_minimum: zero
    to_minimum: zero
    join_keys:
      from_field: synthetic_member_ref
      to_field: actor_member_ref
    confidence: assumed
    basis: Proposed fixture actor reference for AC-003 and AC-004; unauthenticated cases may have no actor reference.
  - id: rel-claim-lookup-case
    from: synthetic-claim
    to: claim-status-lookup-case
    cardinality: one-to-many
    from_minimum: zero
    to_minimum: zero
    join_keys:
      from_field: synthetic_claim_ref
      to_field: requested_claim_ref
    confidence: assumed
    basis: Proposed fixture request-to-claim reference for FR-002 and AC-005; not-found and unavailable cases may have no matching claim fixture.
coverage:
  entities_catalogued: 3
  entities_access_confirmed: 0
  entities_classified: 3
  relationships_confirmed: 0
  relationships_inferred: 0
---

# Insurance Assistant Outcome Data Catalog

## Overview and engagement context

This draft catalog is for human review. It supports the hve-innovation-a workshop and the selected first-MVP job: one authenticated member's read-only claim-status lookup. It is based on the session context, lean canvas, draft BRD and PRD, existing workshop research, and MVP plan. The approved evidence boundary allows synthetic or public workshop material only. No production data, credentials, or records are included or used to derive fixture values.

Project location: the current hve-innovation-A workspace is the HVE Core workshop-artifact repository. The partner's product-code repository and any production dataset location are not identified. Deliverables are saved under the context-approved shared research root at `.copilot-tracking/research/2026-12-10/`.

The selected metric is PRD GOAL-004 / BRD BG-004 for UC04 claims status: self-service resolution at least 80%. That value remains a proposed workshop goal, not a validated release threshold or measured outcome. Its operational definition, denominator, baseline, measurement window, source, and accountable owner remain open. The companion dataset profile defines a test-fixture proposal; it cannot measure customer resolution.

The proposed tier `sandbox` and handling label `internal` were confirmed for this proposed synthetic fixture only. They are not classifications for real member or claim data. No standards mapping or DPIA determination was supplied; citation values remain null. Source access is unconfirmed and no fixture exists.

The proposed future fixture directory is `.copilot-tracking/research/2026-12-10/insurance-assistant-synthetic-fixture/`; this path is a proposal only and must not be created or populated until the dataset is approved.

## Entity summary

| Entity | Grain | Tier | Sensitivity | Access |
|---|---|---|---|---|
| Synthetic member fixture | One fictional principal reference | Sandbox, proposed | Internal, proposed | Unconfirmed |
| Synthetic claim fixture | One fictional claim and current-status snapshot | Sandbox, proposed | Internal, proposed | Unconfirmed |
| Claim-status lookup evaluation case | One fictional lookup test scenario | Sandbox, proposed | Internal, proposed | Unconfirmed |

Column-level definitions, valid ranges, units, traceability, quality rules, and proposed row mix are in `insurance-assistant-outcome-dataset-profile.md`.

## Entity relationship diagram

No diagram is included in this draft. The relationship table below is the complete text representation; all relationships are proposed fixture joins and remain `assumed`.

| Relationship | Endpoints | Cardinality | Minimums | Join keys | Confidence |
|---|---|---|---|---|---|
| rel-member-claim | Synthetic member fixture to synthetic claim fixture | one-to-many | from `one`, to `zero` | `synthetic_member_ref` to `owner_member_ref` | assumed |
| rel-member-lookup-case | Synthetic member fixture to claim-status lookup evaluation case | one-to-many | from `zero`, to `zero` | `synthetic_member_ref` to `actor_member_ref` | assumed |
| rel-claim-lookup-case | Synthetic claim fixture to claim-status lookup evaluation case | one-to-many | from `zero`, to `zero` | `synthetic_claim_ref` to `requested_claim_ref` | assumed |

Join-key names are proposed fixture fields only; they do not declare primary keys, foreign keys, uniqueness, or production API fields.

## Entity details

### Synthetic member fixture

Source is a proposed synthetic fixture, not an existing data source. Grain is one fictional principal reference. Proposed row count is six only as a workshop assumption; actual volume is unknown. The profile defines `synthetic_member_ref`. No name, email, phone, real member number, token, or other real-person identifier is proposed.

### Synthetic claim fixture

Source is a proposed synthetic fixture, not a claims API or source-of-record extract. Grain is one fictional claim with one current-status snapshot. Proposed row count is ten only as a workshop assumption. The profile defines the synthetic claim reference, synthetic owner reference, placeholder status vocabulary, timestamp, and local synthetic source reference. The source system, status semantics, freshness rule, and production citation contract are unverified.

### Claim-status lookup evaluation case

Source is a proposed synthetic test fixture, not a user-interaction or telemetry dataset. Grain is one fictional request scenario with expected access and disposition labels. The proposed default is 20 cases, configurable only after approval. Expected labels are scenario oracles, not ground truth about partner behavior or customer outcomes.

## Coverage summary

Three entities are catalogued; access is confirmed for zero; the proposed internal handling label is recorded for all three; zero relationships are confirmed or inferred; and three relationships are assumed. Row counts and period coverage are not observed because no dataset has been generated.

## Open questions and access gaps

* Product Owner and analytics/QA owner: define GOAL-004 resolution, eligible population, numerator/denominator, retry/session handling, baseline, measurement window, source, target status, and reporting owner.
* Claim-source owner: confirm source authority, allowed status vocabulary, status freshness semantics, timestamp rules, and citation/reference format.
* Identity/security owner: verify member-to-claim access rules and negative-case behavior; the proposed relationships do not establish production authorization.
* Privacy owner: review the handling label and any later real-data profile. `internal` applies only as the provisional label for the proposed synthetic workshop fixture.
* Product and data owner: confirm the project, profile, and any eventual dataset location in the partner environment before implementation; this workspace is not established as the product-code repository.
* Human reviewer: approve or revise the proposed schema, row count, class mix, status vocabulary, freshness boundary, and labels before any synthetic data is generated.

## Human review

- [ ] Reviewed by accountable product, source/system, identity/security, privacy, and analytics/QA owners.

## Disclaimer

> [!CAUTION]
> **Disclaimer:** This agent is an assistive data-science and data-engineering coaching tool only. It does not validate customer data, execute production pipelines, establish model fitness, or replace data owners, privacy and Responsible AI reviewers, engineering review, or business decision authority. Catalogs, feasibility findings, analyses, experiments, tests, and operational recommendations generated with this tool may be incomplete or inaccurate and must be independently reviewed against approved data sources, stakeholder evidence, and organizational controls before use. Outputs from this tool do not constitute data approval, feasibility sign-off, model approval, privacy or Responsible AI approval, or production readiness.
