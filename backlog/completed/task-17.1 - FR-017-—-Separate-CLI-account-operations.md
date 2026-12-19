---
id: TASK-17.1
title: FR-017 — Separate CLI account operations
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:48Z'
updated_date: '2026-12-19T21:52:55Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-017.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/fr/FR-066.md
  - docs/functional-requirements/fr/FR-067.md
  - docs/architecture/adr/ADR-006.md
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/fr/FR-017.md
  - docs/functional-requirements/fr/FR-018.md
  - docs/functional-requirements/fr/FR-028.md
  - docs/functional-requirements/fr/FR-029.md
  - docs/functional-requirements/fr/FR-053.md
  - docs/functional-requirements/fr/FR-064.md
  - docs/glossary.md
parent_task_id: TASK-17
priority: high
type: docs
ordinal: 37400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Operators can provision instructors, reset passwords or change account availability independently.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Instructor creation, password reset and deactivation/reactivation have distinct owners.
- [x] #2 Password reset covers credential replacement without email and session invalidation across clients.
- [x] #3 Deactivation and reactivation preserve historical access, membership exceptions and revoked-session behavior. Group removal alone remains covered by FR-053.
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
Keep creation in FR-017, move reset to FR-066 and availability to FR-067, transfer group-only removal to FR-053. Retarget inbound links and check the index and scenarios.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original AC-01 stays in FR-017, AC-02 moves to FR-066 with email-free recovery, AC-03 and AC-05 through AC-07 move to FR-067. Reactivation tests recovery from the same suspension. AC-04 moves to FR-053 because removing one membership leaves the account active. Verified accepted/should metadata, index and inbound references. nix fmt and offline lychee passed (893 successful, 14 excluded, zero errors), git diff --check clean.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Separated three independent CLI operations and kept removal under group management. All seven scenarios mapped and links checked. TASK-17.2 removes the duplicate reset test in FR-016.
<!-- SECTION:FINAL_SUMMARY:END -->
