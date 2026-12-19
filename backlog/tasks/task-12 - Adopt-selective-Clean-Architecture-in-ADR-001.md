---
id: TASK-12
title: Adopt selective Clean Architecture in ADR-001
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T16:11:13Z'
updated_date: '2026-12-19T16:12:06Z'
labels: []
dependencies: []
modified_files:
  - docs/README.md
  - docs/architecture/README.md
  - docs/architecture/adr/ADR-001.md
type: docs
ordinal: 16400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The exit code example explains parsing but leaves the case for dependency inversion and its cost for first-year students unclear.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 ADR-001 explains shared validation, dependency direction, alternatives and a lab check.
- [x] #2 Both indexes reflect the accepted decision and documentation checks pass.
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
Trace validation and retry rules, revise the ADR and indexes, then format and check links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Shared validation warrants a runner contract. Keeping deadline comparisons as functions avoids extra navigation for students. The ADR compares handler-based and uniform layered alternatives.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Accepted selective dependency inversion in ADR-001 and updated both indexes. Nix formatting, offline link checks (zero errors) and git diff --check for docs passed. Existing TODO.md whitespace left unchanged. Runtime and classroom checks await implementation.
<!-- SECTION:FINAL_SUMMARY:END -->
