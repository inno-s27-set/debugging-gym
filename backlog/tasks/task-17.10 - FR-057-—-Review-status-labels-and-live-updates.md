---
id: TASK-17.10
title: FR-057 — Review status labels and live updates
status: To Do
assignee: []
created_date: '2026-12-19T21:49:51Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-057.md
  - docs/functional-requirements/README.md
parent_task_id: TASK-17
priority: low
type: docs
ordinal: 46400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CSV exports need the same labels as interactive clients but have no live view.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Distinguish the shared status contract from automatic refresh and clarify the boundary with FR-048.
- [ ] #2 Preserve all eight labels, pending counts, authorized viewers and refresh until a final result.
- [ ] #3 Document the decision in Source and rationale using the FR hygiene rules. Split only where independent behavior warrants it.
- [ ] #4 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
