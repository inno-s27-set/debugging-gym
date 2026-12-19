---
id: TASK-17.2
title: FR-016 — Separate registration from joining another group
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:49Z'
updated_date: '2026-12-19T21:53:54Z'
labels:
  - docs
dependencies:
  - TASK-17.1
references:
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/workflows.md
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/fr/FR-008.md
  - docs/functional-requirements/fr/FR-031.md
  - docs/functional-requirements/fr/FR-053.md
  - docs/functional-requirements/fr/FR-068.md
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
- [x] #1 Registration covers initial enrollment, unique usernames and sign-in without email.
- [x] #2 Additional enrollment covers immediate access and unchanged memberships on invalid codes, with links to FR-031 and FR-053.
- [x] #3 AC-03 is covered by the password reset owner from TASK-17.1 and linked from registration.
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
Keep first enrollment with registration. Extract later joins and refer password resets to FR-066. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Keep initial enrollment in FR-016 and move later joins to FR-068 because existing accounts can enroll independently. FR-066 covers both password assertions without email. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Keep initial enrollment in FR-016 and move later joins to FR-068 because existing accounts can enroll independently. FR-066 covers both password assertions without email. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
