---
id: TASK-4
title: Consider automated code review of retained submissions
status: To Do
assignee: []
created_date: '2026-12-18T14:44:59Z'
updated_date: '2026-12-18T15:19:48Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-029.md
  - docs/architecture/adr/ADR-004.md
priority: low
type: docs
ordinal: 9000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Moved out of FR-015 during TASK-3.4 so the first-release requirements record states only that automated review is out of scope in one line.

Context preserved from the former Possible future code review section: a teacher might want to inspect how a student solved an exercise even after all tests pass. Because the Gym retains every accepted submission, a linter or LLM could later review selected attempts; reviewing only the latest submission per student in a batch could limit model costs (for example, 300 students with ten attempts each would yield 300 candidates instead of 3,000). Selection, timing and any external processing remain future decisions, and submissions are stored on student-controlled VMs. Automated review is not in the first release and the Gym sends no submissions to an external review service.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A decision records whether automated linter or LLM review of retained submissions is in scope, with selection and timing stated
- [ ] #2 Any external processing of student submissions is explicitly approved or ruled out before review is offered
- [ ] #3 Review scope states the cost bound, such as latest submission per student, before any model calls are introduced
- [ ] #4 Changed files are formatted: `nix fmt` run at the repository root after the last edit and `nix develop --command lychee --offline .` passes with no errors
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
