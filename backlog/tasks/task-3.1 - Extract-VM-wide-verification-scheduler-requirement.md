---
id: TASK-3.1
title: Extract VM-wide verification scheduler requirement
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T14:12:09Z'
updated_date: '2026-12-18T14:18:41Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-006.md
modified_files:
  - docs/functional-requirements/fr/FR-021.md
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/README.md
  - docs/README.md
  - docs/architecture/adr/ADR-004.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 4000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Queue order is currently specified twice and circularly: FR-003 AC-33 to AC-35 define ordering against publication validation in FR-006, while FR-006 AC-17 to AC-21 define the same ordering against submission checks and retries in FR-003. Extract one shared scheduler requirement (next FR ID) covering single-flight execution on one VM, FIFO arrival order for initial checks, atomic reservation of all four publication validation runs, persistence of queued work and position across VM restart, and retry priority. FR-003 and FR-006 then link to it. Do this first because the FR-003 and FR-006 splits depend on it.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 New scheduler FR states single-flight, FIFO, publication reservation, restart persistence and retry priority in one place
- [x] #2 FR-003 and FR-006 contain no restated queue rules, only links to the scheduler FR
- [x] #3 Scheduler FR acceptance criteria preserve the ordering outcomes of FR-003 AC-34, AC-35 and FR-006 AC-17 to AC-21 without weakening them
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
1. Create FR-021 VM-wide verification scheduler (existing FR style, Components field, per-statement Accepted/Proposed status) single-sourcing single-flight, FIFO, atomic publication reservation, disconnect/restart persistence, retry priority. Preserve verbatim-adapted scenarios: FR-003 AC-33/34/35 and FR-006 AC-17..21 (TASK-3.1 AC-3), plus FR-006 AC-22/23/24 folded in early per AC-1 persistence + AC-2 no-restatement (destination already assigned to scheduler in TASK-3.3; documented deviation).
2. FR-003: replace queue Behavior + retry-priority sentences with FR-021 link; remove AC-33..35 (moved); retained AC numbers unchanged; add moved-to traceability note. FR-003 AC-20/22/23/24 stay until TASK-3.2 per its mapping (AC-23/24 to retry FR).
3. FR-006: replace queue/reservation/disconnect/restart Behavior with FR-021 link; remove AC-17..24 (moved); retained AC-01..16 unchanged; server-validation matrix/memory rules stay until TASK-3.3.
4. Retarget inbound #ac-* links in docs/README.md and ADR-004 to FR-021 ACs; add FR-021 to functional-requirements/README.md index and docs/README.md review table.
5. Verify: AC-by-AC mapping (40+24 preserved, none weakened), markdown link/anchor check over docs/, grep FR-003/FR-006 for restated queue rules, git diff --check. Record notes/modified files; finalize per task-finalization guide.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created FR-021 as the single source for VM scheduling. Decisions: (1) Moved FR-003 AC-33..35 and FR-006 AC-17..24 here (11 ACs); FR-006 AC-22..24 and FR-003 AC-33 go beyond TASK-3.1 AC-3 minimum because AC-1 requires restart/disconnect persistence stated once and AC-2 forbids restated queue rules in FR-006 - their destination was already the scheduler per TASK-3.3, so folded in early and recorded as moved here; TASK-3.3 should not re-move them. (2) Rejected stub AC headings in FR-003/FR-006: deleted moved ACs, retargeted 11 inbound #ac-* links in docs/README.md and ADR-004 to FR-021, kept all retained AC numbers unchanged (gap FR-003 AC-33..35). (3) ADR-004 prose retained as mechanism rationale (why FIFO/reservation) with links retargeted; normative rule now FR-021. (4) FR-003 retained AC-20/22/23/24 still contain queue-adjacent scenarios; per TASK-3.2 mapping they relocate to core/retry FRs there - scheduler Behavior is the normative source now, interim overlap disclosed. Verified: moved AC bodies text-identical to HEAD (link targets aside), retained ACs identical, 64 ACs before/after, 392 local links 0 broken, git diff --check clean, grep shows FR-003/FR-006 queue text only in link sentences.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-021 (Schedule verification work on one VM) now single-sources single-flight, FIFO, atomic four-run publication reservation, disconnect/restart persistence, retry priority and publication crash recovery. FR-003 AC-33..35 and FR-006 AC-17..24 moved verbatim; FR-003 (37 ACs) and FR-006 (16 ACs) link to FR-021 instead of restating queue rules; indexes and ADR-004/README links retargeted. Verification: AC audit 64/64 preserved with retained bodies identical, 392 markdown links 0 broken, git diff --check clean. Follow-ups: TASK-3.2 relocates FR-003 AC-20/22/23/24; TASK-3.3 splits FR-006 label/server gates (AC-17..24 already moved here) and TASK-3.5 formalizes the template. Docs only; no commit made.
<!-- SECTION:FINAL_SUMMARY:END -->
