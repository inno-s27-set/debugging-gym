---
id: TASK-3
title: Decompose oversized functional requirements
status: Done
assignee:
  - '@codex'
created_date: '2026-12-18T14:12:00Z'
updated_date: '2026-12-19T21:47:05Z'
labels:
  - docs
dependencies: []
modified_files:
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-021.md
  - docs/functional-requirements/fr/FR-024.md
  - docs/functional-requirements/fr/FR-030.md
  - docs/functional-requirements/fr/FR-058.md
  - docs/functional-requirements/fr/FR-059.md
  - docs/functional-requirements/fr/FR-065.md
priority: high
type: docs
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
FR-003 (40 acceptance criteria, 303 lines) and FR-006 (24 ACs, 161 lines) are epics rather than single requirements: they mix several actors, components and failure policies, so they cannot be estimated, assigned or verified independently. They also depend on each other normatively (FR-003 AC-33 to AC-35 versus FR-006 AC-17 to AC-21), which hides a missing shared requirement for VM-wide verification scheduling. Secondary FRs (FR-020, FR-015, FR-005, FR-016, FR-011) each contain two separable requirements. Split along the seams already present as headings, keep existing FR IDs stable, and single-source duplicated rules (queue order, memory limit, validation matrix, snapshot retention) instead of restating them.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A shared VM-wide verification scheduler requirement exists and both submission verification and publication validation link to it without restating queue rules
- [x] #2 FR-003 is split into a core verification requirement plus separate hidden-test feedback, resource-limit outcome, retry/idempotency and verification-error requirements
- [x] #3 FR-006 is split into an authoring/publishing core plus separate hidden-test label review and server validation gate requirements
- [x] #4 FR-020, FR-015, FR-005 and FR-016 no longer bundle separable requirements; FR-011 boundary against CON-004 and QR-002 is clarified
- [x] #5 Every split states its Accepted versus Proposed status per statement, and no acceptance criterion is lost or weakened in a split
- [x] #6 docs/functional-requirements/README.md, docs/README.md review table and all cross-links resolve to the new records
- [x] #7 Changed files are formatted: `nix fmt` run at the repository root after the last edit and `nix develop --command lychee --offline .` passes with no errors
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
Verify all child outcomes, reconcile metadata with the index, check original scenarios and refresh local handoff references. Validate the full documentation set.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
All 20 children are complete. FR-021 owns VM scheduling. FR-003 and FR-065 link to it, and FR-058 covers publication recovery. FR-022 through FR-027 separate verification outcomes and publication gates. The original secondary splits and Python boundaries are intact. FR-040 keeps the confirmation and backup guarantee together. FR-006 and FR-059 now have explicit status_note fields. FR-024 and FR-030 distinguish accepted outcomes from proposed mechanisms. The documentation overview links to the single FR index.

Compared 295 criteria against 161d031. After normalizing links and whitespace, 291 match verbatim. Reviewed the four remaining criteria for group selection and interrupted submission references. Parsed all 65 YAML headers and compared status, priority and components against the index. Nix formatting passed. Offline Lychee reported 875 successful checks, 14 excluded and zero errors. Verified 158 local handoff links separately. No runtime implementation is in scope.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed the decomposition and verified all 295 criteria across 65 records. The new ownership guidance covers shared rules, independent triggers, recovery and edge cases. Formatting, offline links and index checks passed. These requirements still need implementation trials.
<!-- SECTION:FINAL_SUMMARY:END -->
