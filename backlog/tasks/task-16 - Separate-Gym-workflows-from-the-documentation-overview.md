---
id: TASK-16
title: Separate Gym workflows from the documentation overview
status: Done
assignee:
  - '@codex'
created_date: '2026-12-19T16:47:23Z'
updated_date: '2026-12-19T16:49:11Z'
labels: []
dependencies: []
ordinal: 20400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Repeated acceptance criteria make the overview drift as requirements change.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Overview links to workflows, conventions, example and record indexes
- [x] #2 Review questions remain discoverable and internal links resolve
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
Extract the shared example and conventions, write goal-based workflows, move questions to indexes and check links and formatting.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kept ordinary sequences in workflows and linked to detailed rules to prevent drift. Reused the existing architecture index and context section.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Reduced README to 35 lines, extracted workflows, example and conventions, and relocated 36 review questions. Verified question coverage, heading links, nix fmt, git diff --check and offline lychee (zero errors). External links were outside the offline check.
<!-- SECTION:FINAL_SUMMARY:END -->
