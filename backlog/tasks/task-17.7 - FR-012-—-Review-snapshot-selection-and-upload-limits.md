---
id: TASK-17.7
title: FR-012 — Review snapshot selection and upload limits
status: To Do
assignee: []
created_date: '2026-12-19T21:49:50Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-012.md
  - docs/functional-requirements/README.md
parent_task_id: TASK-17
priority: low
type: docs
ordinal: 43400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Which files belong in a snapshot and how large a request may be are different questions.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Assess whether file eligibility and byte, count and request limits have distinct triggers or form one upload decision.
- [ ] #2 Preserve deleted-file semantics, path restrictions, client feedback, independent server enforcement and rejection without side effects.
- [ ] #3 Document the decision in Source and rationale using the FR hygiene rules. Split only where independent behavior warrants it.
- [ ] #4 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
