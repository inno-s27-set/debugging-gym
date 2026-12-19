---
id: TASK-3.18
title: FR-018 — Separate browser pairing from extension session management
status: To Do
assignee: []
created_date: '2026-12-19T21:35:30Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-018.md
parent_task_id: TASK-3
priority: low
type: docs
ordinal: 33400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
An approved installation can be revoked long after pairing completes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 FR-018 retains pairing, cancellation, expiry, approval binding and Remote-SSH behavior (01–03, 07–09).
- [ ] #2 A separate requirement covers independent installations, sign-out and revocation (04–06).
- [ ] #3 All original FR-018 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
