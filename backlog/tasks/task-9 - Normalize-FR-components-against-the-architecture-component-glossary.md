---
id: TASK-9
title: Normalize FR components against the architecture component glossary
status: To Do
assignee:
  - '@opencode'
created_date: '2026-12-18T15:42:42Z'
labels:
  - docs
  - frontmatter
dependencies:
  - TASK-8
references:
  - docs/architecture/README.md
priority: low
type: docs
ordinal: 13000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
FR frontmatter migrates component names verbatim (TASK-8), so existing variants survive (for example VS Code extension versus VS Code workspace extension). Once the architecture work finishes and a component glossary or registry exists, replace the free-text component strings in FR frontmatter and the FR index with the canonical names from that registry. Until the glossary exists this task stays blocked; do not invent canonical names in the FR set alone. Decide while doing this whether values remain display names or become registry identifiers, and record the choice in the FR template guidance.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Every FR components entry uses the canonical name or identifier from the architecture glossary
- [ ] #2 No duplicate variants of the same component remain across FR frontmatter or the index
- [ ] #3 Template guidance states the components vocabulary source
- [ ] #4 nix fmt and offline lychee pass
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
