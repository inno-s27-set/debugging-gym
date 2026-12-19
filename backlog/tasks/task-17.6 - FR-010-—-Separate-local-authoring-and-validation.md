---
id: TASK-17.6
title: FR-010 — Separate local authoring and validation
status: To Do
assignee: []
created_date: '2026-12-19T21:49:50Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-010.md
  - docs/functional-requirements/README.md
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
- [ ] #1 Local creation covers manual and external-agent workflows and distinguishes the VS Code entry point in FR-006.
- [ ] #2 Structural validation reports missing files and metadata without executing code.
- [ ] #3 Executable validation covers failures and inconsistent runs using FR-027 as the sole matrix owner. Local checks remain independent of publication and submission.
- [ ] #4 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
