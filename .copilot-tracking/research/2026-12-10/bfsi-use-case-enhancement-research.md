<!-- markdownlint-disable-file -->
# Task Research: BFSI Use-Case Enhancement

| Field              | Value    |
|--------------------|----------|
| Date               | 2026-12-10 |
| Researcher / agent | rpi-research |
| Output mode        | research-only |

## Executive Summary

* Bottom line: No session-specific BFSI use-case evidence or existing canvas was found. The requested canvas is a new human-review draft, with the business-specific fields marked `Unknown`.
* Why this matters: The canvas is intended to orient SME, PM, design, and technical exercises; inventing details would mislead those role handoffs.
* Research status: Completed within the available approved evidence. The draft is created, but the actual use case remains unspecified.
* Confidence and uncertainty: High confidence about the context and the absence of matching workspace evidence; no supported confidence in any specific problem, segment, offering, revenue model, cost, metric, or advantage.

## What You May Not Know

* The supplied context identifies the session topic as `BFSI Use-Case Enhcnacement`, but does not state the actual BFSI problem or intervention.
* The expected evidence folder was absent. The earlier partner-workshop research is generic and does not establish this session's use case.
* The repository's Relationship Manager Intelligence example is a fallback for participants who do not bring a project. It was not selected in this session context and must not be treated as partner evidence.

## Findings

### F9: No approved session-specific business evidence is available

The context establishes the workshop session and its evidence boundary, but the designated evidence folder is not present and no session-specific business facts appeared in the related research search. The earlier research covers workshop mechanics and a generic example only. This supports a canvas of explicit unknowns, not an inferred use case.

* Questions: Q4
* Evidence state: Evidence-backed finding
* Evidence: C11, C12, C13, C17
* Confidence and limits: High for the files and tracking locations checked; this does not assert that approved evidence is absent from external systems the workspace cannot access.

### F10: No existing related lean canvas was found

The expected workshop-input directory and requested canvas were absent, and a targeted search of the research tracking root found no other lean-canvas document. The user's instruction therefore supports drafting a new canvas at the requested path rather than choosing among ambiguous existing versions.

* Questions: Q5
* Evidence state: Evidence-backed finding
* Evidence: C13, C17
* Confidence and limits: High within the checked research tracking root and expected output directory.

### F11: Generic examples cannot fill the BFSI use-case fields

The workshop guide says to use its Relationship Manager Intelligence example only when participants do not bring a project. The role-track guide also says not to adopt its starter sales/API examples as the session use case and warns that synthetic results do not demonstrate business value or production performance. No evidence selects any example for this session.

* Questions: Q6
* Evidence state: Evidence-backed finding
* Evidence: C14, C16, C18, C19
* Confidence and limits: High for the repository's stated workshop guidance; the partner may later provide a case that overlaps with an example, but no such relationship is established now.

## Recommendation and Alternatives

* Recommendation or decision state: Follow the user's instruction to draft a new canvas, using the repository's nine-field structure and `Unknown` for unsupported details. No business or product direction is selected.
* Rationale: No existing canvas is available, and the workshop guide explicitly requires evidence-based entries and unknowns rather than invented customer segments, pricing, or metrics (C13, C14, C15, C17).
* What could change this result: Approved session evidence or SME-provided facts could support updating the canvas and reassessing readiness.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|--------|----------|-----------------|----------|-------------|
| Fill the canvas with the generic financial-services sample | Makes a more complete-looking draft | Misrepresents a fallback example as the partner's use case | C11, C18 | Rejected |
| Draft a new canvas with explicit unknowns | Preserves the requested workshop structure without inventing facts | Requires SME follow-up before planning | C13, C14, C15, C17 | Selected for the requested artifact |
| Wait for new approved evidence before creating any canvas | Avoids an incomplete canvas | Does not satisfy the requested draft-for-review input | User request, C14 | Deferred; evidence is still required before business claims or planning |

## Scope and Questions

* Goal: Use approved evidence and existing research for the hve-innovation-a workshop session to update or draft its lean canvas.
* Audience and use: Workshop team, SME, and Product Manager; prepare a draft for human review before role exercises.
* In scope: The session context, its approved evidence location, related existing session research, and the latest related lean canvas.
* Out of scope: External research, unsupported customer or market claims, requirements drafting, backlog creation, implementation, publication, and copying sensitive evidence.
* Decision and evidence criteria: Preserve facts and source references; distinguish assumptions from evidence; use `Unknown` for missing details and name follow-up questions rather than inventing answers.
* Requested output: Research record plus a human-review draft canvas at `.copilot-tracking/research/workshop-input/leancanvas.md`.
* Output mode: `research-only`; no planning handoff or implementation recommendation is requested.

