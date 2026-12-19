---
id: TASK-17.5
title: FR-009 — Separate submission authorization from attempt access
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:50Z'
updated_date: '2026-12-19T21:55:17Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-009.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-006.md
  - docs/architecture/adr/ADR-004.md
  - docs/functional-requirements/fr/FR-029.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-009.md
  - docs/functional-requirements/fr/FR-025.md
  - docs/functional-requirements/fr/FR-054.md
  - docs/functional-requirements/fr/FR-072.md
  - docs/functional-requirements/fr/FR-073.md
parent_task_id: TASK-17
priority: medium
type: docs
ordinal: 41400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Submitting, reviewing history and retrieving earlier files are independent requests with different authorization checks.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Submission checks cover missing assignments, current membership and revision resolution.
- [x] #2 Attempt access rules cover assignment isolation and direct requests by other learners and instructors.
- [x] #3 Learners can retrieve exact earlier files. Instructor inspection and snapshot retention link to FR-029 and FR-056.
- [x] #4 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 All acceptance criteria are verified and subtasks completed.
- [x] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [x] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [x] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Trace authorization for submission, history and earlier files to distinct owners. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-009 checks current access and resolves the revision before submission. FR-072 protects history and direct file requests across assignments. FR-073 covers exact learner downloads independently of instructor inspection and storage. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-009 checks current access and resolves the revision before submission. FR-072 protects history and direct file requests across assignments. FR-073 covers exact learner downloads independently of instructor inspection and storage. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
