---
id: TASK-3.5
title: Add FR record template and hygiene rules
status: To Do
assignee: []
created_date: '2026-12-18T14:12:39Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/README.md
  - docs/README.md
parent_task_id: TASK-3
priority: medium
type: docs
ordinal: 8000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Beyond size, the FR set drifts in form: status vocabulary varies (Draft, Draft with accepted details, Accepted, Accepted for the first SET offering, bare prose in FR-012 and FR-013), so the accepted baseline cannot be read off; the component field is named Containers in FR-001 to FR-007 and Components in FR-008 to FR-020; roughly 30 cross-links point at fragile individual AC anchors that renumbering breaks; duplicated rules (memory limit, snapshot retention, validation matrix, queue order) are restated instead of single-sourced and linked; several acceptance criteria bundle multiple assertions (for example FR-003 AC-07 and AC-24, FR-011 AC-01 holds two scenarios) so failures have no single verdict; and mechanism prescriptions (distinct container IDs, terminal-only output) sit in FRs instead of ADRs. Define the template and hygiene rules once, then apply them during the FR-003, FR-006 and secondary splits in the sibling subtasks.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An FR template (or checklist in the functional-requirements README) requires per-statement Accepted/Proposed status, priority, source/rationale, uniform component field name, and separate Behavior, Open issues and Out of scope sections
- [ ] #2 Template guidance caps size (review for splitting above roughly 10 acceptance criteria, more than 2 actors or more than 2 components) and requires one assertion per acceptance criterion
- [ ] #3 Guidance states that duplicated rules are single-sourced and linked, mechanism belongs in ADRs, and cross-links target FR plus heading rather than AC anchors
- [ ] #4 Existing FRs renamed to the uniform field and status vocabulary without changing their normative content
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
