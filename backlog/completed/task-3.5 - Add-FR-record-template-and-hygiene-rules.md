---
id: TASK-3.5
title: Add FR record template and hygiene rules
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T14:12:39Z'
updated_date: '2026-12-18T14:53:18Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/README.md
  - docs/README.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-001.md
  - docs/functional-requirements/fr/FR-002.md
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-004.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-007.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/functional-requirements/fr/FR-012.md
  - docs/functional-requirements/fr/FR-013.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-018.md
  - docs/functional-requirements/fr/FR-022.md
  - docs/functional-requirements/fr/FR-027.md
parent_task_id: TASK-3
priority: medium
type: docs
ordinal: 8000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Beyond size, the FR set drifts in form: status vocabulary varies (Draft, Draft with accepted details, Accepted, Accepted for the first SET offering, bare prose in FR-012 and FR-013), so the accepted baseline cannot be read off; the component field is named Containers in FR-001 to FR-007 and Components in FR-008 to FR-020; roughly 30 cross-links point at fragile individual AC anchors that renumbering breaks; duplicated rules (memory limit, snapshot retention, validation matrix, queue order) are restated instead of single-sourced and linked; several acceptance criteria bundle multiple assertions (for example FR-003 AC-07 and AC-24, FR-011 AC-01 holds two scenarios) so failures have no single verdict; and mechanism prescriptions (distinct container IDs, terminal-only output) sit in FRs instead of ADRs. Define the template and hygiene rules once, then apply them during the FR-003, FR-006 and secondary splits in the sibling subtasks.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 An FR template (or checklist in the functional-requirements README) requires per-statement Accepted/Proposed status, priority, source/rationale, uniform component field name, and separate Behavior, Open issues and Out of scope sections
- [x] #2 Template guidance caps size (review for splitting above roughly 10 acceptance criteria, more than 2 actors or more than 2 components) and requires one assertion per acceptance criterion
- [x] #3 Guidance states that duplicated rules are single-sourced and linked, mechanism belongs in ADRs, and cross-links target FR plus heading rather than AC anchors
- [x] #4 Existing FRs renamed to the uniform field and status vocabulary without changing their normative content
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
1. Add FR template, size/status rules and hygiene checklist to docs/functional-requirements/README.md.
2. Rename Container/Containers to Components in FR-001, FR-002, FR-004, FR-005 and FR-007.
3. Normalize Status leading vocabulary (Accepted/Proposed/Mixed) in existing FRs, preserving all following text and normative content.
4. Verify field/status uniformity, local links and anchors, unique criterion IDs per record, header-only FR diffs and git diff --check; leave unrelated TODO.md changes untouched.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Template and hygiene rules added to docs/functional-requirements/README.md: skeleton with per-statement Accepted/Proposed/Mixed status, Priority (High/Medium/Low for the first SET offering), Source/rationale, uniform Components field, and separate Behavior, Open issues and Out of scope sections; size review triggers (roughly 10 ACs, 2 actors, 2 components), one assertion per AC, single-sourcing, mechanism-in-ADR, heading rather than AC-anchor cross-links, stable criterion numbering on splits, and an authoring checklist. Existing FRs were renamed only: Container/Containers to Components in FR-001/002/004/005/007, and Status led with Accepted, Proposed (FR-001/002, formerly Draft) or Mixed (FR-004/006/018, formerly Draft or bare prose with accepted and proposed parts), preserving all following text. Tradeoff: the template applies fully to new and substantially edited records; existing records keep their structure and were not given invented priorities, sources or empty sections, and existing AC-anchor links were not retargeted, since AC-3 requires guidance and AC-4 limits existing-record changes to renaming without changing normative content. Verified all 31 FR headers uniform with unique criterion IDs per record, 602 local links with 0 broken (GitHub slug rules), FR diffs confined to Status/Components lines, and git diff --check clean. The pre-existing unrelated TODO.md modification was left untouched. Documentation only; no implementation to test.

Correction: status wording was normalized in 12 records; FR-005 and FR-007 received only the Components field rename (14 FR files touched in total).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added an FR record template, hygiene rules and authoring checklist to docs/functional-requirements/README.md covering per-statement Accepted/Proposed/Mixed status, Priority, Source/rationale, the uniform Components field, separate Behavior/Open issues/Out of scope sections, size splitting triggers, one assertion per criterion, single-sourcing, mechanism in ADRs, and heading-based cross-links. Normalized existing FR headers only (Container(s) to Components in FR-001/002/004/005/007; status led with Accepted/Proposed/Mixed in 14 records) with no normative text changes. Evidence: all 31 FR headers uniform, unique criterion IDs per record, 602 local links and anchors resolve, git diff --check clean. Follow-up: parent TASK-3 remains open for review and closing now that all five subtasks are done; new records should adopt the full template including Priority and Source/rationale.

Correction: 12 records had status wording normalized and 2 further records only the Components rename.
<!-- SECTION:FINAL_SUMMARY:END -->
