---
id: TASK-6
title: Land FR-003 frontmatter pilot after md-format pin bump
status: To Do
assignee:
  - '@opencode'
created_date: '2026-12-18T15:42:27Z'
updated_date: '2026-12-18T15:46:54Z'
labels:
  - docs
  - frontmatter
dependencies: []
references:
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/README.md
priority: medium
type: docs
ordinal: 10000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A pilot conversion of FR-003 was prototyped in a detached worktree: the agreed snake_case block-YAML schema (status, priority, status_note, components, traces_to, in that order) parses cleanly and offline lychee passes, but nix fmt corrupts block frontmatter because the shared course ESLint config does not enable frontmatter parsing. Course fix is tracked as TASK-7 in the course repo. Once that lands, bump the md-format input pin in this repo, port the FR-003 conversion, and verify formatting and rendering before any wider migration. Scope is FR records only; component names stay verbatim pending the architecture glossary.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 md-format pin in flake.lock points at a revision containing the course frontmatter-parsing fix (course TASK-7)
- [ ] #2 FR-003 carries the agreed frontmatter schema with linked status_note, MoSCoW priority and no duplicated header fields in the body
- [ ] #3 nix fmt passes without altering the frontmatter and offline lychee passes
- [ ] #4 FR-003 rendering is checked in GitHub and the editor and the outcome is recorded on this task
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Pilot findings (prototyped on FR-003 in a detached worktree, discarded after recording here): the agreed block-YAML schema parses cleanly (status, priority, status_note, components x3, traces_to x8) and offline lychee passes. nix fmt currently corrupts block frontmatter because the shared md-tools ESLint config does not enable @eslint/markdown frontmatter parsing, so sentences-per-line joins YAML lines; a flow-mapping variant instead trips markdown/no-missing-label-refs. That is why the course fix and pin bump come before landing the pilot on FR-003.
<!-- SECTION:NOTES:END -->
