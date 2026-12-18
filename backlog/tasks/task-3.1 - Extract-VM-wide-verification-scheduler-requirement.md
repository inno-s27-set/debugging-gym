---
id: TASK-3.1
title: Extract VM-wide verification scheduler requirement
status: To Do
assignee: []
created_date: '2026-12-18T14:12:09Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-006.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 4000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Queue order is currently specified twice and circularly: FR-003 AC-33 to AC-35 define ordering against publication validation in FR-006, while FR-006 AC-17 to AC-21 define the same ordering against submission checks and retries in FR-003. Extract one shared scheduler requirement (next FR ID) covering single-flight execution on one VM, FIFO arrival order for initial checks, atomic reservation of all four publication validation runs, persistence of queued work and position across VM restart, and retry priority. FR-003 and FR-006 then link to it. Do this first because the FR-003 and FR-006 splits depend on it.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 New scheduler FR states single-flight, FIFO, publication reservation, restart persistence and retry priority in one place
- [ ] #2 FR-003 and FR-006 contain no restated queue rules, only links to the scheduler FR
- [ ] #3 Scheduler FR acceptance criteria preserve the ordering outcomes of FR-003 AC-34, AC-35 and FR-006 AC-17 to AC-21 without weakening them
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
