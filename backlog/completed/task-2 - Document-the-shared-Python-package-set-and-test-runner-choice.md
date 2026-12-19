---
id: TASK-2
title: Document the shared Python package set and test runner choice
status: Done
assignee:
  - '@codex'
created_date: '2026-12-18T12:07:20Z'
updated_date: '2026-12-18T12:08:00Z'
labels:
  - docs
dependencies: []
modified_files:
  - docs/README.md
  - docs/architecture/adr/ADR-002.md
  - docs/architecture/adr/ADR-005.md
  - docs/constraints/README.md
  - docs/constraints/con/CON-004.md
  - docs/context.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/quality-requirements/qr/QR-002.md
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Teachers want exercises involving third-party libraries while keeping offline setup and predictable test reporting.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Requirements cover pinned packages and reject unsupported dependencies.
- [x] #2 Architecture records explain package maintenance and unittest versus pytest tradeoffs.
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
Apply the agreed runtime and unittest decisions across requirements and architecture, then check consistency and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Shared pins preserve offline reproducibility at the cost of package upkeep. Keeping unittest simplifies outcome classification while giving up pytest fixtures and parametrization.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Updated constraints, requirements and ADRs. Reviewed the dependency rules and runner tradeoffs, checked 142 local link paths and ran git diff --check successfully. Documentation only. No runtime tests or package selection.
<!-- SECTION:FINAL_SUMMARY:END -->
