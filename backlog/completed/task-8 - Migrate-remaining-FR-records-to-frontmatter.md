---
id: TASK-8
title: Migrate remaining FR records to frontmatter
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T15:42:38Z'
updated_date: '2026-12-18T17:01:36Z'
labels:
  - docs
  - frontmatter
dependencies:
  - TASK-6
  - TASK-7
references:
  - docs/functional-requirements/fr
modified_files:
  - docs/functional-requirements/README.md
  - docs/functional-requirements/fr/FR-001.md
  - docs/functional-requirements/fr/FR-002.md
  - docs/functional-requirements/fr/FR-004.md
  - docs/functional-requirements/fr/FR-005.md
  - docs/functional-requirements/fr/FR-006.md
  - docs/functional-requirements/fr/FR-007.md
  - docs/functional-requirements/fr/FR-008.md
  - docs/functional-requirements/fr/FR-009.md
  - docs/functional-requirements/fr/FR-010.md
  - docs/functional-requirements/fr/FR-011.md
  - docs/functional-requirements/fr/FR-012.md
  - docs/functional-requirements/fr/FR-013.md
  - docs/functional-requirements/fr/FR-014.md
  - docs/functional-requirements/fr/FR-015.md
  - docs/functional-requirements/fr/FR-016.md
  - docs/functional-requirements/fr/FR-017.md
  - docs/functional-requirements/fr/FR-018.md
  - docs/functional-requirements/fr/FR-019.md
  - docs/functional-requirements/fr/FR-020.md
  - docs/functional-requirements/fr/FR-021.md
  - docs/functional-requirements/fr/FR-022.md
  - docs/functional-requirements/fr/FR-023.md
  - docs/functional-requirements/fr/FR-024.md
  - docs/functional-requirements/fr/FR-025.md
  - docs/functional-requirements/fr/FR-026.md
  - docs/functional-requirements/fr/FR-027.md
  - docs/functional-requirements/fr/FR-028.md
  - docs/functional-requirements/fr/FR-029.md
  - docs/functional-requirements/fr/FR-030.md
  - docs/functional-requirements/fr/FR-031.md
priority: medium
type: docs
ordinal: 12000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Convert every FR record except FR-003 (the pilot under TASK-6) from the bold header list to the frontmatter schema defined by TASK-7. Map existing status wording to accepted/proposed/mixed without changing normative content, write status_notes with Markdown links for mixed or otherwise scoped records, copy component names verbatim pending the architecture glossary, and carry Traces to entries over as linked traces_to strings. Assign each record a MoSCoW priority for the first SET offering as part of this migration, since most records have none yet; record any doubtful assignments for review instead of guessing silently. Keep prose (Source/rationale section, Moved lines, Behavior, criteria) in the body.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 All FR records except FR-003 carry the frontmatter schema with no duplicated header fields in the body
- [x] #2 Every migrated record has a status, a MoSCoW priority, verbatim components and linked traces_to; status_note present exactly where the status needs qualification
- [x] #3 Normative content is unchanged: body diffs are confined to header presentation plus the new Source/rationale sections
- [x] #4 Index in docs/functional-requirements/README.md matches the frontmatter values and all links resolve under offline lychee
- [x] #5 nix fmt passes on the whole tree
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
1. Inventory all 30 non-pilot FR headers (status prose, Traces links, Components, Moved lines); confirm no existing Priority/Source fields and every record has Traces to convert.
2. Propose MoSCoW priorities and status_note scope per record for review (material product decision); record doubtful assignments instead of guessing silently.
3. Script the conversion following FR-003 pilot: frontmatter order status, priority, status_note (folded, linked), components (verbatim), traces_to (quoted link strings); keep Moved lines and all body normative content unchanged; linkify bare FR identifiers in status_notes (FR-021/028/029/031).
4. Update docs/functional-requirements/README.md index Status/Priority/Components columns and remove until-migrated wording (lines on bold headers and Until then).
5. Verify: YAML parses for all FRs, no duplicated Status/Traces/Components header fields, body diff confined to header plus index, nix fmt passes, offline lychee passes, git diff review.
6. Record implementation notes, doubtful priorities, check acceptance criteria, final summary (task-finalization guide).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Converted the 30 non-pilot FR records to the FR-003 frontmatter schema (status, priority, status_note, components, traces_to, in that order), scripted from the original headers so Status prose, Traces links, Components and Moved lines carry over verbatim. Status mapping: proposed FR-001/002, mixed FR-004/006/018/022, accepted for the rest. MoSCoW priorities were proposed, flagged where doubtful, and approved by the user at the review checkpoint before the mass edit: must FR-004,005,006,007,008,009,011,012,016,018,019,020,021,022,023,026,027; should FR-001,002,010,013,014,015,017,024,025,029,030,031; could FR-028; wont none (no record is agreed excluded from the first offering). Doubtful assignments recorded for later review, not guessed silently: FR-001/002 must-vs-should (FR-004 terminal run is a workable alternative), FR-010 should-vs-must, FR-012/013 must-vs-should, FR-014 should-vs-could, FR-015/017/029 must-vs-should, FR-026 must-vs-should (mandatory confirmation bundled with deferrable automatic warnings). status_note present exactly on the 19 scoped records FR-004,006,008,009,011,015,016,018,020,021,022,023,024,025,027,028,029,030,031 (mixed, scope-qualified, deferring parts to linked records, replacing a prior option, or leaving values/proposed ADR mechanisms open; the proposed-mechanism records FR-024/025/030 stay accepted per the template rule), and omitted on FR-001,002,005,007,010,012,013,014,017,019,026 whose status prose is bare or restated in the body; the rejected note-everywhere alternative was put to the user and not chosen. Note text is the original Status prose minus the leading Accepted./Mixed., with bare identifiers linkified (FR-021 x3, FR-028, FR-029, FR-031). Components copied verbatim comma-split, except FR-010 split into four items as approved. No Source/rationale prose existed in any header, so no Source sections were invented (consistent with the FR-003 pilot); Moved lines stay verbatim under the title. Index in docs/functional-requirements/README.md now mirrors frontmatter Status/Priority/Components for all 31 records and the until-migrated wording is replaced; the docs/README.md review table has no status/priority columns and is unchanged. Evidence: yq (devshell) parses all 31 frontmatter blocks to the intended key order and value domains, every traces_to entry is a Markdown-link string, no bare prefixed IDs remain in status_notes, and no Status/Traces/Components bold header fields remain in any body; body text from the first ## heading is identical to HEAD for all 30 migrated records; index-vs-frontmatter script matches all 31; nix fmt formatted the README index (1 changed) and a rerun reports 0 changed; offline lychee passes with 0 errors (557 links); git diff --check is clean on the changed paths (the pre-existing TODO.md user modification, including its trailing whitespace, was left untouched).
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @opencode
created: 2026-12-18T16:35:43Z

