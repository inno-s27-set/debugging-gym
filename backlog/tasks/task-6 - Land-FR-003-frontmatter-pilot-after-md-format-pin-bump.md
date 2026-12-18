---
id: TASK-6
title: Land FR-003 frontmatter pilot after md-format pin bump
status: In Progress
assignee:
  - '@opencode'
created_date: '2026-12-18T15:42:27Z'
updated_date: '2026-12-18T16:00:55Z'
labels:
  - docs
  - frontmatter
dependencies: []
references:
  - docs/functional-requirements/fr/FR-003.md
  - docs/functional-requirements/README.md
modified_files:
  - docs/functional-requirements/fr/FR-003.md
  - flake.lock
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
- [x] #1 md-format pin in flake.lock points at a revision containing the course frontmatter-parsing fix (course TASK-7)
- [x] #2 FR-003 carries the agreed frontmatter schema with linked status_note, MoSCoW priority and no duplicated header fields in the body
- [x] #3 nix fmt passes without altering the frontmatter and offline lychee passes
- [ ] #4 FR-003 rendering is checked in GitHub and the editor and the outcome is recorded on this task
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Land course TASK-7 frontmatter fix and bump the md-format pin in flake.lock to that revision (local override-input verification until the course commit is pushed).
2. Convert FR-003 to the agreed block-YAML frontmatter (status, priority, status_note, components, traces_to), removing duplicated header fields from the body.
3. Run nix fmt in debugging-gym with the pinned/fixed tools and confirm frontmatter is unaltered; run offline lychee.
4. Record rendering check outcome (GitHub/editor) on this task; update index/handoff notes if needed.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Pilot findings (prototyped on FR-003 in a detached worktree, discarded after recording here): the agreed block-YAML schema parses cleanly (status, priority, status_note, components x3, traces_to x8) and offline lychee passes. nix fmt currently corrupts block frontmatter because the shared md-tools ESLint config does not enable @eslint/markdown frontmatter parsing, so sentences-per-line joins YAML lines; a flow-mapping variant instead trips markdown/no-missing-label-refs. That is why the course fix and pin bump come before landing the pilot on FR-003.

Landed the prerequisite course fix (course TASK-7, commit 87a301c, local main): md-tools ESLint config now enables frontmatter yaml for markdown/gfm. Bumped the md-format pin in flake.lock from 0c503fa to 87a301c (narHash validated against the git-fetcher hash for the same rev, which matches the GitHub-input hash for the old rev). Converted FR-003 to the agreed block-YAML schema (status accepted, priority must, folded linked status_note, components x3 verbatim, traces_to x8) with no duplicated header fields in the body; Moved lines and all normative body content unchanged. Verified: yq parses the frontmatter to the intended values; the Gym markdown pipeline built from the fixed pin reports FR-003 unchanged (nix fmt targeted run: 0 changed); offline lychee passes (550 links, 0 errors). Caveats: course commit 87a301c is committed locally but not pushed, so plain nix fmt/develop in this repo cannot fetch the pin until it is pushed (verification used --override-input with a clean local course worktree at that rev). AC-4 GitHub/editor rendering check remains pending that push. TODO.md modification in the tree is unrelated user work, not part of this change.
<!-- SECTION:NOTES:END -->
