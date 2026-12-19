---
id: TASK-17.11
title: FR-062 — Review cross-window edit conflicts
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:51Z'
updated_date: '2026-12-19T21:58:05Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-062.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-062.md
  - docs/functional-requirements/fr/FR-080.md
parent_task_id: TASK-17
priority: low
type: docs
ordinal: 47400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Conflicting edits can interrupt opening a separate window and require explicit recovery.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Evaluate conflict detection and recovery separately from combined workspace restrictions and ordinary saves.
- [x] #2 Preserve conflict reporting before writes, explicit retry, selected-file scope and save failure behavior.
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
Trace conflicting edits, normal saves and separate-window recovery to their triggers. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-062 retains combined workspace restrictions, cancellation, scoped saves and write failures. FR-080 pauses before any write for conflict review and requires an explicit retry after resolution. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-062 retains combined workspace restrictions, cancellation, scoped saves and write failures. FR-080 pauses before any write for conflict review and requires an explicit retry after resolution. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
