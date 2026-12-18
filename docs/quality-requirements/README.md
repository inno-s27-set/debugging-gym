# Quality requirements

Active scenarios describe the qualities the Gym needs.
Each record explains how to check them and which checks are still proposed.

## Active

Status mirrors each record's frontmatter.

| QR                     | Title                                     | Status   | Characteristic                 |
| ---------------------- | ----------------------------------------- | -------- | ------------------------------ |
| [QR-001](qr/QR-001.md) | Exercise correctness                      | accepted | Functional suitability         |
| [QR-002](qr/QR-002.md) | Verify submissions without network access | mixed    | Security                       |
| [QR-003](qr/QR-003.md) | Run the Gym on every student VM           | mixed    | Deployability and resource use |

## Inactive

| QR  | Title | Reason | Successor |
| --- | ----- | ------ | --------- |

## Record template

Copy this skeleton for a new quality requirement.
Header fields live in YAML frontmatter before the title, in this order:

```markdown
---
status: mixed
status_note: >-
  <Accepted or proposed parts, when the status does not cover the whole record>
characteristic: <Characteristic>
sub_characteristic: <Sub-characteristic, when applicable>
business_importance: >-
  <Business importance>
technical_risk: >-
  <Technical risk>
teaching_goal: >-
  <Teaching goal>
traces_to:
  - "[<Link text>](<relative path>)"
successor:
  - "[<Successor QR>](<relative path>)"
---

# QR-NNN · <Title>

## Scenario

<Scenario table giving the source, stimulus, environment, artifact, response and response measure>

## QRT-01

<How to check the scenario and what result establishes it>
```

- Frontmatter fields come first, before the title, in exactly this order: `status`, `status_note`, `characteristic`, `sub_characteristic`, `business_importance`, `technical_risk`, `teaching_goal`, `traces_to`, `successor`.
  Omit optional fields rather than leaving them empty.
  `sub_characteristic`, `business_importance`, `technical_risk`, `teaching_goal` and `traces_to` appear only when the record carries them, and `status_note` and `successor` follow the conditions below.
- **status** is `accepted`, `proposed`, `mixed` or `superseded`, so the accepted baseline can be read from the frontmatter.
  Use `mixed` when accepted and proposed parts coexist in this record.
- **status_note** is a folded string (`>-`) required whenever the status does not cover the whole record: always for `mixed` records, and for `accepted` or `proposed` records whose scope is qualified.
  It enumerates the accepted and proposed parts, using Markdown links instead of bare identifiers.
  Omit it when the status covers the whole record without qualification.
- **characteristic** names the quality characteristic the record describes, as a plain string.
- **sub_characteristic** names its sub-characteristic when one applies, as a plain string.
- **business_importance**, **technical_risk** and **teaching_goal** are folded strings (`>-`).
  Keep their prose verbatim in the frontmatter rather than restating it in the body.
- **traces_to** lists related requirements, constraints and ADRs as quoted Markdown-link strings.
- **successor** lists the replacing records as quoted Markdown-link strings and is required when the status is `superseded`.
  The record body explains why it was replaced, and the record moves to the Inactive index above.
- Header fields live in frontmatter, not in a bold header list in the body.
  Converting a header to frontmatter must not change the record's normative content.
