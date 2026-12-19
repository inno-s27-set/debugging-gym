---
id: TASK-17.6
title: FR-010 — Separate local authoring and validation
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:50Z'
updated_date: '2026-12-19T21:55:50Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-010.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/workflows.md
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-001.md
  - docs/quality-requirements/qr/QR-001.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-075.md
  - docs/functional-requirements/fr/FR-060.md
  - docs/functional-requirements/fr/FR-010.md
  - docs/functional-requirements/fr/FR-008.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/functional-requirements/fr/FR-027.md
  - docs/functional-requirements/fr/FR-074.md
parent_task_id: TASK-17
priority: medium
type: docs
ordinal: 42400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Authors can create exercises offline and inspect structure before choosing to execute exercise code.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Local creation covers manual and external-agent workflows and distinguishes the VS Code entry point in FR-006.
- [x] #2 Structural validation reports missing files and metadata without executing code.
- [x] #3 Executable validation covers failures and inconsistent runs using FR-027 as the sole matrix owner. Local checks remain independent of publication and submission.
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
Separate offline creation, structural checks and code execution. Trace the validation matrix to FR-027. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-010 covers manual and assisted creation. FR-074 can run without executing code. FR-075 applies FR-027 on request and preserves the counting example, inconsistent results and local-only checks. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-010 covers manual and assisted creation. FR-074 can run without executing code. FR-075 applies FR-027 on request and preserves the counting example, inconsistent results and local-only checks. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
