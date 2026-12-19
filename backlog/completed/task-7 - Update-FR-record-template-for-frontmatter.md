---
id: TASK-7
title: Update FR record template for frontmatter
status: Done
assignee:
  - '@opencode'
created_date: '2026-12-18T15:42:33Z'
updated_date: '2026-12-18T16:24:04Z'
labels:
  - docs
  - frontmatter
dependencies:
  - TASK-6
references:
  - docs/functional-requirements/README.md
modified_files:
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
- [x] #1 Template skeleton and field guidance describe the frontmatter schema, field order, types and MoSCoW values
- [x] #2 Guidance requires linked status_note where needed and successor for superseded records, with empty optional fields omitted
- [x] #3 Hygiene checklist and Active index updated for frontmatter (including Status and Priority columns)
- [x] #4 docs/functional-requirements/README.md passes nix fmt and offline lychee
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
1. Rewrite Record template in docs/functional-requirements/README.md: frontmatter skeleton in fixed order (status, priority, status_note, components, traces_to, successor) with snake_case keys, value domains (accepted/proposed/mixed/superseded; must/should/could/wont), types, conditional rules (status_note with Markdown links when status needs qualification, successor when superseded, omit empty optionals, verbatim components), Source and rationale body section before Behavior, Moved lines under title, per-statement labels for mixed records.
2. Update Hygiene rules, Checklist and Active index (Status and Priority columns) for frontmatter; leave FR records unmigrated (TASK-8) and do not guess MoSCoW priorities.
3. Run nix fmt and offline lychee; verify pilot/schema wording against FR-003.
4. Record notes, verify acceptance criteria, final summary.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Rewrote the Record template in docs/functional-requirements/README.md around the FR-003 frontmatter pilot: fixed snake_case order (status, priority, status_note, components, traces_to, successor), status domain accepted/proposed/mixed/superseded, MoSCoW priority must/should/could/wont for the first SET offering replacing High/Medium/Low. Decisions: successor is a list of Markdown-link strings like traces_to (a superseded record can have several successors); priority is required for active records and omitted for superseded ones; status_note (folded >-) is required for mixed and for accepted/proposed records that are scope-qualified or defer parts to linked records, omitted when the status covers the whole record, and must use Markdown links not bare identifiers; a proposed ADR mechanism alone does not make a record mixed (preserved rule). Source/rationale becomes a ## Source and rationale body section before Behavior; Moved lines stay under the title. Hygiene rules, Checklist and Active index updated: index gained Status and Priority columns mirroring header/frontmatter values (FR-003 accepted/must; FR-001/FR-002 proposed; FR-004/FR-006/FR-018/FR-022 mixed; FR-022 mixed because its proposed result protocol sits inside the record, unlike FR-003/FR-011/FR-027 scoped-accepted deferrals to linked records). Unmigrated records show priority — rather than guessed MoSCoW values; assigning them is TASK-8. No FR records were migrated here. Evidence: nix fmt reports the tree formatted with 0 changed after the edit; offline lychee passes with 0 errors (551 links). Modified file: docs/functional-requirements/README.md only; pre-existing TODO.md modification in the tree is unrelated user work and was left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Updated docs/functional-requirements/README.md for frontmatter: template skeleton and field guidance now define the FR-003 pilot schema (fixed order status, priority, status_note, components, traces_to, successor; accepted/proposed/mixed/superseded; MoSCoW must/should/could/wont; linked folded status_note where needed; successor required when superseded; empty optionals omitted; verbatim components), Source and rationale as a body section before Behavior, and Moved lines under the title. Hygiene rules, Checklist and the Active index (new Status and Priority columns, priorities shown as — until TASK-8 assigns them) updated to match. Verified with nix fmt (0 changed) and offline lychee (0 errors, 551 links). No FR records migrated; TASK-8 and TASK-9 (component glossary) remain downstream. Change is uncommitted; pre-existing TODO.md modification left untouched.
<!-- SECTION:FINAL_SUMMARY:END -->
