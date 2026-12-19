---
id: TASK-3.14
title: FR-011 — Separate Python runtime, test support and setup recovery
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:29Z'
updated_date: '2026-12-19T21:43:27Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-011.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-002.md
  - docs/architecture/adr/ADR-005.md
  - docs/functional-requirements/fr/FR-060.md
  - docs/functional-requirements/fr/FR-032.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/functional-requirements/fr/FR-061.md
parent_task_id: TASK-3
priority: medium
type: docs
ordinal: 29400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The four-component record mixes compatibility across environments with test capabilities and local repair actions.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Runtime and package compatibility (01–06) have one owner with explicit links to CON-004 and QR-002.
- [x] #2 Supported test behavior (07–08) and recovery from environment or interpreter setup failure (09–10) each have their own requirement.
- [x] #3 All original FR-011 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Retain compatibility across environments and separate test capabilities and local setup recovery. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-011 criteria grouped by destination in new order. FR-011 receives 1, 2, 3, 4, 5, 6. FR-060 receives 7, 8. FR-061 receives 9, 10. Kept the four runtime consumers together to test compatibility across environments. Separated supported Python tests from retrying a failed local setup. CON-004 and QR-002 retain package and offline policy.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Kept the four runtime consumers together to test compatibility across environments. Separated supported Python tests from retrying a failed local setup. CON-004 and QR-002 retain package and offline policy. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
