---
id: TASK-3.15
title: Clarify when to create a new functional requirement
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:29Z'
updated_date: '2026-12-19T21:43:46Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/README.md
parent_task_id: TASK-3
priority: medium
type: docs
ordinal: 30400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
FR-004 grew from five to seventeen criteria immediately after decomposition. Authors need guidance when adding behavior.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The hygiene rules distinguish new goals, independent triggers, recovery policies and shared behavior from edge cases of an existing outcome.
- [x] #2 Examples show both choices using Gym behavior. The existing size, actor and component review thresholds and rationale exception remain explicit.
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
Add a decision rule with contrasting Gym examples before the size thresholds. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reviewed the existing thresholds and rationale exception after adding examples. Added owner selection guidance for independent goals, triggers, recovery and shared behavior. Folder collisions illustrate an edge case under the same outcome.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added owner selection guidance for independent goals, triggers, recovery and shared behavior. Folder collisions illustrate an edge case under the same outcome. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
