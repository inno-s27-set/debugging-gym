---
id: TASK-3.17
title: FR-036 — Separate terminal availability from test run control
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:30Z'
updated_date: '2026-12-19T21:44:24Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-036.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-035.md
  - docs/functional-requirements/fr/FR-036.md
  - docs/functional-requirements/fr/FR-063.md
parent_task_id: TASK-3
priority: low
type: docs
ordinal: 32400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Terminal activity may be unknown or unrelated to a Gym run.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-036 retains running, stopping and repeating tests (01–05).
- [x] #2 A separate requirement covers busy and unknown terminal states, manual fallback and absence of delayed execution (06–09).
- [x] #3 All original FR-036 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Separate test run controls from busy or unknown terminal handling. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-036 criteria grouped by destination in new order. FR-036 receives 1, 2, 3, 4, 5. FR-063 receives 6, 7, 8, 9. Separated manual or unknown terminal activity because a blocked run must never start later without a new request. Gym run controls remain in FR-036.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Separated manual or unknown terminal activity because a blocked run must never start later without a new request. Gym run controls remain in FR-036. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
