---
id: TASK-17
title: Clarify remaining functional requirement boundaries
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:10Z'
updated_date: '2026-12-19T21:59:42Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/README.md
modified_files:
  - docs/architecture/adr/ADR-001.md
  - docs/architecture/adr/ADR-004.md
  - docs/architecture/adr/ADR-005.md
  - docs/architecture/adr/ADR-006.md
  - docs/assumptions/asm/ASM-003.md
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-008.md
  - docs/functional-requirements/fr/FR-009.md
  - docs/functional-requirements/fr/FR-010.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/functional-requirements/fr/FR-012.md
  - docs/functional-requirements/fr/FR-014.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/fr/FR-017.md
  - docs/functional-requirements/fr/FR-018.md
  - docs/functional-requirements/fr/FR-019.md
  - docs/functional-requirements/fr/FR-023.md
  - docs/functional-requirements/fr/FR-025.md
  - docs/functional-requirements/fr/FR-027.md
  - docs/functional-requirements/fr/FR-028.md
  - docs/functional-requirements/fr/FR-029.md
  - docs/functional-requirements/fr/FR-031.md
  - docs/functional-requirements/fr/FR-032.md
  - docs/functional-requirements/fr/FR-035.md
  - docs/functional-requirements/fr/FR-037.md
  - docs/functional-requirements/fr/FR-038.md
  - docs/functional-requirements/fr/FR-039.md
  - docs/functional-requirements/fr/FR-042.md
  - docs/functional-requirements/fr/FR-048.md
  - docs/functional-requirements/fr/FR-050.md
  - docs/functional-requirements/fr/FR-053.md
  - docs/functional-requirements/fr/FR-054.md
  - docs/functional-requirements/fr/FR-057.md
  - docs/functional-requirements/fr/FR-060.md
  - docs/functional-requirements/fr/FR-062.md
  - docs/functional-requirements/fr/FR-064.md
  - docs/functional-requirements/fr/FR-066.md
  - docs/functional-requirements/fr/FR-067.md
  - docs/functional-requirements/fr/FR-068.md
  - docs/functional-requirements/fr/FR-069.md
  - docs/functional-requirements/fr/FR-070.md
  - docs/functional-requirements/fr/FR-071.md
  - docs/functional-requirements/fr/FR-072.md
  - docs/functional-requirements/fr/FR-073.md
  - docs/functional-requirements/fr/FR-074.md
  - docs/functional-requirements/fr/FR-075.md
  - docs/functional-requirements/fr/FR-076.md
  - docs/functional-requirements/fr/FR-077.md
  - docs/functional-requirements/fr/FR-078.md
  - docs/functional-requirements/fr/FR-079.md
  - docs/functional-requirements/fr/FR-080.md
  - docs/functional-requirements/fr/FR-081.md
  - docs/glossary.md
  - docs/quality-requirements/qr/QR-001.md
  - docs/quality-requirements/qr/QR-004.md
  - docs/workflows.md
priority: high
type: docs
ordinal: 36400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
After TASK-3, several short records still combine independent user actions. Others cover multiple cases of one guarantee. Apply the FR hygiene rules to distinguish the two while preserving the documented behavior.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The six split candidates have clear owners for each independent behavior.
- [x] #2 Each of the six borderline cases has a documented decision based on triggers, outcomes and recovery.
- [x] #3 FR-031 has independently testable invitation code criteria.
- [x] #4 The FR index, metadata and inbound links agree with the resulting records and all original scenarios retain their status and coverage.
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
Process 17.1 through 17.13 in order. Review each change against the original scenarios and inbound references, then audit the complete index, metadata and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reviewed each scenario against its new owner. Corrected the history link in FR-069 to FR-072 because FR-030 covers interrupted submissions. Formatting and offline checks passed. Existing open resource limits remain unresolved.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed all 13 subtasks. Added FR-066 through FR-081 for independent actions, outcomes and recovery paths. Kept the shared memory policy in CON-018 and split invitation behavior into five checks. Verified all 81 index rows and inherited statuses and priorities, 278 FR fragment links and all child criteria. Offline Lychee reported zero errors with 14 exclusions. No product decisions changed.
<!-- SECTION:FINAL_SUMMARY:END -->
