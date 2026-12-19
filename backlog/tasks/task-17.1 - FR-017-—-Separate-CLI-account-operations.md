---
id: TASK-17.1
title: FR-017 — Separate CLI account operations
status: To Do
assignee: []
created_date: '2026-12-19T21:49:48Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-017.md
  - docs/functional-requirements/README.md
parent_task_id: TASK-17
priority: high
type: docs
ordinal: 37400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Operators can provision instructors, reset passwords or change account availability independently.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Instructor creation, password reset and deactivation/reactivation have distinct owners.
- [ ] #2 Password reset covers credential replacement without email and session invalidation across clients.
- [ ] #3 Deactivation and reactivation preserve historical access, membership exceptions and revoked-session behavior. Group removal alone remains covered by FR-053.
- [ ] #4 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
