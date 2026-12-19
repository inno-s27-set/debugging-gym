---
id: TASK-3.8
title: FR-030 — Separate submission recovery from attempt tracking
status: To Do
assignee: []
created_date: '2026-12-19T21:35:28Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-030.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 23400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A known attempt ID and an unconfirmed request require different recovery actions. Account and group changes can interrupt either.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 FR-030 owns uncertain acceptance and reconnection (03–06, 08–09). Separate records cover known attempts (01–02, 07) and overlapping requests (10–12).
- [ ] #2 Tracking suspension and resumption (13–18) have a distinct owner linked to account and membership rules in FR-043 and FR-031.
- [ ] #3 All original FR-030 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
