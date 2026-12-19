---
id: TASK-17.4
title: FR-019 — Separate deadline entry from assignment creation
status: To Do
assignee: []
created_date: '2026-12-19T21:49:49Z'
labels:
  - docs
dependencies:
  - TASK-17.3
references:
  - docs/functional-requirements/fr/FR-019.md
  - docs/functional-requirements/README.md
parent_task_id: TASK-17
priority: high
type: docs
ordinal: 40400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Choosing a valid local time has its own validation rules before an instructor can save an assignment.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Assignment creation preserves single-group authorization, revision selection and distinct assignment histories and exports.
- [ ] #2 AC-06 through AC-08 cover offset preview, skipped times and explicit selection between repeated times in a dedicated deadline entry requirement.
- [ ] #3 Optional deadlines and subsequent display and classification link to the owners established by TASK-17.3.
- [ ] #4 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
