---
id: TASK-10.3
title: Adopt frontmatter in quality requirement records
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T17:07:07Z'
updated_date: '2026-12-18T17:16:19Z'
labels:
  - docs
  - frontmatter
dependencies: []
references:
  - docs/quality-requirements/README.md
  - docs/quality-requirements/qr
  - docs/functional-requirements/README.md
modified_files:
  - docs/quality-requirements/README.md
  - docs/quality-requirements/qr/QR-001.md
  - docs/quality-requirements/qr/QR-002.md
  - docs/quality-requirements/qr/QR-003.md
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
- [x] #1 All 3 QR records carry the frontmatter schema in template order with no duplicated header fields in the body
- [x] #2 Quality requirements README template describes the schema and its Active index Status column matches the frontmatter
- [x] #3 Body from the first heading is unchanged and no header prose is lost in the conversion
- [x] #4 nix fmt passes without altering the frontmatter and offline lychee passes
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
1. Script the QR conversion: frontmatter before the title in fixed order status, status_note, characteristic, sub_characteristic, business_importance, technical_risk, teaching_goal, traces_to, successor; QR-001 accepted and QR-002/QR-003 mixed with original status prose as folded status_note verbatim, prose fields as folded strings, traces_to as quoted Markdown links, successor omitted (none superseded/inactive), body from the first heading unchanged
2. Add a Record template section to docs/quality-requirements/README.md describing field order, status values, status_note/successor rules and folded prose fields
3. Add a Status column to the quality requirements Active index mirroring the frontmatter
4. Verify: YAML parses every QR frontmatter in template order, body-from-first-heading diff against HEAD is empty and no header prose is lost, index matches frontmatter, nix fmt and offline lychee pass
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Converted all 3 QR records to frontmatter in fixed order (status, status_note, characteristic, sub_characteristic, business_importance, technical_risk, teaching_goal, traces_to, successor): QR-001 accepted, QR-002/QR-003 mixed, each keeping its original status prose as a folded status_note; prose header fields are folded strings verbatim, traces_to carries the original Markdown links as quoted strings, successor omitted (none superseded or inactive). Added the Record template section and a Status column to docs/quality-requirements/README.md. Evidence: yq parses every frontmatter block with keys in template order; script confirms body from the first ## heading and the title are byte-identical to HEAD for all 3, no bold header fields remain, and every original header sentence and traces_to link is preserved verbatim; index-versus-frontmatter check matches all 3 rows; nix fmt reports 0 changed on rerun (frontmatter unaltered); offline lychee 0 errors (557 links); git diff --check clean. Pre-existing unrelated TODO.md modification left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Migrated all 3 quality requirement records from bold header lists to YAML frontmatter (QR-001 accepted; QR-002 and QR-003 mixed; folded status_note/prose fields verbatim, quoted traces_to links, successor reserved for superseded records) and added a Record template section plus a mirroring Status column to the quality requirements register. Verified: bodies from the first heading and titles are byte-identical to before, yq parses every block in template order with no header prose lost, index matches frontmatter for all 3, nix fmt clean with frontmatter unaltered, offline lychee 0 errors (557 links). No follow-ups; pre-existing TODO.md modification untouched.
<!-- SECTION:FINAL_SUMMARY:END -->
