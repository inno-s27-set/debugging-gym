---
id: TASK-3.4
title: Split secondary bundled FRs (FR-020, FR-015, FR-005, FR-016, FR-011)
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T14:12:25Z'
updated_date: '2026-12-18T14:50:02Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-020.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/fr/FR-011.md
modified_files:
  - docs/README.md
  - docs/architecture/adr/ADR-002.md
  - docs/architecture/adr/ADR-003.md
  - docs/architecture/adr/ADR-004.md
  - docs/architecture/adr/ADR-006.md
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-009.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/fr/FR-017.md
  - docs/functional-requirements/fr/FR-020.md
  - docs/functional-requirements/fr/FR-028.md
  - docs/functional-requirements/fr/FR-029.md
  - docs/functional-requirements/fr/FR-030.md
  - docs/functional-requirements/fr/FR-031.md
  - docs/quality-requirements/qr/QR-002.md
  - >-
    backlog/tasks/task-4 -
    Consider-automated-code-review-of-retained-submissions.md
parent_task_id: TASK-3
priority: medium
type: docs
ordinal: 7000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Four FRs each bundle two separable requirements with different triggers and risks. FR-020 (12 ACs): required lab initialization on ./lab deploy (idempotent once per lab, transactional, commit-unknown detection) versus optional ./lab seed sample data (seeded accounts, one-time password display, username-conflict atomicity) - the file already separates them under a heading. FR-015 (11 ACs): teacher inspection of submitted files versus CSV export with its ten-field contract. FR-005 (9 ACs): normal submit-saved-files path versus interrupted-submission recovery and attempt following (exactly-once acceptance lookup, no resubmission). FR-016 (9 ACs): registration and joining a group versus invitation-code lifecycle plus removal/rejoin blocking. FR-011 (8 ACs) additionally mixes exercise-format rules, runtime pinning and offline preparation; clarify which parts belong to CON-004 and QR-002 and keep only functional trigger-response behavior in the FR.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-020 is split into required lab initialization and optional sample seed requirements
- [x] #2 FR-015 is split into teacher inspection of submitted files and CSV export requirements
- [x] #3 FR-005 is split into submit-saved-files and interrupted-submission recovery requirements
- [x] #4 FR-016 is split into registration/join and group-code lifecycle plus removal/rejoin requirements
- [x] #5 FR-011 states only functional behavior; runtime-set constraints trace to CON-004 and offline measures to QR-002 without restating them
- [x] #6 No acceptance criterion is lost in any split; moved criteria are recorded in their successor FRs
- [x] #7 FR-015 possible-future code review section is moved out of the FR into its own backlog item or removed, leaving out-of-scope automated review stated in one line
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
1. FR-020: keep ID for required lab initialization (AC-01,05,06,07,08,09 retained unchanged); create FR-028 optional ./lab seed (moved AC-02,03,04,10,11,12 renumbered AC-01..06, Moved-here mapping). Empty-start/never-auto-seed bridge sentences go to FR-028 Behavior; required-init Behavior + transactional paras stay in FR-020 with link to FR-028.
2. FR-015: keep ID for CSV export (AC-01..09,11 retained; ten-field table and #csv-fields anchor stay - most ACs/links); create FR-029 teacher submitted-file inspection (moved AC-10 -> AC-01, plus inspection/retention/deactivation-access Behavior; access scoping links FR-015 AC-03 and FR-009 instead of restating). Remove Possible future code review section: one line in FR-029 (automated linter/LLM review outside first release, no external service) + new standalone backlog item preserving the moved rationale/cost example. Rejected keeping FR-015 for inspection: would retarget the CSV contract anchor/links carried by FR-003, QR-003, docs README for a 2-AC retained core.
3. FR-005: keep ID for normal submit-saved-files (AC-01..04); create FR-030 interrupted-submission recovery + attempt following (moved AC-05..09 -> AC-01..05; ADR-004 request-ID mechanism noted Proposed, behavior Accepted).
4. FR-016: keep ID for registration/join (AC-01,02,05,06,07 incl. CLI reset); create FR-031 invitation-code lifecycle + removal/rejoin (moved AC-03,04,08,09 -> AC-01..04).
5. FR-011: no new FR, no AC moved/retired. Rewrite Status/Behavior only: package-set definition traces to CON-004 and offline execution measures to QR-002 without restating; keep functional trigger-response (setup venv, reject unsupported metadata/hooks before executing, clean-env validation, record/check runtime identity, fresh container per check). All 8 ACs retained verbatim as functional evidence (AC-01/05 are trigger-response scenarios, normative measures stay in QR-002). Update ADR-002 accepted-scope pointer FR-011 -> CON-004.
6. Retarget inbound #ac/section links (docs/README, FR-003/009/017, ADR-002/003/004/006, handoff.md local); add FR-028..031 to functional index + docs review table; update sibling Traces lines.
7. Verify: AC audit vs HEAD for all five FRs (49 ACs: retained identical + moved bodies identical aside renumber/link, FR-011 8/8 retained), markdown link/anchor check over docs+handoff, grep stale anchors/restated boundary text, git diff --check. Record notes/modified files; finalize per task-finalization guide. No commit (TASK-3.1/3.3 precedent; pre-existing TODO.md untouched).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Split FR-020 (required init retained AC-01,05..09; FR-028 seed <- AC-02,03,04,10,11,12 as AC-01..06), FR-005 (normal submit retained AC-01..04; FR-030 recovery/following <- AC-05..09 as AC-01..05, ADR-004 request-ID noted Proposed), FR-016 (registration retained AC-01,02,05,06,07; FR-031 code lifecycle/removal <- AC-03,04,08,09 as AC-01..04). Decisions: (1) Renumbered moved ACs sequentially in successors per TASK-3.1/3.2/3.3 precedent, mapping in Moved-here lines; retained numbers unchanged (gaps), no stub headings. (2) FR-015 kept for CSV export (10 retained ACs; ten-field table/#csv-fields anchor and inbound links in FR-003/QR-003/docs README stay); FR-029 inspection <- AC-10 as AC-01, Behavior carries inspection/retention/deactivation sentences verbatim and links assignment scoping to FR-015 AC-03 and per-request checks to FR-009 instead of restating. Rejected keeping FR-015 for inspection: would retarget the CSV contract anchor/links for a 2-AC retained core; FR-026 (2 ACs) is the small-successor precedent. (3) FR-011: no AC moved/retired (8/8 verbatim); Status/Behavior rewritten to functional trigger-response only - package-set definition traces to CON-004, offline measures to QR-002, neither restated; dropped restatements 'Exercises require no additional services', 'Setup requires no tool or package downloads', 'require no image builds/registry access/package installation' (normative homes CON-004/QR-002/ADR-002; AC-01/05 kept as trigger-response scenarios). ADR-002 accepted-scope pointer retargeted FR-011 -> CON-004. (4) FR-015 Possible future code review section removed; one out-of-scope line in FR-029 Behavior, full rationale/cost example preserved in new TASK-4 (created per AC-7). (5) Empty-start bridge sentence kept in both FR-020/FR-028 as boundary fact; invented restart variant dropped.\n\nVerified: AC audit vs HEAD - 49/49 criteria preserved verbatim (whitespace-normalized) across FR-020/015/005/016/011 (6+10 retained/seed, 1 inspection, 4+5, 5+4, FR-011 8 retained); 598 local links (docs+handoff) 0 broken (GitHub-slug aware); no duplicate criterion IDs per document; FR index covers 001-031; no stale FR-020/015/005/016 moved anchors; git diff --check clean. Docs only - no Gym implementation to run. Pre-existing TODO.md change untouched; gitignored handoff.md retargeted locally.

Post-implementation review (independent re-audit vs HEAD): confirmed 49/49 ACs preserved verbatim and all moved anchors retargeted. Fixes applied: (1) restored FR-011 Behavior sentence 'Exercises require no additional services.', which had no home in CON-004, QR-002 or any AC; scoped FR-011 Status/Behavior QR-002 pointers to offline verification only (QR-002 does not cover setup/publication; those outcomes remain FR-011 AC-01/AC-05 evidence); (2) QR-002 Traces now points 'course runtime' to CON-004 and keeps FR-011 as exercise preparation; (3) restored FR-015 assignment-results trace in FR-009 and FR-017, whose records still mention teacher results after deactivation; (4) staged TASK-4, which was untracked and would have been lost by a commit of the staged set. Re-verified after fixes: AC audit 49/49, 601 local links 0 broken (docs+handoff, GitHub-slug aware), git diff --check clean. Pre-existing unstaged TODO.md and gitignored handoff.md left as-is (handoff retargeted locally).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-020, FR-015, FR-005 and FR-016 each slimmed to one requirement with successors FR-028 (optional ./lab seed, old AC-02..04,10..12), FR-029 (teacher submitted-file inspection, old FR-015 AC-10), FR-030 (interrupted-submission recovery and attempt following, old FR-005 AC-05..09) and FR-031 (invitation-code lifecycle and removal/rejoin, old FR-016 AC-03,04,08,09). FR-015 kept for CSV export (10 ACs, ten-field table) so the #csv-fields anchor and FR-003/QR-003 links stay; FR-029 links assignment scoping/access checks to FR-015 AC-03/FR-009. FR-011 clarified in place: package-set definition traces to CON-004 and offline measures to QR-002 without restatement, all 8 ACs retained. FR-015 future-review section removed to one out-of-scope line in FR-029 plus new TASK-4. Moved ACs renumbered sequentially with mapping in Moved-here lines; retained numbers unchanged; indexes, review table, ADR-002/003/004/006 and sibling links retargeted. Verification: AC audit 49/49 preserved vs HEAD, 598 local links 0 broken, unique criterion IDs, FR index 001-031 complete, git diff --check clean. Follow-ups: TASK-3.5 template/hygiene, TASK-4 future automated review decision. Docs only; no commit made (pre-existing TODO.md untouched).
<!-- SECTION:FINAL_SUMMARY:END -->
