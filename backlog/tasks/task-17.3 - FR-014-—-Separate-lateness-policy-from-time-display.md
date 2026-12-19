---
id: TASK-17.3
title: FR-014 — Separate lateness policy from time display
status: To Do
assignee: []
created_date: '2026-12-19T21:49:49Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-014.md
  - docs/functional-requirements/README.md
parent_task_id: TASK-17
priority: high
type: docs
ordinal: 39400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need accurate acceptance timestamps even when no deadline exists.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Server policy covers optional deadlines, equality, late acceptance and independent classification per attempt.
- [ ] #2 Acceptance time display covers seconds and applicable offsets in both clients without requiring a deadline.
- [ ] #3 Browser deadline display has a clear owner and sidebar display links to FR-047. Deadline entry stays with the assignment form workflow.
- [ ] #4 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
