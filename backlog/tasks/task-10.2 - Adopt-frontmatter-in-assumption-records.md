---
id: TASK-10.2
title: Adopt frontmatter in assumption records
status: To Do
assignee:
  - '@opencode'
created_date: '2026-12-18T17:07:06Z'
labels:
  - docs
  - frontmatter
dependencies: []
references:
  - docs/assumptions/README.md
  - docs/assumptions/asm
  - docs/functional-requirements/README.md
parent_task_id: TASK-10
priority: medium
type: docs
ordinal: 14200
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ASM records carry only a bold Status header (Unverified). Replace it with YAML frontmatter before the title holding the lowercased validation status (unverified, validated or invalidated, keeping the type-specific vocabulary agreed under TASK-10) and a successor list required exactly when the record is in the Inactive index. Omit empty optional fields and leave body text from the first heading unchanged. Add a record template section to docs/assumptions/README.md and make its Active index Status column mirror the frontmatter, following the FR template pattern from TASK-7.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Both ASM records carry the frontmatter schema with no duplicated Status header in the body
- [ ] #2 Assumptions README template describes field order, values and the successor rule, and its Active index Status column matches the frontmatter
- [ ] #3 Body from the first heading is unchanged for every ASM record
- [ ] #4 nix fmt passes without altering the frontmatter and offline lychee passes
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
