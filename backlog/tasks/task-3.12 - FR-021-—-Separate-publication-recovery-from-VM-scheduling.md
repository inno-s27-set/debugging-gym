---
id: TASK-3.12
title: FR-021 — Separate publication recovery from VM scheduling
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:28Z'
updated_date: '2026-12-19T21:42:18Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-021.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-001.md
  - docs/architecture/adr/ADR-004.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-021.md
  - docs/functional-requirements/fr/FR-024.md
  - docs/functional-requirements/fr/FR-058.md
parent_task_id: TASK-3
priority: medium
type: docs
ordinal: 27400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A disconnected publisher or failed validation changes publication outcomes independently of shared queue ordering.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-021 remains the single owner of VM concurrency, queue order and retry priority (01–08), including ordering across restarts.
- [x] #2 A separate requirement covers publication disconnection, restart and worker or container failure (09–11) and links to FR-027 for validation rules.
- [x] #3 All original FR-021 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Retain queue positions across restart in scheduling. Extract publication recovery and link validation. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-021 criteria grouped by destination in new order. FR-021 receives 1, 2, 3, 4, 5, 6, 7, 8. FR-058 receives 9, 10, 11. FR-021 preserves order through restart. FR-058 covers uploaded files and outcomes because a disconnected publisher and a failed worker require different recovery actions.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-021 preserves order through restart. FR-058 covers uploaded files and outcomes because a disconnected publisher and a failed worker require different recovery actions. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
