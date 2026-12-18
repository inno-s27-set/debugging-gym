---
id: TASK-1
title: Make Gym design records self-contained
status: Done
assignee:
  - '@codex'
created_date: '2026-12-18T07:41:52Z'
updated_date: '2026-12-18T11:54:55Z'
labels: []
dependencies: []
modified_files:
  - TODO.md
  - docs/README.md
  - docs/architecture/README.md
  - docs/architecture/adr/ADR-002.md
  - docs/architecture/adr/ADR-003.md
  - docs/architecture/adr/ADR-004.md
  - docs/architecture/adr/ADR-005.md
  - docs/constraints/README.md
  - docs/constraints/con/CON-001.md
  - docs/constraints/con/CON-002.md
  - docs/constraints/con/CON-003.md
  - docs/constraints/con/CON-004.md
  - docs/constraints/con/CON-005.md
  - docs/constraints/con/CON-006.md
  - docs/constraints/con/CON-007.md
  - docs/constraints/con/CON-008.md
  - docs/constraints/con/CON-009.md
  - docs/constraints/con/CON-011.md
  - docs/constraints/con/CON-018.md
  - docs/context.md
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-001.md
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
  - docs/quality-requirements/qr/QR-001.md
  - docs/quality-requirements/qr/QR-002.md
  - docs/quality-requirements/qr/QR-003.md
  - docs/architecture/adr/ADR-006.md
type: docs
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A standalone checkout loses course context and inherited product decisions can conflict with SET requirements.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 All relative documentation links resolve within the Gym and no specification relies on Team OK
- [x] #2 Local records preserve deployment, VM and session rationale and distinguish accepted choices from proposals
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
Map inherited references to existing Gym requirements and constraints, port the cookie ADR, preserve revision-specific VM evidence, then check standalone links and anchors.

Review the local deployment and session records against the course decisions, restore missing rationale and checks, and validate standalone links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kept relevant facts with each choice and pinned VM evidence to avoid changing the historical baseline. Preserved SET-specific test visibility and unittest requirements. Updated the ignored local handoff separately.

Review clarified SSH and HTTPS roles, separated proposed script packaging from required deployment behavior, restored the source build tradeoff and explained sandbox certificate trust. The teacher access check uses FR-009 AC-06.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Localized design records and added ADR-006. Verified 442 relative links including 185 fragments across Markdown and the local handoff, five pinned VM paths in Git, absence of Team OK dependencies in docs and whitespace. Runtime checks do not apply to documentation. Session storage and extension credentials remain proposed or open.
<!-- SECTION:FINAL_SUMMARY:END -->
