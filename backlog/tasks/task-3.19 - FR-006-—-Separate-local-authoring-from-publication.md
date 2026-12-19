---
id: TASK-3.19
title: FR-006 — Separate local authoring from publication
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:35:30Z'
updated_date: '2026-12-19T21:45:17Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-006.md
modified_files:
  - docs/workflows.md
  - docs/glossary.md
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-002.md
  - docs/quality-requirements/qr/QR-001.md
  - docs/functional-requirements/fr/FR-026.md
  - docs/functional-requirements/fr/FR-007.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-010.md
  - docs/functional-requirements/fr/FR-065.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/functional-requirements/fr/FR-021.md
  - docs/functional-requirements/fr/FR-018.md
  - docs/functional-requirements/fr/FR-027.md
parent_task_id: TASK-3
priority: low
type: docs
ordinal: 34400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Local preparation and server publication have different actors and failure conditions. The mixed header conflicts with the explicit acceptance of settings in FR-006 and FR-039.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 FR-006 retains authoring and local validation with links to FR-010.
- [x] #2 Publication authorization, revision delivery and recovery have a distinct owner linked to FR-026 and FR-027. Preserve the explicitly accepted settings behavior recorded in ebd15c6.
- [x] #3 All original FR-006 scenarios and decision statuses remain traceable. Index entries and incoming links point to the correct records and criteria.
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
Separate local validation from publishing. Preserve the explicit settings decision in ebd15c6 and FR-039. Check scenario coverage, index entries and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Original FR-006 criteria grouped by destination in new order. FR-006 receives 1, 2, 3. FR-065 receives 4, 5, 6, 7, 8. Split publication from local authoring. Corrected the stale proposed-settings wording using ebd15c6, FR-039 and the explicit FR-006 status note. Both records keep settings accepted.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Split publication from local authoring. Corrected the stale proposed-settings wording using ebd15c6, FR-039 and the explicit FR-006 status note. Both records keep settings accepted. Verified the index and scenario coverage. Nix formatting and offline Lychee checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
