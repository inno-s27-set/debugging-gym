---
id: TASK-13
title: Focus ADR-003 on Compose deployment
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T16:25:46Z'
updated_date: '2026-12-19T16:26:44Z'
labels: []
dependencies: []
modified_files:
  - docs/README.md
  - docs/architecture/README.md
  - docs/architecture/adr/ADR-003.md
  - docs/constraints/README.md
  - docs/constraints/con/CON-006.md
  - docs/quality-requirements/qr/QR-003.md
ordinal: 17400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The current Gym proposal duplicates image provisioning owned by lab-vms.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 ADR-003 describes preloaded and pullable images and deployment from source.
- [x] #2 Linked documentation reflects the revised scope and passes offline link checks.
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
Revise ADR-003 and direct references, format and check links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Image preparation belongs to lab-vms. The Gym uses versioned references so published services can also be pulled outside class. No runtime changes or deployment tests.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Focused ADR-003 and related references on Compose deployment. Unpublished bases still need local preparation outside course VMs. nix fmt, offline lychee (zero errors) and git diff --check passed.
<!-- SECTION:FINAL_SUMMARY:END -->
