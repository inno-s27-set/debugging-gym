---
id: TASK-3.9
title: FR-043 — Separate working-copy ownership from account-switch behavior
status: To Do
assignee: []
created_date: '2026-12-19T21:35:28Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-043.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 24400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Changing account affects both future commands and operations already underway. Adding each prompt to the ownership requirement obscures that distinction.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 FR-043 owns copy identity, preservation and selection (01–04). A separate requirement owns command restrictions (05–06, 09).
- [ ] #2 A separate requirement covers active runs, previews, pending saves, submissions and retries (07–08, 10–12) without duplicating submission tracking rules.
- [ ] #3 All original FR-043 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