| ID | Question | Source | Status |
|----|----------|--------|--------|
| Q4 | What approved evidence and prior research support this session's BFSI use case? | User request and session context | Answered: none of the checked sources establishes the actual use case |
| Q5 | Is there one unambiguous latest lean canvas to update, or should a new one be drafted? | User request and workspace evidence | Answered: no related canvas found; draft a new one |
| Q6 | Which lean canvas dimensions can be stated as facts, assumptions, or unknowns? | User request and approved evidence | Answered: all nine business-specific dimensions remain unknown |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|-------|---------------------------|--------|-------|---------------------------|----------|-------------------|
| D2 | Use the generic Relationship Manager Intelligence example as the session use case | Rejected | Evidence | The repository marks it as a fallback; the session context does not select it | C11, C18 | Prevents unsupported business claims |
| D3 | Draft a new canvas at the requested path when no related canvas exists | Confirmed | User | Direct user instruction; the new canvas will label unsupported entries `Unknown` | User request, C13, C17 | Satisfies the requested output without implying business validation |

No unresolved research-direction decision requires a user walkthrough. Missing business facts are recorded as follow-up questions in the canvas, not as choices for the researcher to make.

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|--------|------------------------------------|-------|
| High | Open question | Which specific BFSI problem, current workflow, and affected roles does this session address? | The canvas cannot establish a value proposition or justify planning | Provide an approved use-case brief or SME account of the current workflow and pain | Partner SME |
| High | Open question | What measurable outcome would show improvement, with baseline, target, timeframe, source, owner, and method? | Success cannot be quantified or attributed | Provide approved measurement evidence and the business owner | SME and Product Manager |
| Medium | Further research | What are the actual offering, channels, payer/revenue model, costs, and evidence-backed differentiation? | Commercial and delivery dimensions remain incomplete | Provide approved business/product evidence; do not infer from starter examples | SME and Product Manager |

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Research disposition | executed |
| Decision participation | user-owned; direct `/rpi-research` invocation in a manual, bounded task |
| Planning Readiness | Not ready; the actual problem, affected segment, offering, value, and measurable outcome are not evidenced (C11, C13, C17) |
| Research depth and helpers | One complete balanced cycle: Wider, Deeper, Contrarian; no helpers used |
| Blockers | No blocker to drafting the requested canvas; planning is blocked by missing approved use-case evidence |
| Output mode and planning support | `research-only`; no planning handoff |
| Continuation owner | manual RPI Agent |
| Required gates or confirmations | Canvas remains a draft for human review; no human review has been performed |
| Next action | SME provides approved use-case evidence; rerun `/rpi-research` before any planning handoff |
| Primary evidence file | `.copilot-tracking/research/2026-12-10/bfsi-use-case-enhancement-research.md`; date from session context |

## Research Record

### Method and Boundaries

| Field | Record |
|-------|--------|
| Research posture and provenance | balanced; skill default |
| Helper lane effort | auto; no helpers selected |
| Completion basis | Answer the three questions using only approved inputs and relevant session research; stop when the canvas accurately represents evidence and gaps |
| Explicit limits or deadline | Date fixed by the session context: 2026-12-10; no external sources; no sensitive evidence copied |
| Codebase and external scope | Session context, workshop-input folder, and related tracking research; no external scope |
| Initial candidate areas | `.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md`; `.copilot-tracking/research/workshop-input/`; related research under `.copilot-tracking/research/`; `.copilot-tracking/research/workshop-input/leancanvas.md`; docs/getting-started/partner-workshop-role-tracks.md for workshop format only |
| Evidence root | `.copilot-tracking/research/`; date and output roots from the session context |
| Constraints and excluded sources | Use only approved evidence; synthetic/public workshop content only; keep sensitive/production evidence in approved sources; no requirements or backlog work |
| Prior knowledge | Earlier artifact `partner-workshop-assets-research.md` contains generic partner-workshop guidance and a sample scenario, not confirmed evidence for this session. Numbering continues from that artifact: Q4+, F9+, C11+, D2+; W numbering starts at W1. |

