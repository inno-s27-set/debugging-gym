---
id: TASK-7
title: Update FR record template for frontmatter
status: To Do
assignee:
  - '@opencode'
created_date: '2026-12-18T15:42:33Z'
labels:
  - docs
  - frontmatter
dependencies:
  - TASK-6
references:
  - docs/functional-requirements/README.md
priority: medium
type: docs
ordinal: 11000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The FR template in docs/functional-requirements/README.md (added by TASK-3.5) defines a bold header list. Replace it with the frontmatter schema piloted on FR-003: snake_case keys in the fixed order status, priority, status_note, components, traces_to, successor; strings for status (accepted/proposed/mixed/superseded), MoSCoW priority (must/should/could/wont for the first SET offering, replacing High/Medium/Low) and status_note; lists for components, traces_to (Markdown-link strings) and successor. status_note is a folded string required when the status does not cover the whole record, uses Markdown links instead of bare identifiers, and is omitted when the status covers everything; successor is required when superseded. Optional fields are omitted rather than left empty. Source/rationale becomes a body section before Behavior and Moved lines stay in the body under the title. Component names remain verbatim pending the architecture glossary.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Template skeleton and field guidance describe the frontmatter schema, field order, types and MoSCoW values
- [ ] #2 Guidance requires linked status_note where needed and successor for superseded records, with empty optional fields omitted
- [ ] #3 Hygiene checklist and Active index updated for frontmatter (including Status and Priority columns)
- [ ] #4 docs/functional-requirements/README.md passes nix fmt and offline lychee
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
