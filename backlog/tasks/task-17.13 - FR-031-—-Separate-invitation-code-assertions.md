---
id: TASK-17.13
title: FR-031 — Separate invitation code assertions
status: To Do
assignee: []
created_date: '2026-12-19T21:49:52Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-031.md
  - docs/functional-requirements/README.md
parent_task_id: TASK-17
priority: low
type: docs
ordinal: 49400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
AC-01 combines several verdicts, so a single failure obscures which guarantee broke.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Replacement and disabling have distinct criteria for enrollment by code.
- [ ] #2 Existing member access is checked independently for both actions within FR-031.
- [ ] #3 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
