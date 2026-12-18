---
id: TASK-10.4
title: Adopt frontmatter in ADR records
status: To Do
assignee:
  - '@opencode'
created_date: '2026-12-18T17:07:08Z'
labels:
  - docs
  - frontmatter
dependencies: []
references:
  - docs/architecture/README.md
  - docs/architecture/adr
  - docs/functional-requirements/README.md
parent_task_id: TASK-10
priority: medium
type: docs
ordinal: 14400
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ADR records carry status as bold Accepted/Proposed lead paragraphs under the title instead of a header list. Add YAML frontmatter before the title holding status (accepted/proposed/mixed/superseded), a folded status_note summarising which parts are accepted and which proposed (always for mixed records, omitted when the status covers the whole record), and a successor list required when superseded. The lead paragraphs stay in the body as per-statement labels, following the FR mixed-record rule, so no substantive prose moves into YAML. Add a record template section to docs/architecture/README.md and a Status column to its Active index mirroring the frontmatter. Leave body text including the lead paragraphs unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 All 6 ADR records carry the frontmatter schema with status mirroring their lead paragraphs and no duplicated header fields beyond the retained body labels
- [ ] #2 Architecture README template describes the schema and its Active index Status column matches the frontmatter
- [ ] #3 Body including lead paragraphs is unchanged for every ADR record
- [ ] #4 nix fmt passes without altering the frontmatter and offline lychee passes
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
