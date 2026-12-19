---
id: TASK-3.12
title: FR-021 — Separate publication recovery from VM scheduling
status: To Do
assignee: []
created_date: '2026-12-19T21:35:28Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-021.md
parent_task_id: TASK-3
priority: medium
type: docs
ordinal: 27400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A disconnected publisher or failed validation changes publication outcomes independently of shared queue ordering.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 FR-021 remains the single owner of VM concurrency, queue order and retry priority (01–08), including ordering across restarts.
- [ ] #2 A separate requirement covers publication disconnection, restart and worker or container failure (09–11) and links to FR-027 for validation rules.
- [ ] #3 All original FR-021 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
