<!-- markdownlint-disable-file -->
# Insurance Assistant MVP: Preliminary Security and Deployment Review

* Date: 2026-12-10
* Status: Draft for qualified human review; Security Planner scoping remains open.
* Reviewed scope: The proposed authenticated, read-only claim-status flow in the existing mobile app.
* Inputs: .copilot-tracking/details/2026-12-10/insurance-assistant-mvp-architecture-design-plan.md and .copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md.
* Evidence boundary: Approved workshop inputs and synthetic or public evidence only. Do not copy member records, secrets, or production evidence into workshop artifacts.

This is a design-level review of potential risks and open design decisions. No running service, deployed configuration, product source, threat likelihood, control effectiveness, or compliance status was verified. The prototype was not assessed as evidence of production behavior. It is not a completed STRIDE model or approval to implement, deploy, publish, or create backlog items.

## Context and Existing Gates

The proposed job is one authenticated member's claim-status read, with explicit confirmation before an external source request, backend authorization, a source-supported response, and an approved human-support route. Entra is a proposed identity direction; the tenant, flow, source API, deployment topology, and member-to-claim rules are not established. The RAI draft separately reports possible automated eligibility decisions; those and all external writes are outside this MVP and need separate product and RAI reconciliation.

P08 remains blocked until P07 establishes approved need, source/access/confirmation contracts, and Product Owner authorization of the product repository and non-production environment. The P10 verification and separate human pilot approval remain mandatory. P11 follows the implementation plan's P07 and P10 dependencies and is route assessment only.

## Phase-Linked Findings and Follow-Up

The phase IDs and task IDs below refer to .copilot-tracking/plans/2026-12-10/insurance-assistant-mvp-plan.md. Owners are proposed roles, not named or confirmed individuals.

### P07: Source, Access, and Need

* Risk: An unverified source, ambiguous member-to-claim rule, or unclear ownership could expose another member's information or produce an inaccurate result. P07-T01 and P07-T02 should establish the authoritative source and owner, permitted result fields, source freshness and citation contract, authorization matrix, denial behavior, and identity/session failure states. Confirm what access-validation calls are allowed without fetching protected claim data.
* Deployment: Identify the authorized application repository, non-production environment, tenant, regions, system boundaries, and source connectivity owners. Security and privacy owners classify the data and approve processing, retention, access, and residency constraints before technology selection. Unknowns are not implicit approvals.
* Confirmation: P07-T02 should define a clear, one-claim confirmation bound to the authenticated user and request, expiry/cancellation behavior, and a fresh authorization check if the request or identity context changes. Do not treat the initial question or a model response as confirmation.
* Follow-up and evidence: Product, source, identity, security, and privacy owners provide approved contracts and synthetic examples for allowed, denied, expired, and unverifiable cases. Product and customer representatives validate the need under P07-T03. If these or the repository/environment authorizations are absent, do not start P08.

### P08: Identity and Read-Only Integration

* Risk: Token misuse, cross-member requests, or a stale/replayed confirmation could cause unauthorized disclosure. P08-T01 should validate the supported Entra identity flow and applicable token properties, establish backend member-to-claim authorization, and fail closed for absent, expired, invalid, or unverifiable identity. P08-T02 must require the approved, request-bound confirmation and recheck authorization immediately before the protected lookup.
* Deployment: Identity, API and platform owners should choose the supported trust and network boundaries after tenant and source-owner approval; protect credentials with an approved managed identity or secret-management approach where supported, limit privileges and connectivity, and isolate non-production identities and data. A proposed Azure service or SAP integration is not a verified control.
* Risk: Overbroad source credentials, adapter routes, or operational access could permit unauthorized reads or writes even if the UI is read-only. Source and engineering owners should expose only the approved read contract and fields, restrict service and administrator access, and prevent or deny write paths independently of chat instructions.
* Follow-up and evidence: Use synthetic identities and claim records to verify negative and cross-member cases, altered request parameters, confirmation replay or cancellation, and source-call boundaries. No protected source request should occur for a denied or unverifiable request; no external lookup should occur before confirmation. Define credential rotation, source outage handling, and safe rollback with operations.

### P09: Grounded Output and Safe Recovery

