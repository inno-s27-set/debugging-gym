---
id: TASK-3
title: Decompose oversized functional requirements
status: To Do
assignee: []
created_date: '2026-12-18T14:12:00Z'
updated_date: '2026-12-18T15:19:47Z'
labels:
  - docs
dependencies: []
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
- [ ] #1 A shared VM-wide verification scheduler requirement exists and both submission verification and publication validation link to it without restating queue rules
- [ ] #2 FR-003 is split into a core verification requirement plus separate hidden-test feedback, resource-limit outcome, retry/idempotency and verification-error requirements
- [ ] #3 FR-006 is split into an authoring/publishing core plus separate hidden-test label review and server validation gate requirements
- [ ] #4 FR-020, FR-015, FR-005 and FR-016 no longer bundle separable requirements; FR-011 boundary against CON-004 and QR-002 is clarified
- [ ] #5 Every split states its Accepted versus Proposed status per statement, and no acceptance criterion is lost or weakened in a split
- [ ] #6 docs/functional-requirements/README.md, docs/README.md review table and all cross-links resolve to the new records
- [ ] #7 Changed files are formatted: `nix fmt` run at the repository root after the last edit and `nix develop --command lychee --offline .` passes with no errors
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
