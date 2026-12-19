---
id: TASK-3.18
title: FR-018 — Separate browser pairing from extension session management
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:30Z'
updated_date: '2026-12-19T21:44:44Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-018.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-006.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-043.md
  - docs/functional-requirements/fr/FR-064.md
  - docs/functional-requirements/fr/FR-017.md
  - docs/functional-requirements/fr/FR-018.md
  - docs/functional-requirements/fr/FR-050.md
parent_task_id: TASK-3
priority: low
type: docs
ordinal: 33400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
An approved installation can be revoked long after pairing completes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-018 retains pairing, cancellation, expiry, approval binding and Remote-SSH behavior (01–03, 07–09).
- [x] #2 A separate requirement covers independent installations, sign-out and revocation (04–06).
- [x] #3 All original FR-018 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Retain pairing and its original protocol questions. Move installation sessions and revocation to FR-064. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-018 criteria grouped by destination in new order. FR-018 receives 1, 2, 3, 7, 8, 9. FR-064 receives 4, 5, 6. Separated one-time browser approval from revocable installation sessions because access may end long after pairing. Protocol details remain open.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Separated one-time browser approval from revocable installation sessions because access may end long after pairing. Protocol details remain open. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
