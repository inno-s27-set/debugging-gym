---
id: TASK-10
title: Adopt frontmatter in CON, ASM, QR and ADR records
status: To Do
assignee:
  - '@opencode'
created_date: '2026-12-18T17:06:56Z'
labels:
  - docs
  - frontmatter
dependencies: []
references:
  - docs/functional-requirements/README.md
  - docs/constraints/README.md
  - docs/assumptions/README.md
  - docs/quality-requirements/README.md
  - docs/architecture/README.md
priority: medium
type: docs
ordinal: 14000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Functional requirements migrated to YAML frontmatter under TASK-6, TASK-7 and TASK-8 (fixed snake_case order, scoped folded status_note with Markdown links, no duplicated header fields in the body, index mirroring frontmatter). The other record families still use bold header lists (CON, ASM, QR) or bold Accepted/Proposed lead paragraphs (ADR), so the accepted baseline cannot be read machine-readably and the TODO item to generate indices from frontmatter stays blocked.

Decisions agreed with the user for this rollout: one subtask per family (CON, ASM, QR, ADR), each updating its README template and index and migrating its records; ADR lead paragraphs stay in the body as per-statement labels with a summarising status_note in frontmatter; QR prose header fields (Business importance, Technical risk, Teaching goal) stay as folded frontmatter strings; CON keeps accepted/environment and ASM keeps unverified/validated/invalidated as lowercased type-specific status vocabularies, while QR and ADR use accepted/proposed/mixed/superseded like FRs. Converting a header must not change normative content, following the FR hygiene rule.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 All CON, ASM, QR and ADR records carry YAML frontmatter with no duplicated header fields in the body
- [ ] #2 Each family README has a record template describing its frontmatter schema and an index mirroring the frontmatter
- [ ] #3 Body content from the first body heading is unchanged for every migrated record
- [ ] #4 nix fmt and offline lychee pass in debugging-gym
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
