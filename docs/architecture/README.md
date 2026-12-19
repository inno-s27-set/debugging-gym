# Architecture

Active decisions and proposals guide the current design.
Each record distinguishes accepted constraints from proposed implementation choices.

## Active

Status mirrors each record's frontmatter.

| ADR                       | Title                                                     | Status   | Review question                                                                           |
| ------------------------- | --------------------------------------------------------- | -------- | ----------------------------------------------------------------------------------------- |
| [ADR-001](adr/ADR-001.md) | Keep Gym rules independent of delivery and infrastructure | accepted | Can a student trace and test a rule without running the whole Gym?                        |
| [ADR-002](adr/ADR-002.md) | Share a prebuilt Python runtime across exercises          | mixed    | How could the verification VM carry its runtime for offline startup?                      |
| [ADR-003](adr/ADR-003.md) | Deploy the student’s revision with Docker Compose         | mixed    | How does Compose deploy a repair while preserving lab data?                               |
| [ADR-004](adr/ADR-004.md) | Store verification jobs in PostgreSQL                     | mixed    | How can students inspect pending jobs and recover them after restart?                     |
| [ADR-005](adr/ADR-005.md) | Run tests with the solution and restrict result data      | mixed    | How can the worker report failures without forwarding arbitrary text from submitted code? |
| [ADR-006](adr/ADR-006.md) | Use cookies for browser sessions                          | mixed    | Which session choices apply to the browser and which remain open for VS Code?             |
| [ADR-007](adr/ADR-007.md) | Use Monaco for read-only submission review                | proposed | Can Monaco support instructor review with its standard controls on a course VM?           |

## Inactive

| ADR | Title | Reason | Successor |
| --- | ----- | ------ | --------- |

## Record template

Copy this skeleton for a new architecture decision.
Header fields live in YAML frontmatter before the title, in this order:

```markdown
---
status: mixed
status_note: >-
  <Accepted or proposed parts, when the status does not cover the whole record>
successor:
  - "[<Successor ADR>](<relative path>)"
---

# ADR-NNN · <Title>

**Accepted** — <Accepted statement>
**Proposed** — <Proposed statement>

## Context

<Forces and constraints behind the decision>

## Decision

<The chosen approach and its scope>
```

- Frontmatter fields come first, before the title, in exactly this order: `status`, `status_note`, `successor`.
  Omit optional fields rather than leaving them empty.
  `status_note` and `successor` follow the conditions below.
- **status** is `accepted`, `proposed`, `mixed` or `superseded`, so the accepted baseline can be read from the frontmatter.
  Use `mixed` when accepted and proposed statements coexist in this record, including a section labelled as proposed under an accepted lead paragraph.
- The bold **Accepted** and **Proposed** lead paragraphs stay in the body under the title as per-statement labels, following the functional requirements mixed-record rule.
  Label each differing statement or section in the body, for example with a `## Proposed decision` heading.
  No substantive prose moves into the frontmatter, so the body labels remain the record of which statement carries which status.
- **status_note** is a folded string (`>-`) required whenever the status does not cover the whole record: always for `mixed` records, and for `accepted` or `proposed` records whose scope is qualified.
  It summarises which parts are accepted and which are proposed, using Markdown links instead of bare identifiers.
  Omit it when the status covers the whole record without qualification.
- **successor** lists the replacing records as quoted Markdown-link strings and is required when the status is `superseded`.
  The record body explains why it was replaced, and the record moves to the Inactive index above.
- Header fields live in frontmatter, not in a duplicated header list in the body, beyond the retained lead-paragraph labels.
  Converting a header to frontmatter must not change the record's normative content.
  Existing records keep their established structure; new records follow this template.
