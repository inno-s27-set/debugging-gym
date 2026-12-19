---
id: TASK-3.7
title: FR-004 — Separate sidebar behavior from opening assignments
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:27Z'
updated_date: '2026-12-19T21:39:27Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-004.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-046.md
  - docs/functional-requirements/fr/FR-045.md
  - docs/functional-requirements/fr/FR-014.md
  - docs/functional-requirements/fr/FR-047.md
  - docs/functional-requirements/fr/FR-004.md
  - docs/functional-requirements/fr/FR-044.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 22400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
After TASK-3.6, commit 7b9dfaa grew FR-004 from five criteria to seventeen. Learners can browse and refresh without opening anything.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-004 retains opening, downloading and reopening only (AC-01–05), including correct selection across groups.
- [x] #2 Separate records own grouped listing (14), refresh triggers and queuing (06–09), loading and recovery states (10–13), and deadline display (15–17). FR-014 owns lateness.
- [x] #3 All original FR-004 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Keep opening in FR-004 and split listing, refresh, loading states and deadlines. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-004 criteria grouped by destination in new order. FR-004 receives 1, 2, 3, 4, 5. FR-044 receives 14. FR-045 receives 6, 7, 8, 9. FR-046 receives 10, 11, 12, 13. FR-047 receives 15, 16, 17. Separated four sidebar outcomes so learners can browse without opening. The selection assertion from AC-14 now accompanies AC-01 in FR-004. FR-014 retains lateness.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Separated four sidebar outcomes so learners can browse without opening. The selection assertion from AC-14 now accompanies AC-01 in FR-004. FR-014 retains lateness. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
