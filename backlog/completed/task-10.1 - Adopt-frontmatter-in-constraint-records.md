---
id: TASK-10.1
title: Adopt frontmatter in constraint records
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T17:07:05Z'
updated_date: '2026-12-18T17:08:44Z'
labels:
  - docs
  - frontmatter
dependencies: []
references:
  - docs/constraints/README.md
  - docs/constraints/con
  - docs/functional-requirements/README.md
modified_files:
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
parent_task_id: TASK-10
priority: medium
type: docs
ordinal: 14100
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CON records carry only a bold Status header (Accepted or Environment). Replace it with YAML frontmatter before the title holding the lowercased status (accepted or environment, keeping the type-specific vocabulary agreed under TASK-10) and a successor list required exactly when the record is in the Inactive index. Omit empty optional fields and leave body text from the first heading unchanged. Add a record template section to docs/constraints/README.md and a Status column to its Active index mirroring the frontmatter, following the FR template pattern from TASK-7.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 All 11 CON records carry the frontmatter schema with no duplicated Status header in the body
- [x] #2 Constraints README template describes field order, values and the successor rule, and its Active index Status column matches the frontmatter
- [x] #3 Body from the first heading is unchanged for every CON record
- [x] #4 nix fmt passes without altering the frontmatter and offline lychee passes
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 All acceptance criteria are verified and subtasks completed.
- [x] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [x] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Script the CON conversion: frontmatter status (accepted/environment lowercased from the bold header) before the title, successor only for inactive records (none today), body from the first heading unchanged
2. Add a Record template section to docs/constraints/README.md describing field order, status values and successor rule
3. Add a Status column to the constraints Active index mirroring the frontmatter; update the maintenance prose that currently refers to recording status in the body
4. Verify: yq parses every CON frontmatter, body-from-first-heading diff against HEAD is empty, index matches frontmatter, nix fmt and offline lychee pass
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Converted all 11 CON records to frontmatter (status accepted x9, environment CON-003/CON-007; successor omitted, no inactive records). Added the Record template section and a Status column to docs/constraints/README.md; the Accepted/Environment definitions moved from How to maintain into the template status bullet so they are stated once. Evidence: yq parses every frontmatter block; script confirms body from the first heading is byte-identical to HEAD for all 11 and no bold Status header remains; index-versus-frontmatter check matches all 11 rows; nix fmt reports 0 changed on rerun; offline lychee 0 errors (557 links); git diff --check clean. Pre-existing unrelated TODO.md modification left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Migrated all 11 constraint records from bold Status headers to YAML frontmatter (status accepted/environment, successor reserved for the Inactive index) and added a Record template section plus a mirroring Status column to the constraints register. Verified: bodies from the first heading are byte-identical to before, yq parses every block, index matches frontmatter for all 11, nix fmt clean, offline lychee 0 errors. No follow-ups; pre-existing TODO.md modification untouched.
<!-- SECTION:FINAL_SUMMARY:END -->
