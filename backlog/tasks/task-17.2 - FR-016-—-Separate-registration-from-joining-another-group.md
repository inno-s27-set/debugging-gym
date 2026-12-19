---
id: TASK-17.2
title: FR-016 — Separate registration from joining another group
status: To Do
assignee: []
created_date: '2026-12-19T21:49:49Z'
labels:
  - docs
dependencies:
  - TASK-17.1
references:
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/README.md
parent_task_id: TASK-17
priority: high
type: docs
ordinal: 38400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
An existing learner can enroll without registering again. AC-03 duplicates the operator password reset scenario.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Registration covers initial enrollment, unique usernames and sign-in without email.
- [ ] #2 Additional enrollment covers immediate access and unchanged memberships on invalid codes, with links to FR-031 and FR-053.
- [ ] #3 AC-03 is covered by the password reset owner from TASK-17.1 and linked from registration.
- [ ] #4 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
