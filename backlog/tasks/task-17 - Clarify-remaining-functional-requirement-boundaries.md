---
id: TASK-17
title: Clarify remaining functional requirement boundaries
status: To Do
assignee: []
created_date: '2026-12-19T21:49:10Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/README.md
priority: high
type: docs
ordinal: 36400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
After TASK-3, several short records still combine independent user actions. Others cover multiple cases of one guarantee. Apply the FR hygiene rules to distinguish the two while preserving the documented behavior.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The six split candidates have clear owners for each independent behavior.
- [ ] #2 Each of the six borderline cases has a documented decision based on triggers, outcomes and recovery.
- [ ] #3 FR-031 has independently testable invitation code criteria.
- [ ] #4 The FR index, metadata and inbound links agree with the resulting records and all original scenarios retain their status and coverage.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
