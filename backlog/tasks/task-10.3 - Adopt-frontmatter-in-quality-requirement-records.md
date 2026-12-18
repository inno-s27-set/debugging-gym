---
id: TASK-10.3
title: Adopt frontmatter in quality requirement records
status: To Do
assignee:
  - '@opencode'
created_date: '2026-12-18T17:07:07Z'
labels:
  - docs
  - frontmatter
dependencies: []
references:
  - docs/quality-requirements/README.md
  - docs/quality-requirements/qr
  - docs/functional-requirements/README.md
parent_task_id: TASK-10
priority: medium
type: docs
ordinal: 14300
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
QR records carry a bold header list (Status prose, Characteristic, optional Sub-characteristic, Business importance, Technical risk, Teaching goal, Traces to). Replace it with YAML frontmatter before the title in fixed snake_case order: status (accepted/proposed/mixed/superseded), status_note, characteristic, sub_characteristic, business_importance, technical_risk, teaching_goal, traces_to, successor. Status prose becomes a folded status_note with Markdown links (QR-002 and QR-003 are mixed; QR-001 is accepted and keeps its status prose as the note so no content is lost); prose header fields stay as folded strings verbatim; Traces to carries over as quoted Markdown-link strings; successor is required when superseded. Add a record template section to docs/quality-requirements/README.md and a Status column to its Active index mirroring the frontmatter. Leave body text from the first heading unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 All 3 QR records carry the frontmatter schema in template order with no duplicated header fields in the body
- [ ] #2 Quality requirements README template describes the schema and its Active index Status column matches the frontmatter
- [ ] #3 Body from the first heading is unchanged and no header prose is lost in the conversion
- [ ] #4 nix fmt passes without altering the frontmatter and offline lychee passes
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
