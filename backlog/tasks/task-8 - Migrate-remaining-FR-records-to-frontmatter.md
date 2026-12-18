---
id: TASK-8
title: Migrate remaining FR records to frontmatter
status: To Do
assignee:
  - '@opencode'
created_date: '2026-12-18T15:42:38Z'
labels:
  - docs
  - frontmatter
dependencies:
  - TASK-6
  - TASK-7
references:
  - docs/functional-requirements/fr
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
- [ ] #1 All FR records except FR-003 carry the frontmatter schema with no duplicated header fields in the body
- [ ] #2 Every migrated record has a status, a MoSCoW priority, verbatim components and linked traces_to; status_note present exactly where the status needs qualification
- [ ] #3 Normative content is unchanged: body diffs are confined to header presentation plus the new Source/rationale sections
- [ ] #4 Index in docs/functional-requirements/README.md matches the frontmatter values and all links resolve under offline lychee
- [ ] #5 nix fmt passes on the whole tree
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
