---
id: TASK-17.8
title: FR-023 — Review timeout and memory outcomes
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:50Z'
updated_date: '2026-12-19T21:56:53Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-023.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-005.md
  - docs/quality-requirements/qr/QR-001.md
  - docs/quality-requirements/qr/QR-004.md
  - docs/functional-requirements/fr/FR-023.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-025.md
  - docs/functional-requirements/fr/FR-077.md
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-027.md
parent_task_id: TASK-17
priority: low
type: docs
ordinal: 44400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Timeouts use elapsed execution time while memory failures require independent confirmation. Publication also uses the memory limit.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Assess separate outcome ownership and identify one owner for the shared course memory policy.
- [x] #2 Preserve queue exclusion, partial reports, unconfirmed failures, retry decisions and publication coverage.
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
Review elapsed time, memory confirmation and publication usage. Preserve retry and partial report rules. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-023 uses elapsed execution time. FR-077 requires independent confirmation before discarding counts and ruling out retry. CON-018 owns the policy shared with publication. The numeric limit remains open. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-023 uses elapsed execution time. FR-077 requires independent confirmation before discarding counts and ruling out retry. CON-018 owns the policy shared with publication. The numeric limit remains open. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
