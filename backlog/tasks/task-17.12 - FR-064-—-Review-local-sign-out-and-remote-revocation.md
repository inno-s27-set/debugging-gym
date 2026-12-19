---
id: TASK-17.12
title: FR-064 — Review local sign-out and remote revocation
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T21:49:51Z'
updated_date: '2026-12-19T21:58:41Z'
labels:
  - docs
dependencies: []
references:
  - docs/functional-requirements/fr/FR-064.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/README.md
  - docs/architecture/adr/ADR-006.md
  - docs/functional-requirements/fr/FR-064.md
  - docs/functional-requirements/fr/FR-081.md
  - docs/functional-requirements/fr/FR-018.md
  - docs/functional-requirements/fr/FR-050.md
parent_task_id: TASK-17
priority: low
type: docs
ordinal: 48400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users can end a local session or revoke a different installation through the browser.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Evaluate separate triggers against the guarantee of independent installation sessions.
- [x] #2 Preserve session listing, isolated sign-out and revocation, and links to account-wide invalidation.
- [x] #3 Document the decision in Source and rationale using the FR hygiene rules. Split only where independent behavior warrants it.
- [x] #4 Preserve scenario coverage and decision status, and keep the FR index and affected links current.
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
Compare local sign-out and remote session selection against installation isolation and account-wide invalidation. Verify original scenarios, index and links.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FR-064 covers independent installation sessions and local sign-out. FR-081 handles browser selection and remote revocation because access to the installation is unnecessary and recovery starts on its next request. Both link to account-wide invalidation. Verified scenario coverage, index metadata, nix fmt and offline lychee.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FR-064 covers independent installation sessions and local sign-out. FR-081 handles browser selection and remote revocation because access to the installation is unnecessary and recovery starts on its next request. Both link to account-wide invalidation. Formatting, metadata and offline link checks passed.
<!-- SECTION:FINAL_SUMMARY:END -->
