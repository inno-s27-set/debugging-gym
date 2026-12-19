---
id: TASK-17.4
title: FR-019 — Separate deadline entry from assignment creation
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:49Z'
updated_date: '2026-12-19T21:54:50Z'
labels:
  - docs
dependencies:
  - TASK-17.3
references:
  - docs/functional-requirements/fr/FR-019.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/workflows.md
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-071.md
  - docs/functional-requirements/fr/FR-019.md
  - docs/functional-requirements/fr/FR-070.md
parent_task_id: TASK-17
priority: high
type: docs
ordinal: 40400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Choosing a valid local time has its own validation rules before an instructor can save an assignment.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Assignment creation preserves single-group authorization, revision selection and distinct assignment histories and exports.
- [x] #2 AC-06 through AC-08 cover offset preview, skipped times and explicit selection between repeated times in a dedicated deadline entry requirement.
- [x] #3 Optional deadlines and subsequent display and classification link to the owners established by TASK-17.3.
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
Move local time validation into a dedicated form requirement and connect policy and displays. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-019 retains group and revision authorization and separate histories and exports. FR-071 isolates pre-save validation because skipped times require correction and repeated times require an explicit offset. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-019 retains group and revision authorization and separate histories and exports. FR-071 isolates pre-save validation because skipped times require correction and repeated times require an explicit offset. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