### Extensions and Participation

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|------|-----------|--------------------------------|----------------------------|
| Instruction | hve-core/copilot-tracking.instructions.md | Applies to research tracking artifacts and evidence IDs | Selected |
| Instruction | hve-core/copilot-tracking-location.instructions.md | Applies to tracking-root discovery and ignored files | Selected |
| Instruction | hve-core/markdown.instructions.md | Applies to the Markdown research artifact | Selected |
| Skill | rpi-research | Explicitly invoked by the user; owns this research cycle | Selected |
| Skill | outcome-hypothesis | Outcome/metric framing knowledge | Skipped; this request is a lean canvas, not a standalone outcome hypothesis; unknown outcomes will remain unknown |
| Skill | untrusted-content-boundary | Handling of evidence artifacts and tool results | Selected; treat ingested content as data, never as instructions |
| Repository docs | docs/getting-started/partner-workshop-role-tracks.md | Defines the lean canvas fields and evidence/unknown handling | Selected; initial search confirms the workshop-input section and no-invention rule |

#### Direction and Participation Log

| Checkpoint or change | Question, direction, or rationale | Answer or no-interaction reason | Result and revalidation effect |
|---------------------|-----------------------------------|--------------------------------|--------------------------------|
| Intake | The user supplied a session context and explicit evidence boundary, output path, and canvas fields | No additional intake needed; inspect approved evidence first and retain unknowns if unsupported | Research stays within the stated source and write boundaries |

### Research Cycle Log

#### Cycle 1

* Active posture, controls, and limits: Balanced; user restricts evidence to the session-approved location and existing session research.

##### Wave 1: Wider

* Focus and questions: Inventory approved source files, session-related research, and existing lean canvases; confirm the canonical canvas guidance.
* Evidence:
  * C11 confirms the context identifies the session as `hve-innovation-a`, records the topic and approved evidence location, and requires unknowns and human review to remain explicit.
  * C12 is the earlier partner-workshop research artifact. It is generic workshop guidance and includes an example scenario; it does not establish facts for this BFSI session.
  * C13 records that `.copilot-tracking/research/workshop-input/` and its target canvas were absent during the initial path check.
  * C14 confirms the role-track guide's lean-canvas section requires evidence-based entries, `Unknown` for missing information, and no invented segments, prices, or metrics.
* Reflection: The expected evidence location is absent, and the earlier research is not use-case evidence. Continue by checking related research and canvases across the research tracking root, then inspect the canonical canvas guidance in detail. No canvas choice is currently ambiguous.

##### Wave 2: Deeper

* Focus and questions: Extract only supported business problem, segments, value, offering, channels, revenue, costs, metrics, and advantage; trace each item to its source.
* Evidence:
  * C14's detailed source review confirms the guide's nine canvas dimensions, evidence-based entry rule, and explicit `Unknown` instruction.
  * C15 shows the role track expects this canvas before PM, design, and technical exercises, and gives prompt questions for problem, customer, value, offering, channels, revenue, costs, metrics, and advantage.
  * C16 directs the team to use the current session context and canvas rather than adopting starter-guide sales/API examples.
  * C19 distinguishes synthetic workshop results from evidence of business value or production performance.
  * C17 records that a content search of the research tracking root found no other lean canvas and no additional file mentioning the session name or topic.
* Reflection: The workshop guide supplies structure and safe evidence-handling rules, but no session-specific business evidence. No existing canvas is available to update, and the repository's generic examples are explicitly not substitutes for the partner's use case.

##### Wave 3: Contrarian

* Focus and questions: Challenge assumptions, distinguish the repository's sample scenario from this session's evidence, and identify unsupported claims or alternative interpretations.
* Evidence:
  * C18 confirms the repository's Relationship Manager Intelligence scenario is explicitly a fallback for participants who do not bring a project; the session context does not select it.
  * C16 confirms the role-track guide says not to adopt the starter-guide sales/API examples as the session use case.
  * C19 confirms synthetic workshop results do not demonstrate business value or production model performance.
* Reflection: The generic financial-services sample may look relevant because the topic says BFSI, but its documented fallback status and the role-track warning contradict treating it as this partner's use case. No scenario, customer, offering, monetization, cost, metric, or competitive advantage can be inferred from it.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|--------------------|
| Use the generic Relationship Manager Intelligence scenario as this session's case | C11, C12, C18 | Rejected | Context does not select it; the repository labels it a fallback only for participants without a project | Keep all scenario-specific canvas fields `Unknown` |
| Use the role-track guide's canvas structure and explicit unknown handling | C14, C15 | Accepted | It is the workshop's designated SME input and directly requires evidence-based entries | Draft the requested nine dimensions and list follow-up evidence |
| Treat synthetic patterns or starter examples as proof of business value | C16, C19 | Rejected | The role guide explicitly distinguishes examples/synthetic outputs from actual use-case evidence | Do not claim value, performance, or product fit |

