---
id: TASK-3.2
title: Split FR-003 into core verification and outcome requirements
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T14:12:15Z'
updated_date: '2026-12-18T14:35:00Z'
labels:
  - docs
dependencies:
  - TASK-3.1
references:
  - docs/functional-requirements/fr/FR-003.md
modified_files:
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-022.md
  - docs/functional-requirements/fr/FR-023.md
  - docs/functional-requirements/fr/FR-024.md
  - docs/functional-requirements/fr/FR-025.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/functional-requirements/fr/FR-013.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-021.md
  - docs/functional-requirements/README.md
  - docs/README.md
  - docs/architecture/adr/ADR-002.md
  - docs/architecture/adr/ADR-004.md
  - docs/architecture/adr/ADR-005.md
  - docs/quality-requirements/qr/QR-003.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
FR-003 holds 40 acceptance criteria spanning queueing, execution environment, an eight-status taxonomy, hidden-test disclosure, timeouts, memory limits, infrastructure retry, duplicate delivery and error reporting. Keep FR-003 ID for the core (accept durably, run both suites in a fresh offline container against the saved snapshot, record Passed or Failed). Extract: hidden-test feedback and disclosure (labels, assertion versus exception category, skipped handling, no inputs or raw diagnostics; AC-07, AC-26, AC-29, AC-30); resource-limit outcomes (single shared 10-second timer across suites excluding queue time, confirmed memory-limit termination; AC-10 to AC-12, AC-28, AC-31, AC-32); infrastructure retry and idempotency (one priority retry for container-start failure or worker crash only, duplicate deliveries ignored, original attempt ID/time/snapshot preserved; AC-04, AC-08, AC-09, AC-13 to AC-16, AC-23, AC-24); verification-error reporting (missing or malformed report, no counts, no retry, explanation plus reference ID; AC-17, AC-18, AC-27). Queue ordering moves to the scheduler FR from TASK-3.1. Note the result protocol in ADR-005 is still proposed, so state Accepted versus Proposed per statement in the extracted FRs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-003 covers only the core accept-run-record behavior and links to the extracted requirements
- [x] #2 Separate FRs exist for hidden-test feedback, resource-limit outcomes, infrastructure retry/idempotency and verification-error reporting, each with its own acceptance criteria
- [x] #3 The eight-status taxonomy and its pending-no-counts rule are stated once and referenced by FR-015 and FR-005
- [x] #4 No FR-003 acceptance criterion is lost: every AC-01 to AC-40 is either retained, moved (recorded in the successor FR) or explicitly retired with justification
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
1. Create FR-022 hidden-test feedback (FR-003 AC-07,26,29,30), FR-023 resource-limit outcomes (AC-10..12,28,31,32), FR-024 infrastructure retry/idempotency (AC-04,08,09,13..16,23,24,39) and FR-025 verification-error reporting (AC-17,18,27): move Behavior + AC bodies (renumbered sequentially per TASK-3.1 precedent, mapping recorded in each Moved-here line), state Accepted vs Proposed per statement (ADR-005 bounded result protocol proposed).
2. Slim FR-003 to core accept-run-record: durable/rolled-back acceptance, fresh offline both-suites run vs saved snapshot, Passed/Failed, retention AC-36..38 cluster, eight-status taxonomy + pending-no-counts stated once here, auto-refresh AC-40. Retained ACs: 01,02,03,05,06,19,20,21,22,25,36,37,38,40 (numbers unchanged); moved-to traceability note incl. AC-33..35 already in FR-021. No AC retired.
3. Retarget inbound links from moved ACs/sections in docs/README.md, FR-005, FR-006, FR-011, FR-013, FR-015, ADR-002, ADR-004, ADR-005, QR-003, FR-021 retry references and handoff FR-003 links; add taxonomy reference in FR-005 (FR-015 already links #verification-status).
4. Add FR-022..025 to functional-requirements index and docs/README review table; update prose that restated moved rules to link successors instead.
5. Verify: AC audit 01..40 accounted (14 retained + 23 moved here + 3 in FR-021), moved bodies preserved aside link/renumber changes, local markdown link/anchor check, grep for stale FR-003#ac anchors/headings, git diff --check. Record notes/modified files; finalize per task-finalization guide. No commit (TASK-3.1 precedent).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Split FR-003 into core + FR-022 (hidden-test feedback, old AC-07/26/29/30), FR-023 (resource limits, AC-10..12/28/31/32), FR-024 (retry/idempotency, AC-04/08/09/13..16/23/24/39) and FR-025 (verification errors, AC-17/18/27). Decisions: (1) Renumbered moved ACs sequentially in each successor per TASK-3.1 precedent, mapping recorded in Moved-here lines; retained FR-003 numbers unchanged (gaps where ACs moved out). Rejected stub AC headings. (2) Taxonomy stays in FR-003 as the single statement of the eight labels + pending-no-counts; successors define when their label applies and link back; FR-015 already linked it, FR-005 gained an explicit reference. (3) Unlisted ACs placed by primary assertion: AC-20/22 stay core as durable-acceptance scenarios (restart persistence; accept B while A runs, cooldown from acceptance) with queue position itself in FR-021; AC-25 stays core (shared-interpreter execution); AC-36..38 stay together as the retention cluster; AC-39 to FR-024 (Retrying display), AC-40 stays core (attempt-view following, keeps FR-005 link). (4) Accepted/Proposed stated per successor: feedback/resource/retry/error outcomes Accepted; ADR-005 bounded result protocol Proposed (FR-022 AC-02 keeps '(proposed)', FR-025 report-rejection mechanism, FR-024 ADR-004 claim mechanism noted as proposed mechanism only). Numeric memory limit and CPU/process limits remain open in FR-023. (5) No AC retired. Verified: AC audit vs HEAD FR-003 - all 37 ACs present at HEAD accounted (14 retained identical, 23 moved bodies identical aside from 3 cross-link adaptations), plus AC-33..35 already in FR-021 = 40/40; 502 local links 0 broken (baseline 8 broken, all stale handoff.md links from TASK-3.1 - handoff.md is gitignored/local, its FR-003/FR-006 citations retargeted to FR-021/FR-022/FR-023/FR-025); grep shows no stale FR-003 AC/section anchors; git diff --check clean. Docs only - no Gym implementation exists to run runtime checks. Pre-existing TODO.md change in this repo left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-003 slimmed to the core accept-run-record requirement (14 retained ACs: durable/rolled-back acceptance, fresh offline both-suites run against the saved snapshot, Passed/Failed, retention, eight-status taxonomy stated once here, auto-refresh). Created FR-022 hidden-test feedback (4 ACs), FR-023 resource-limit outcomes (6 ACs), FR-024 infrastructure retry/idempotency (10 ACs) and FR-025 verification-error reporting (3 ACs), each with per-statement Accepted/Proposed status (ADR-005 bounded result protocol remains Proposed) and moved AC bodies preserved under sequential renumbering. Indexes, review table and all inbound links retargeted (FR-005/006/011/013/015/021, ADR-002/004/005, QR-003, docs README); FR-005 now references the taxonomy explicitly. Verification: AC audit 40/40 accounted (14 retained + 23 moved here + AC-33..35 in FR-021 from TASK-3.1), none retired or weakened; 502 local links 0 broken; git diff --check clean. Follow-ups: TASK-3.3 splits FR-006 (its AC-15 memory link now targets FR-023), TASK-3.5 formalizes the FR template. Docs only; no commit made (pre-existing TODO.md change untouched).
<!-- SECTION:FINAL_SUMMARY:END -->
