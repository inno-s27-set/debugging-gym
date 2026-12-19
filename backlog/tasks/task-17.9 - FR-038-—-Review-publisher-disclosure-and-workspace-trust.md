---
id: TASK-17.9
title: FR-038 — Review publisher disclosure and workspace trust
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:51Z'
updated_date: '2026-12-19T21:57:17Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-038.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/workflows.md
  - docs/functional-requirements/README.md
  - docs/assumptions/asm/ASM-003.md
  - docs/functional-requirements/fr/FR-035.md
  - docs/functional-requirements/fr/FR-038.md
  - docs/functional-requirements/fr/FR-037.md
  - docs/functional-requirements/fr/FR-032.md
  - docs/functional-requirements/fr/FR-042.md
  - docs/functional-requirements/fr/FR-078.md
parent_task_id: TASK-17
priority: low
type: docs
ordinal: 45400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A first-open warning and a later attempt to run code in Restricted Mode occur independently.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Evaluate whether first-open disclosure and ongoing trust enforcement warrant distinct requirements.
- [x] #2 Retain publisher identity, local and remote execution risks, file inspection and all deferred actions.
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
Compare disclosure at first open with later restricted actions and preserve deferred operations. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-038 identifies the publisher, permissions and local or remote host before first open. FR-078 checks current trust on later actions and covers inspection, all four deferred operations and resumption. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-038 identifies the publisher, permissions and local or remote host before first open. FR-078 checks current trust on later actions and covers inspection, all four deferred operations and resumption. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
