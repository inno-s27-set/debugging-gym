---
id: TASK-3.8
title: FR-030 — Separate submission recovery from attempt tracking
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:28Z'
updated_date: '2026-12-19T21:40:23Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-030.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-004.md
  - docs/functional-requirements/fr/FR-048.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-043.md
  - docs/functional-requirements/fr/FR-049.md
  - docs/functional-requirements/fr/FR-031.md
  - docs/functional-requirements/fr/FR-042.md
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-018.md
  - docs/functional-requirements/fr/FR-030.md
  - docs/functional-requirements/fr/FR-050.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 23400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A known attempt ID and an unconfirmed request require different recovery actions. Account and group changes can interrupt either.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-030 owns uncertain acceptance and reconnection (03–06, 08–09). Separate records cover known attempts (01–02, 07) and overlapping requests (10–12).
- [x] #2 Tracking suspension and resumption (13–18) have a distinct owner linked to account and membership rules in FR-043 and FR-031.
- [x] #3 All original FR-030 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Separate known attempts, overlapping requests and access interruptions from acceptance lookup. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-030 criteria grouped by destination in new order. FR-030 receives 3, 4, 5, 6, 8, 9. FR-048 receives 1, 2, 7. FR-049 receives 10, 11, 12. FR-050 receives 13, 14, 15, 16, 17, 18. Distinguished lost responses from known attempts and overlapping requests. Both kinds of tracking pause together on access loss, so FR-050 covers both.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Distinguished lost responses from known attempts and overlapping requests. Both kinds of tracking pause together on access loss, so FR-050 covers both. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