---

Proposed MoSCoW for review before mass edit: must = FR-004,005,006,007,008,009,011,012,016,018,019,020,021,022,023,026,027; should = FR-001,002,010,013,014,015,017,024,025,029,030,031; could = FR-028; wont = none. Doubtful (flagged for user review): FR-001/002 must-vs-should (FR-004 terminal run is a workable alternative), FR-010 should-vs-must, FR-012/013 must-vs-should, FR-014 should-vs-could, FR-015/017/029 must-vs-should, FR-026 must-vs-should (mandatory confirmation vs deferrable auto-warnings bundled in one record). Status_note proposed exactly where original Status prose scopes the record, defers parts to linked records, replaces a prior option, or leaves values open/proposed mechanism: FR-004,006,008,009,011,015,016,018,020,021,022,023,024,025,027,028,029,030,031; omitted for bare or whole-record accepted/proposed FR-001,002,005,007,010,012,013,014,017,019,026 whose status prose is restated in the body. FR-010 components read as 4 items (Exercise specification, template, agent instructions, local validator) per its Behavior list. No Source/rationale prose exists in any header, so no Source sections are invented (consistent with FR-003 pilot); Moved lines stay in body.

---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Migrated all 30 remaining FR records (FR-001,002,004-031 except pilot FR-003) from bold header lists to the TASK-7 frontmatter schema: status (proposed FR-001/002, mixed FR-004/006/018/022, accepted otherwise), user-approved MoSCoW priority (must x17, should x12, could FR-028, wont none; doubtful FR-001/002,010,012/013,014,015/017/029,026 flagged in the notes for later review), scoped folded status_note on 19 records derived verbatim from the original Status prose with bare FR IDs linkified, verbatim components (FR-010 split four ways as approved), and Traces carried over as linked traces_to strings. Moved lines and all body content from the first ## heading are unchanged; no Source sections were invented since no header carried Source prose. The FR index now mirrors the frontmatter for all 31 records. Verified: yq parses every frontmatter block to the intended schema/domains, index-vs-frontmatter script matches all 31, nix fmt passes (1 file changed on first run, 0 on rerun), offline lychee 0 errors (557 links), scoped git diff --check clean. Remaining follow-ups: TASK-9 (component glossary normalization) and later review of the flagged doubtful priorities; pre-existing unrelated TODO.md modification left untouched; change is uncommitted.
<!-- SECTION:FINAL_SUMMARY:END -->
