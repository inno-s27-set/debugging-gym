---
id: TASK-17.7
title: FR-012 — Review snapshot selection and upload limits
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:50Z'
updated_date: '2026-12-19T21:56:17Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-012.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-076.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-039.md
  - docs/functional-requirements/fr/FR-012.md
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
- [x] #1 Assess whether file eligibility and byte, count and request limits have distinct triggers or form one upload decision.
- [x] #2 Preserve deleted-file semantics, path restrictions, client feedback, independent server enforcement and rejection without side effects.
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
Compare snapshot and limit triggers, rejection and recovery. Document the boundary. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-076 determines what verification receives, including deletions. FR-012 governs request admission because valid file sets can exceed resource limits. Both preserve rejection without side effects. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-076 determines what verification receives, including deletions. FR-012 governs request admission because valid file sets can exceed resource limits. Both preserve rejection without side effects. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
