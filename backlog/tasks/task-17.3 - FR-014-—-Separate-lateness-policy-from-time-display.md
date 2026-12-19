---
id: TASK-17.3
title: FR-014 — Separate lateness policy from time display
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:49Z'
updated_date: '2026-12-19T21:54:22Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-014.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-014.md
  - docs/functional-requirements/fr/FR-069.md
  - docs/functional-requirements/fr/FR-070.md
parent_task_id: TASK-17
priority: high
type: docs
ordinal: 39400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need accurate acceptance timestamps even when no deadline exists.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Server policy covers optional deadlines, equality, late acceptance and independent classification per attempt.
- [x] #2 Acceptance time display covers seconds and applicable offsets in both clients without requiring a deadline.
- [x] #3 Browser deadline display has a clear owner and sidebar display links to FR-047. Deadline entry stays with the assignment form workflow.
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
Separate server classification from client display and trace deadline entry to the form. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-014 keeps per-attempt classification including equality and late acceptance. FR-069 displays acceptance times even without deadlines. FR-070 covers browser deadlines before submission and links to FR-047 for the sidebar. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-014 keeps per-attempt classification including equality and late acceptance. FR-069 displays acceptance times even without deadlines. FR-070 covers browser deadlines before submission and links to FR-047 for the sidebar. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
