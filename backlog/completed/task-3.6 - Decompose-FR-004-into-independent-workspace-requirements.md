---
id: TASK-3.6
title: Decompose FR-004 into independent workspace requirements
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T20:55:14Z'
updated_date: '2026-12-19T20:58:36Z'
labels:
  - docs
dependencies: []
modified_files:
  - docs/functional-requirements/fr/FR-032.md
  - docs/functional-requirements/fr/FR-033.md
  - docs/functional-requirements/fr/FR-034.md
  - docs/functional-requirements/fr/FR-035.md
  - docs/functional-requirements/fr/FR-036.md
  - docs/functional-requirements/fr/FR-037.md
  - docs/functional-requirements/fr/FR-038.md
  - docs/functional-requirements/fr/FR-039.md
  - docs/functional-requirements/fr/FR-040.md
  - docs/functional-requirements/fr/FR-041.md
  - docs/functional-requirements/fr/FR-042.md
  - docs/functional-requirements/fr/FR-043.md
  - docs/assumptions/asm/ASM-003.md
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-004.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/glossary.md
  - docs/workflows.md
parent_task_id: TASK-3
type: docs
ordinal: 21400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
FR-004 bundles 69 criteria across download, recovery, configuration, testing and account changes, making individual workflows difficult to review.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-004 retains opening and reopening, with twelve focused records covering the remaining behavior.
- [x] #2 All 69 original criteria are mapped exactly once with their outcomes and priority preserved.
- [x] #3 Status, index and references match the new records and formatting and offline link checks pass.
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
Keep FR-004 IDs stable, extract FR-032 through FR-043 with local numbering and provenance, update links and index, compare all criteria against HEAD and run Nix checks.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kept AC-01 through AC-04 and AC-12 stable. FR-040 retains eleven checks to cover one confirmed version across preview, backup and write retries. The original note identified the workflows as accepted and no proposed clauses were marked, so all records use accepted and preserve must priority. The active index contains the review questions.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Split FR-004 into the opening workflow and FR-032 through FR-043. Compared all 69 criteria with HEAD after updating references and verified unique coverage and all 13 index entries. Nix formatting, git diff --check and offline Lychee passed with 715 successes and 14 exclusions. Documentation only, no runtime behavior tested.
<!-- SECTION:FINAL_SUMMARY:END -->
