---
id: TASK-3.2
title: Split FR-003 into core verification and outcome requirements
status: To Do
assignee: []
created_date: '2026-12-18T14:12:15Z'
labels:
  - docs
dependencies:
  - TASK-3.1
references:
  - docs/functional-requirements/fr/FR-003.md
parent_task_id: TASK-3
priority: high
type: docs
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
FR-003 holds 40 acceptance criteria spanning queueing, execution environment, an eight-status taxonomy, hidden-test disclosure, timeouts, memory limits, infrastructure retry, duplicate delivery and error reporting. Keep FR-003 ID for the core (accept durably, run both suites in a fresh offline container against the saved snapshot, record Passed or Failed). Extract: hidden-test feedback and disclosure (labels, assertion versus exception category, skipped handling, no inputs or raw diagnostics; AC-07, AC-26, AC-29, AC-30); resource-limit outcomes (single shared 10-second timer across suites excluding queue time, confirmed memory-limit termination; AC-10 to AC-12, AC-28, AC-31, AC-32); infrastructure retry and idempotency (one priority retry for container-start failure or worker crash only, duplicate deliveries ignored, original attempt ID/time/snapshot preserved; AC-04, AC-08, AC-09, AC-13 to AC-16, AC-23, AC-24); verification-error reporting (missing or malformed report, no counts, no retry, explanation plus reference ID; AC-17, AC-18, AC-27). Queue ordering moves to the scheduler FR from TASK-3.1. Note the result protocol in ADR-005 is still proposed, so state Accepted versus Proposed per statement in the extracted FRs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 FR-003 covers only the core accept-run-record behavior and links to the extracted requirements
- [ ] #2 Separate FRs exist for hidden-test feedback, resource-limit outcomes, infrastructure retry/idempotency and verification-error reporting, each with its own acceptance criteria
- [ ] #3 The eight-status taxonomy and its pending-no-counts rule are stated once and referenced by FR-015 and FR-005
- [ ] #4 No FR-003 acceptance criterion is lost: every AC-01 to AC-40 is either retained, moved (recorded in the successor FR) or explicitly retired with justification
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
