---
id: TASK-17.10
title: FR-057 — Review status labels and live updates
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:51Z'
updated_date: '2026-12-19T21:57:42Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-057.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-048.md
  - docs/functional-requirements/fr/FR-057.md
  - docs/functional-requirements/fr/FR-079.md
parent_task_id: TASK-17
priority: low
type: docs
ordinal: 46400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CSV exports need the same labels as interactive clients but have no live view.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Distinguish the shared status contract from automatic refresh and clarify the boundary with FR-048.
- [x] #2 Preserve all eight labels, pending counts, authorized viewers and refresh until a final result.
- [x] #3 Document the decision in Source and rationale using the FR hygiene rules. Split only where independent behavior warrants it.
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
Compare the CSV and client status contract with refresh triggers and FR-048. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-057 owns eight labels, pending counts and authorized status lookup across views and exports. FR-079 updates an open view until final. FR-048 recovers tracked attempts after interruptions. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-057 owns eight labels, pending counts and authorized status lookup across views and exports. FR-079 updates an open view until final. FR-048 recovers tracked attempts after interruptions. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
