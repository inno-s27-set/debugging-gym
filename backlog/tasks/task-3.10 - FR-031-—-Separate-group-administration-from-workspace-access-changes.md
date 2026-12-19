---
id: TASK-3.10
title: FR-031 — Separate group administration from workspace access changes
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:28Z'
updated_date: '2026-12-19T21:42:44Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-031.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-006.md
  - docs/functional-requirements/fr/FR-045.md
  - docs/functional-requirements/fr/FR-041.md
  - docs/functional-requirements/fr/FR-054.md
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/fr/FR-031.md
  - docs/functional-requirements/fr/FR-053.md
  - docs/functional-requirements/fr/FR-017.md
  - docs/functional-requirements/fr/FR-042.md
  - docs/functional-requirements/fr/FR-050.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 25400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
An instructor changing membership and a learner working in an open folder have independently observable outcomes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Invitation code management (01) and removal and rejoining permissions (02–04) have distinct owners.
- [x] #2 A workspace requirement covers confirmed access loss and restoration (05–09), including offline visibility, local work and submission availability. Refresh and tracking link to it.
- [x] #3 All original FR-031 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Separate code administration, membership decisions and workspace effects. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-031 criteria grouped by destination in new order. FR-031 receives 1. FR-053 receives 2, 3, 4. FR-054 receives 5, 6, 7, 8, 9. Kept code replacement separate from per-account rejoin blocks. FR-054 covers confirmed changes to workspace access because local work survives membership loss.

Review aligned the FR-045 and FR-050 frontmatter with their workspace and membership links.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Kept code replacement separate from per-account rejoin blocks. FR-054 covers confirmed changes to workspace access because local work survives membership loss. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
