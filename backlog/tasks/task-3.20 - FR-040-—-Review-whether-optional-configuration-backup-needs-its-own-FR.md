---
id: TASK-3.20
title: FR-040 — Review whether optional configuration backup needs its own FR
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:30Z'
updated_date: '2026-12-19T21:45:36Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-040.md
modified_files:
  - docs/functional-requirements/fr/FR-040.md
parent_task_id: TASK-3
priority: low
type: docs
ordinal: 35400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
FR-040 already justifies keeping the confirmed contents consistent across preview, backup and replacement. Evaluate whether backup destination and failure handling can evolve independently.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The rationale explains whether backup (03–05) remains coupled or moves to a separate requirement.
- [x] #2 Preview, retry and replacement still use the same confirmed contents and backup failure still pauses restoration.
- [x] #3 All original FR-040 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Review backup destination, cancellation, failed writes and reconfirmation against the same-content guarantee. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-040 retains AC-01 through AC-11 unchanged, including destination and cancellation in AC-04, failure in AC-05 and reconfirmation in AC-07. Kept optional backup in FR-040 because it has no independent trigger and a changed preview invalidates any prior backup for replacement.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Kept optional backup in FR-040 because it has no independent trigger and a changed preview invalidates any prior backup for replacement. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
