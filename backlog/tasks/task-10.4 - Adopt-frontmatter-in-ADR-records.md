---
id: TASK-10.4
title: Adopt frontmatter in ADR records
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T17:07:08Z'
updated_date: '2026-12-18T18:24:23Z'
labels:
  - docs
  - frontmatter
dependencies: []
references:
  - docs/architecture/README.md
  - docs/architecture/adr
  - docs/functional-requirements/README.md
modified_files:
  - docs/architecture/README.md
  - docs/architecture/adr/ADR-001.md
  - docs/architecture/adr/ADR-002.md
  - docs/architecture/adr/ADR-003.md
  - docs/architecture/adr/ADR-004.md
  - docs/architecture/adr/ADR-005.md
  - docs/architecture/adr/ADR-006.md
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
- [x] #1 All 6 ADR records carry the frontmatter schema with status mirroring their lead paragraphs and no duplicated header fields beyond the retained body labels
- [x] #2 Architecture README template describes the schema and its Active index Status column matches the frontmatter
- [x] #3 Body including lead paragraphs is unchanged for every ADR record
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
1. Prepend frontmatter (status, status_note, successor in that order) before the title in all 6 ADR records, leaving the entire original body including lead paragraphs byte-identical: ADR-001 proposed (no note), ADR-002/003/005/006 mixed with folded status_note summarising accepted vs proposed parts from the lead paragraphs, ADR-004 mixed because its Accepted Decision coexists with a Proposed implementation section (schema, crash detection, candidate storage and retention left open); successor omitted (none superseded)
2. Add a Record template section after the Inactive index in docs/architecture/README.md (following the CON/ASM/QR pattern) describing field order, status values, the mixed/lead-label rule and the successor rule
3. Add a Status column to the architecture Active index mirroring the frontmatter, with a "Status mirrors..." line
4. Verify: YAML parses every ADR frontmatter in template order, body-after-frontmatter is byte-identical to HEAD for all 6, index matches frontmatter, nix fmt passes without altering frontmatter, and offline lychee passes; leave the pre-existing TODO.md modification untouched
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Prepended frontmatter (status, status_note, successor in that order) before the title in all 6 ADR records, leaving the entire original body including the Accepted/Proposed lead paragraphs byte-identical: ADR-001 proposed with no status_note (status covers the whole record); ADR-002, ADR-003, ADR-005 and ADR-006 mixed with a folded status_note summarising the accepted and proposed parts from their lead paragraphs; ADR-004 mixed because its Accepted lead and Decision section coexist with a Proposed implementation section whose schema, crash detection, candidate storage and retention remain open, so an accepted status would overstate the baseline (this is the one classification not read from the lead paragraph alone); successor omitted everywhere (none superseded or inactive). No traces_to was added: the task schema is status/status_note/successor only and the links already live in the unchanged bodies. Added a Record template section after the Inactive index in docs/architecture/README.md (following the CON/ASM/QR placement) plus a Status column to the Active index. Evidence: yq parses every frontmatter block with keys in template order and mixed exactly where status_note is present; script confirms the post-frontmatter body is byte-identical to HEAD for all 6 and the index Status matches for all 6 rows; nix fmt reports 0 changed on rerun (frontmatter unaltered); offline lychee 0 errors (561 links); git diff --check clean. Pre-existing unrelated TODO.md modification left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Migrated all 6 architecture decision records to YAML frontmatter (ADR-001 proposed; ADR-002 to ADR-006 mixed with folded status_notes summarising accepted vs proposed parts, ADR-004 mixed due to its Proposed implementation section; successor reserved for superseded records; lead paragraphs kept in the bodies unchanged) and added a Record template section plus a mirroring Status column to docs/architecture/README.md. Verified: post-frontmatter bodies byte-identical to before for all 6, yq parses every block in template order, index matches frontmatter for all 6, nix fmt clean with frontmatter unaltered, offline lychee 0 errors (561 links). No follow-ups; pre-existing TODO.md modification untouched.
<!-- SECTION:FINAL_SUMMARY:END -->
