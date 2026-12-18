---
id: TASK-3.4
title: Split secondary bundled FRs (FR-020, FR-015, FR-005, FR-016, FR-011)
status: To Do
assignee: []
created_date: '2026-12-18T14:12:25Z'
updated_date: '2026-12-18T14:12:47Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-020.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/fr/FR-011.md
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
- [ ] #1 FR-020 is split into required lab initialization and optional sample seed requirements
- [ ] #2 FR-015 is split into teacher inspection of submitted files and CSV export requirements
- [ ] #3 FR-005 is split into submit-saved-files and interrupted-submission recovery requirements
- [ ] #4 FR-016 is split into registration/join and group-code lifecycle plus removal/rejoin requirements
- [ ] #5 FR-011 states only functional behavior; runtime-set constraints trace to CON-004 and offline measures to QR-002 without restating them
- [ ] #6 No acceptance criterion is lost in any split; moved criteria are recorded in their successor FRs
- [ ] #7 FR-015 possible-future code review section is moved out of the FR into its own backlog item or removed, leaving out-of-scope automated review stated in one line
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