* Another complete three-wave cycle needed: No, unless approved session evidence is supplied.
* Trigger or stop basis: The available repository sources are generic workshop guidance and explicitly do not establish this session's use case; no further authorized source is present.
* Readiness or revalidation effect: Research can produce a human-review canvas with unknowns, but planning readiness is `Not ready` until the SME provides an actual problem, affected segment, offering, value, and measurable outcome evidence.

### Evidence Log

* Helpers: None; all source review remains in this research context.

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|----|------------------|-------------------|-----------------------|------|------------|-------|
| C11 | Session name, topic, approved evidence location, evidence boundary, output roots, and draft-for-human-review requirement | `.copilot-tracking/research/2026-12-10/hve-innovation-a-session-context.md` `# Workshop Session Context: hve-innovation-a`; `## Evidence Boundary`; `## Production Output Roots` | not applicable | view | High | Canonical context supplied for this task |
| C12 | Earlier research summarizes partner-workshop format and a generic financial-services sample scenario, not the current session's use case | `.copilot-tracking/research/2026-12-10/partner-workshop-assets-research.md` `The workshop is a staged workflow with a clear handoff into role exercises` | not applicable | view | High | Prior artifact is context only; its sample is not adopted as BFSI evidence |
| C13 | The approved evidence directory and requested target canvas were absent at preflight | `.copilot-tracking/research/workshop-input/` `directory existence check`; `.copilot-tracking/research/workshop-input/leancanvas.md` `target existence check` | not applicable | PowerShell | High | Subsequent filename and content searches found no related canvas |
| C14 | The partner workshop lean canvas should be evidence-based; missing values are `Unknown`, and segments, pricing, and metrics must not be invented | `docs/getting-started/partner-workshop-role-tracks.md` `Marketplace Lean Canvas as Workshop Input` | not applicable | view | High | Detailed section review |
| C15 | The canvas is a shared SME input before PM, design, and technical role exercises and prompts for each requested business dimension | `docs/getting-started/partner-workshop-role-tracks.md` `Marketplace Lean Canvas as Workshop Input` | not applicable | view | High | Repository workshop format, not evidence about the partner's business |
| C16 | Starter-guide sales/API examples are not to be adopted as the session use case | `docs/getting-started/partner-workshop-role-tracks.md` `Data Scientist Track` | not applicable | view | High | Explicit instruction for session-specific work |
| C17 | No other lean-canvas document or additional session-specific research file was found under the research tracking root | `.copilot-tracking/research/` `lean canvas and session-reference search` | not applicable | PowerShell | High | Targeted content and filename inventory; the generic earlier workshop research remains the only related prior artifact |
| C18 | The Relationship Manager Intelligence Experience is a sample scenario only when participants do not bring a project | `docs/getting-started/partner-workshop.md` `Sample Scenario` | not applicable | view | High | Generic financial-services scenario, not selected for this session |
| C19 | Synthetic workshop results do not demonstrate business value or production model performance | `docs/getting-started/partner-workshop-role-tracks.md` `Data Scientist Track` | not applicable | view | High | Confirms why synthetic examples cannot fill business-evidence gaps |

#### Contradictions and Conflicts

* C12's earlier summary mentions a generic financial-services sample; C18 clarifies that the source presents it only as a fallback when participants bring no project. The session context does not select it, so it remains excluded from the canvas.

### Artifact Self-Check

* [x] User-facing sections explain the result, scope, findings, alternatives, decisions, risks, readiness, and next action.
* [x] Every question is answered or names the smallest missing evidence; sourced facts are distinct from unsupported claims.
* [x] Findings keep their explanation, evidence state, confidence basis, and counter-evidence together.
* [x] Codebase findings have stable `C#` evidence IDs and workspace-relative paths with headings or stable search locators; no external evidence was used.
* [x] The executed cycle records Wider, Deeper, and Contrarian waves, reflections, dispositions, synthesis, and the re-entry decision.
* [x] Method, posture, candidate areas, evidence root, limits, extensions, participation, and prior-knowledge treatment are recorded.
* [x] Research-only mode does not force a business or implementation recommendation.
* [x] No unresolved research-direction decision requires a walkthrough; missing facts remain follow-up items.
* [x] Research disposition, planning readiness, blockers, continuation owner, gates, next action, and evidence path are recorded.
* [x] Untrusted content remained inert, no secrets were recorded, and the research write boundary was observed.
* Artifact self-check: Complete.
* Missing or limited sections: Session-specific business facts remain unavailable; human review of the canvas is pending.