* Risk: A poisoned document, malicious retrieved instruction, overbroad index, or unsupported generated statement could expose data or mislead a member. P09-T01 should treat retrieved material as untrusted data, authorize and filter sources before retrieval, separate approved claim-result evidence from explanatory knowledge, and validate both citations and the statements they support.
* Deployment: Content and AI owners must approve source ingestion, access propagation, deletion and refresh behavior, model/provider data handling, region, retention, and outbound network paths for any optional retrieval or model service. Do not assume Foundry IQ or any other candidate propagates the actual member permissions without verified source-specific evidence.
* Risk: Errors, source conflicts, or human handoff may leak protected context or falsely imply success. P09-T02 should define safe uncertainty and denial messages, an approved support path, and the minimum information that may be shared with a human, subject to owner-approved disclosure and consent rules.
* Follow-up and evidence: Content, security, privacy, language, and support owners review synthetic stale, missing, conflicting, injected-content, and cross-member retrieval cases in English and Filipino. Verify that every supported status is grounded and that unverifiable results are not represented as confirmed.

### P10: Verification and Pilot

* Risk: Successful demonstrations may conceal authorization bypasses, leaked data in logs, untested failure modes, or an unsupported pilot-readiness claim. P10-T01 should execute independent negative cases for expired or wrong-user tokens, tampered claim selection, confirmation bypass/replay/cancellation, source outages and staleness, retrieval permission isolation, prompt-injection attempts, citation support, and no-write behavior.
* Deployment: Security, privacy, operations and source owners should approve audit purpose, minimum event content, access, retention, redaction, alert handling, and incident ownership before testing. Emit security events according to the approved audit policy; map event severities to the telemetry-foundations log vocabulary when the formal threat model is developed. Use its client and server spans for service boundaries and a histogram in seconds for any approved duration measurement. Apply its PII denylist, drop tokens and passwords, and exclude raw claims and chat transcripts unless an owner-approved redaction strategy permits specific data. Test alert routing, operational recovery, and rollback in the authorized non-production environment.
* Follow-up and evidence: QA and engineering record actual test commands and results in the implementation changes record without copying sensitive evidence. Qualified security, privacy, RAI, accessibility, and product reviewers review the evidence. P10-T02 requires an owner-approved measurement protocol and separate pilot authorization; a workshop metric is not a measured result or release approval.

### P11: Marketplace and Agent Store Assessment

* Risk: A future cross-tenant agent or Marketplace package might assume that installation, consent, or a subscription grants claim access, or might leak private endpoints and permissions. P11-T01 should evaluate only an owner-approved companion and exact offer/package, supported authentication surface, backend authorization and tenant mapping, permissions, data flows, package dependencies, privacy disclosures, and support/offboarding responsibilities.
* Deployment: P11-T02 assigns authorized publisher and tenant administrators to verify current program enrollment, package and channel support, licensing, tenant policy, consent, and identity capability without recording credentials or sensitive account details. Backend enforcement of both entitlement and member authorization remains necessary if a paid route is later chosen.
* Follow-up and evidence: Product, publisher, tenant, security, and privacy owners document route-specific unknowns, required reviews, and safe lifecycle/rollback tests. No account configuration, package creation, submission, or publication is authorized by this phase.

## Cross-Cutting Deployment Follow-Up

* Platform and security owners should define environment separation, least-privilege administrative access, build and dependency integrity, deployment approvals, secrets lifecycle, configuration change review, and incident response. These are proposed checks, not verified controls.
* Operations should define capacity, service dependencies, timeout and retry behavior, abuse protections, recovery objectives, ownership, monitoring, and restore/rollback tests using evidence from the selected design. No target, service level, or cost is yet approved.
* Security and RAI owners should use the existing RAI draft for a dedicated review of the proposed AI/RAG components and reconcile its broader eligibility scope. No assessment is presumed complete or effective.

## Security Planner Status

* Current phase: 1, scoping. The Phase 1 hard confirmation gate remains unconfirmed; no bucket analysis, standards mapping, formal threat model, risk rating, backlog handoff, or release approval is claimed.
* The canonical security-state schema at scripts/linting/schemas/security-state.schema.json was unavailable in this workspace. The session state uses the identity instruction's inline defaults, but schema conformance could not be verified and must be checked when the canonical schema is available.
* The existing RAI draft is available; its qualified review remains pending. AI detection and any Security Planner handoff decisions will be finalized during scoping.

## Human Review

- [x] Reviewed by qualified security and privacy reviewers and the accountable product, source, identity, platform, operations, and RAI owners.
