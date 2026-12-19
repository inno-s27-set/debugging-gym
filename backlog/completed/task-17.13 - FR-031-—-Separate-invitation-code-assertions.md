---
id: TASK-17.13
title: FR-031 — Separate invitation code assertions
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:52Z'
updated_date: '2026-12-19T21:59:02Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-031.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/fr/FR-031.md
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
- [x] #1 Replacement and disabling have distinct criteria for enrollment by code.
- [x] #2 Existing member access is checked independently for both actions within FR-031.
- [x] #3 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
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
Separate code replacement, disabling and continued member access into independent assertions. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-031 keeps one invitation lifecycle with five independent verdicts. Replacement rejects the old code and accepts the new one. Disabling blocks enrollment. Each change has its own existing-member access check. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-031 keeps one invitation lifecycle with five independent verdicts. Replacement rejects the old code and accepts the new one. Disabling blocks enrollment. Each change has its own existing-member access check. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
