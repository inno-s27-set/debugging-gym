---
id: TASK-3.9
title: FR-043 — Separate working-copy ownership from account-switch behavior
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:28Z'
updated_date: '2026-12-19T21:40:51Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-043.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-035.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-043.md
  - docs/functional-requirements/fr/FR-036.md
  - docs/functional-requirements/fr/FR-051.md
  - docs/functional-requirements/fr/FR-052.md
  - docs/functional-requirements/fr/FR-040.md
  - docs/functional-requirements/fr/FR-034.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 24400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Changing account affects both future commands and operations already underway. Adding each prompt to the ownership requirement obscures that distinction.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-043 owns copy identity, preservation and selection (01–04). A separate requirement owns command restrictions (05–06, 09).
- [x] #2 A separate requirement covers active runs, previews, pending saves, submissions and retries (07–08, 10–12) without duplicating submission tracking rules.
- [x] #3 All original FR-043 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Keep copy selection in FR-043 and separate command availability from work underway. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-043 criteria grouped by destination in new order. FR-043 receives 1, 2, 3, 4. FR-051 receives 5, 6, 9. FR-052 receives 7, 8, 10, 11, 12. Separated future commands from active runs and pending prompts because an account change preserves a running test but cancels pending requests. FR-050 owns tracking.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Separated future commands from active runs and pending prompts because an account change preserves a running test but cancels pending requests. FR-050 owns tracking. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
