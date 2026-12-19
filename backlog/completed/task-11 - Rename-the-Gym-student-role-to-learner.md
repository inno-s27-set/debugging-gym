---
id: TASK-11
title: Rename the Gym student role to learner
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T15:51:42Z'
updated_date: '2026-12-19T15:54:32Z'
labels: []
dependencies: []
references:
  - docs/README.md
  - docs/glossary.md
modified_files:
  - docs/README.md
  - docs/architecture/adr/ADR-002.md
  - docs/architecture/adr/ADR-004.md
  - docs/architecture/adr/ADR-005.md
  - docs/architecture/adr/ADR-006.md
  - docs/assumptions/README.md
  - docs/assumptions/asm/ASM-002.md
  - docs/assumptions/asm/ASM-003.md
  - docs/constraints/README.md
  - docs/constraints/con/CON-002.md
  - docs/constraints/con/CON-003.md
  - docs/context.md
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-002.md
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/fr/FR-004.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-007.md
  - docs/functional-requirements/fr/FR-008.md
  - docs/functional-requirements/fr/FR-009.md
  - docs/functional-requirements/fr/FR-010.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/functional-requirements/fr/FR-012.md
  - docs/functional-requirements/fr/FR-013.md
  - docs/functional-requirements/fr/FR-014.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/fr/FR-017.md
  - docs/functional-requirements/fr/FR-018.md
  - docs/functional-requirements/fr/FR-019.md
  - docs/functional-requirements/fr/FR-020.md
  - docs/functional-requirements/fr/FR-022.md
  - docs/functional-requirements/fr/FR-023.md
  - docs/functional-requirements/fr/FR-024.md
  - docs/functional-requirements/fr/FR-025.md
  - docs/functional-requirements/fr/FR-026.md
  - docs/functional-requirements/fr/FR-027.md
  - docs/functional-requirements/fr/FR-028.md
  - docs/functional-requirements/fr/FR-029.md
  - docs/functional-requirements/fr/FR-030.md
  - docs/functional-requirements/fr/FR-031.md
  - docs/glossary.md
  - docs/quality-requirements/qr/QR-001.md
  - docs/quality-requirements/qr/QR-002.md
  - docs/quality-requirements/qr/QR-003.md
type: docs
ordinal: 15400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Each SET student runs a Gym instance and can act as administrator, instructor or learner. The current overview uses learner for the person and student for the role, while other documents mix the terms. This makes it hard to tell which permissions come from owning the VM and which come from a Gym account.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The glossary and overview reserve student for SET participants and define learner as the Gym role that solves assigned exercises.
- [x] #2 Requirements, constraints, assumptions, architecture records and examples consistently distinguish SET students and their VMs from learner accounts and actions.
- [x] #3 Documented role identifiers and labels use learner consistently while preserving existing permissions and behavior.
- [x] #4 All links to the renamed role resolve and the offline link check passes.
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
1. Define the course participant and Gym role in the overview, context and glossary.
2. Update role references, examples and links throughout docs, reviewing VM ownership, deployment, local permissions and account actions separately.
3. Audit terminology and run formatting, offline links and diff checks.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reviewed course and account actions separately. Kept student for VM ownership, deployment and course work. Used learner for Gym permissions, submissions and the counting example. Local execution uses operating system permissions. Formatting and docs diff checks passed. Offline Lychee reported 653 successful, 14 excluded and zero errors. Unrelated existing TODO.md whitespace was left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Renamed the exercise-solving role to learner across Gym documentation and clarified how one SET student can try all three roles. Permissions remain unchanged. Terminology review, formatting and offline links passed. No follow-up required.
<!-- SECTION:FINAL_SUMMARY:END -->
