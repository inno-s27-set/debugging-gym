---
id: TASK-3.16
title: FR-034 — Separate assignment windows from combined workspace recovery
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:29Z'
updated_date: '2026-12-19T21:44:03Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-034.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-062.md
  - docs/functional-requirements/fr/FR-034.md
parent_task_id: TASK-3
priority: low
type: docs
ordinal: 31400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Opening an assignment and resolving unsaved changes across windows can fail independently.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-034 owns window selection and reuse (01–02).
- [x] #2 A separate requirement covers combined workspace detection and separation (03–09), including save failures and conflicting edits.
- [x] #3 All original FR-034 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Keep window choice in FR-034. Move combined workspace recovery including conflicts and failed saves. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-034 criteria grouped by destination in new order. FR-034 receives 1, 2. FR-062 receives 3, 4, 5, 6, 7, 8, 9. Kept ordinary window selection independent from recovery because combined workspaces can require conflict review before saving.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Kept ordinary window selection independent from recovery because combined workspaces can require conflict review before saving. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
