---
id: TASK-3.13
title: FR-024 — Separate duplicate delivery protection from automatic retry
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:29Z'
updated_date: '2026-12-19T21:42:39Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-024.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-004.md
  - docs/functional-requirements/fr/FR-059.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-024.md
parent_task_id: TASK-3
priority: medium
type: docs
ordinal: 28400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Repeated delivery can occur without infrastructure failure and must also be safe after completion.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-024 owns retry eligibility, identity, exhaustion and visibility (01–03, 07–10), with ordering owned by FR-021.
- [x] #2 A separate requirement covers simultaneous, stale and post-completion deliveries (04–06), preserving single execution and final results.
- [x] #3 All original FR-024 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Isolate duplicate delivery outcomes and preserve retry eligibility, identity and visibility. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-024 criteria grouped by destination in new order. FR-024 receives 1, 2, 3, 7, 8, 9, 10. FR-059 receives 4, 5, 6. FR-059 protects running and completed attempts independently of retry eligibility. ADR-004 still proposes the claim mechanism. FR-021 retains priority.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-059 protects running and completed attempts independently of retry eligibility. ADR-004 still proposes the claim mechanism. FR-021 retains priority. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
