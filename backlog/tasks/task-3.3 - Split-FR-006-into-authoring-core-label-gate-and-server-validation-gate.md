---
id: TASK-3.3
title: Split FR-006 into authoring core, label gate and server validation gate
status: To Do
assignee: []
created_date: '2026-12-18T14:12:20Z'
labels:
  - docs
dependencies:
  - TASK-3.1
references:
  - docs/functional-requirements/fr/FR-006.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 6000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
FR-006 holds 24 acceptance criteria covering VS Code authoring UX, local validation invocation, a hidden-test label disclosure gate, publication authorization, runtime checks, server-side validation and publication queueing/recovery. Keep FR-006 ID for the authoring and publishing core (create from template, validate locally, publish, revision ID returned). Extract: hidden-test label review gate (preview exact student-facing text, advisory automated disclosure warnings, mandatory teacher confirmation even with no warnings, server requires confirmation for the exact labels and invalidates it on change; AC-13, AC-14) as a standalone disclosure control; server validation gate (four runs, starter reproduces exactly the declared failures including at least one visible failure, reference passes all, inconsistency blocks; AC-02, AC-09, AC-10, AC-12) stated once and referenced by FR-010 and QR-001 instead of restating the local validation matrix; publication queueing and recovery (disconnect and restart persistence, no automatic retry on infrastructure failure, republish from run one; AC-22 to AC-24) folded into the scheduler FR from TASK-3.1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 FR-006 covers only create-validate-publish authoring behavior and links to the extracted requirements
- [ ] #2 Hidden-test label review gate is a separate FR stating preview, advisory warnings, mandatory confirmation and server-side enforcement
- [ ] #3 Server validation gate is stated once and FR-010 plus QR-001 reference it rather than restating the four-run matrix
- [ ] #4 No FR-006 acceptance criterion is lost: every AC-01 to AC-24 is retained, moved (recorded in the successor FR) or explicitly retired with justification
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
