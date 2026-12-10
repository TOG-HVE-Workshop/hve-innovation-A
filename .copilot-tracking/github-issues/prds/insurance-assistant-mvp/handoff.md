<!-- markdownlint-disable-file -->
<!-- markdown-table-prettify-ignore-start -->
# Handoff - Insurance Assistant MVP

* **Platform**: GitHub
* **Repository**: `TOG-HVE-Workshop/hve-innovation-A`
* **Autonomy**: partial
* **Status**: Reviewable draft; blocked on unavailable GitHub create/link tools, sub-issue capability confirmation, and human review

## Scope

Proposed work-item plan for the user-selected authenticated, read-only claim-status lookup MVP. The parent and child relationships remain a candidate hierarchy until read-only discovery validates sub-issue capability. Feature/Task types are validated; no labels, milestone, assignee, parent field, or custom field is included in create payloads.

The target mobile-app repository and non-production environment are not this confirmed planning repository and have not been identified or authorized. The source/API authority, member access contract, user-need evidence, and human escalation route are also unresolved gates. Do not begin P08 implementation or make release/pilot claims until these gates are satisfied.

## Planned Operations

Create order is parent first, then children. No tracker operation has been run.

### Create

* [ ] IS001 - Create - `{{TEMP-1}}` - Feature parent - `feat: plan authenticated read-only claim-status MVP`
* [ ] IS002 - Create - `{{TEMP-2}}` - Task - `feat: validate claim-status need and source access contract`
* [ ] IS003 - Create - `{{TEMP-3}}` - Task - `feat: enforce backend identity and claim authorization`
* [ ] IS004 - Create - `{{TEMP-4}}` - Task - `feat: integrate one confirmed read-only claim lookup`
* [ ] IS005 - Create - `{{TEMP-5}}` - Task - `feat: deliver cited bilingual claim status and recovery`
* [ ] IS006 - Create - `{{TEMP-6}}` - Task - `test: validate claim-status MVP and pilot evidence gates`
* [ ] IS007 - Create - `{{TEMP-7}}` - Task - `docs: assess Marketplace and Agent Store readiness provisionally`

Create payloads include only repository scope, title, body, and the discovered `Feature`/`Task` type. Labels, milestone, assignees, priority/status fields, and parent fields are omitted.

### Link

* No Link operations are executable at this time. The six proposed child-to-parent relationships are all `needs_review` because sub-issue support has not been confirmed by read-only discovery. If capability is validated, a separate reviewed handoff update must add Link operations after all relevant Create operations; otherwise flatten the plan and obtain human direction.

## Required Gates Before Execution

1. Human reviewer reviews the plan and decides whether to approve the proposed issue contents and scope.
2. Confirm by read-only discovery that GitHub sub-issue hierarchy is supported for this repository/organization. If not confirmed, do not assume it; flatten or revise the hierarchy with human input.
3. Keep all P07 evidence gates before P08: validate the member need, authoritative claim source/result contract, access rules, and explicit confirmation behavior.
4. Product Owner must identify and authorize the target mobile-app repository and non-production environment before implementation work.
5. Do not expose protected information without backend authorization; decline/cancellation must cause no external read. Keep all external write actions out of this MVP.
6. Use only synthetic or approved non-production evidence. Do not copy sensitive, confidential, regulated, or production evidence into issues or workshop artifacts.
7. Keep the UC04 80% goal as workshop-only unless its complete metric contract is approved. Do not transfer the UC01 five-second goal.
8. Keep Marketplace/Agent Store readiness provisional. No route eligibility, account/tenant feasibility, publication, or production readiness is asserted.
9. Run execution in a context that exposes both GitHub issue-create and sub-issue-link tools. Neither is available to the current executor.

## Planning Files

* `issue-analysis.md`
* `issues-plan.md`
* `planning-log.md`

## Human Review

This is the execution gate. No tracker mutation has occurred. A separate execution pass must not proceed until human review is completed and the hierarchy capability blocker is resolved.

> **Note** — The author created this content with assistance from AI. All outputs should be reviewed and validated by a qualified human reviewer before use.

> - [ ] Reviewed and validated by a qualified human reviewer

<!-- markdown-table-prettify-ignore-end -->
