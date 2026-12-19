---
id: TASK-3.3
title: Split FR-006 into authoring core, label gate and server validation gate
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T14:12:20Z'
updated_date: '2026-12-18T14:40:58Z'
labels:
  - docs
dependencies:
  - TASK-3.1
references:
  - docs/functional-requirements/fr/FR-006.md
modified_files:
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-026.md
  - docs/functional-requirements/fr/FR-027.md
  - docs/functional-requirements/fr/FR-023.md
  - docs/functional-requirements/fr/FR-010.md
  - docs/functional-requirements/fr/FR-007.md
  - docs/functional-requirements/fr/FR-021.md
  - docs/functional-requirements/fr/FR-022.md
  - docs/functional-requirements/README.md
  - docs/README.md
  - docs/architecture/adr/ADR-005.md
  - docs/quality-requirements/qr/QR-001.md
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
- [x] #1 FR-006 covers only create-validate-publish authoring behavior and links to the extracted requirements
- [x] #2 Hidden-test label review gate is a separate FR stating preview, advisory warnings, mandatory confirmation and server-side enforcement
- [x] #3 Server validation gate is stated once and FR-010 plus QR-001 reference it rather than restating the four-run matrix
- [x] #4 No FR-006 acceptance criterion is lost: every AC-01 to AC-24 is retained, moved (recorded in the successor FR) or explicitly retired with justification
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
1. Audit current FR-006 (post TASK-3.1/3.2: AC-01..16 expected) plus FR-021, FR-010, QR-001, indexes and inbound links; map every original AC-01..24 to retained/moved destination.
2. Create label-gate FR (next ID) from AC-13/14: preview exact student-facing text, advisory automated disclosure warnings, mandatory teacher confirmation even with no warnings, server requires confirmation for exact labels and invalidates on change. Create server-validation-gate FR (next ID) stating four-run matrix once: both suites twice per implementation, starter reproduces exactly declared failures incl >=1 visible, reference passes all, inconsistency blocks publication (AC-02,09,10,12 plus related server/memory statements); FR-010 and QR-001 reference it instead of restating.
3. Slim FR-006 to authoring/publishing core linking both gates + FR-021 scheduler; publication queueing/recovery AC-22..24 already in FR-021 per TASK-3.1 - record, do not re-move. Remove moved ACs, keep sequential renumbering precedent + moved-here traceability, no AC retired unless justified.
4. Retarget inbound #ac-* links in docs (ADR-002/004/005/006, FR-*, QR-*, constraints, README/indexes, handoff); add new FRs to functional-requirements index + docs/README review table.
5. Verify: AC audit 01..24 accounted, link/anchor check, grep stale FR-006 anchors/restated matrices, git diff --check; record notes/modified files and finalize per task-finalization guide. No commit unless precedent… (3.1 no commit, 3.2 committed c147d48 - check pattern)

Refined mapping (primary assertion for unlisted ACs): retain FR-006 AC-01,03,04,05,06,07,08 (create/validate-locally UX, publish authorization, runtime preparation, retry, revision result); FR-026 label gate <- AC-13,14; FR-027 validation gate <- AC-02 (task-listed, visible-failure rule at both stages), AC-09,10,12 (task-listed server scenarios), plus AC-11 (server rejects despite reported local success) and AC-16 (memory-terminated run incomplete, cannot satisfy declared failure); FR-023 AC-07 <- AC-15 (uniform limit across validation+submissions is FR-023/CON-018 primary assertion); AC-17..24 already FR-021 (TASK-3.1). FR-027 states matrix once for local (FR-010) and server (FR-006) stages; QR-001 Response/Measure reference it, concrete QRT scenarios stay. No AC retired.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Split FR-006 into core + FR-026 (label gate, old AC-13/14), FR-027 (validation gate, old AC-02,09,10,11,12,16) and FR-023 AC-07 (old AC-15). Decisions: (1) Renumbered moved ACs sequentially in successors per TASK-3.1/3.2 precedent, mapping in Moved-here lines; retained FR-006 numbers unchanged (gaps). Rejected stub AC headings. (2) FR-027 states the four-run matrix once for both stages - local via FR-010 and server via FR-006 - including QR-001 skip/setup-error incompleteness; FR-010 Behavior and QR-001 Response/Response-measure now reference FR-027 instead of restating it. Concrete stage scenarios (FR-010 AC-05/06, QR-001 QRT-01..04, FR-006 retained AC-01) stay as evidence, not normative restatement. (3) Unlisted ACs placed by primary assertion: AC-11 to FR-027 (server independently rejects a starter passing a declared failure despite reported local success), AC-16 to FR-027 (memory-terminated server run is incomplete and cannot satisfy a declared failure; limit itself in FR-023), AC-15 to FR-023 AC-07 (uniform limit across validation and submissions, teacher cannot override - FR-023/CON-018 assertion), AC-01/03 stay core (extension Validate report and edit-rerun loop). (4) Publication queueing/recovery AC-22..24 already in FR-021 from TASK-3.1 - not re-moved. (5) Accepted/Proposed per successor: FR-026 Accepted; FR-027 Accepted for matrix/blocking at both stages, numeric memory limit remains open in FR-023. No AC retired. Verified: AC audit vs HEAD FR-006 (16 ACs) - 7 retained identical in FR-006, 2+6+1 moved bodies identical in FR-026/027/023, plus AC-17..24 text present in FR-021 vs pre-split original = 24/24; 541 local links (docs+handoff) 0 broken; no stale FR-006#ac anchors; git diff --check clean. Docs only - no Gym implementation to run runtime checks. Pre-existing TODO.md change left untouched; handoff.md (gitignored) retargeted locally.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-006 slimmed to authoring/publishing core (7 retained ACs: AC-01,03-08; create from template, validate locally via FR-010/FR-027, teacher-only publish with runtime preparation, retry, revision ID/download). Created FR-026 hidden-test label gate (old AC-13/14: exact preview, advisory disclosure warnings, mandatory confirmation even with no warnings, server enforcement on exact labels) and FR-027 validation gate (old AC-02,09-12,16) stating the four-run matrix once for local and server stages; FR-010 Behavior and QR-001 Response/measure now reference FR-027 instead of restating it, concrete QRT/AC scenarios retained as stage evidence. Old AC-15 moved to FR-023 AC-07 (course-wide memory uniformity); AC-17..24 already in FR-021 from TASK-3.1, not re-moved. Renumbered successors sequentially with mapping in Moved-here lines; no AC retired or weakened. Indexes, review table and inbound links retargeted (FR-007/021/022/023, ADR-005, QR-001, docs README, local handoff). Verification: AC audit 24/24 (16 at HEAD identical in new homes + AC-17..24 in FR-021), 541 local links 0 broken, no stale FR-006#ac anchors, git diff --check clean. Follow-ups: TASK-3.4 splits secondary FRs, TASK-3.5 formalizes FR template. Docs only; no commit made (pre-existing TODO.md change untouched).
<!-- SECTION:FINAL_SUMMARY:END -->
