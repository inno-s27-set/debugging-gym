# Quality requirements

Active scenarios describe the qualities the Gym needs.
Each record explains how to check them and which checks are still proposed.

## Quality model

Use the [ISO/IEC 25010:2023 product quality model](https://iso25000.com/en/iso-25000-standards/iso-25010) to classify each scenario.
Choose the characteristic and sub-characteristic that describe what the response measure checks.
When a scenario supports a teaching goal, explain it in `teaching_goal`.

For example, [QR-005](qr/QR-005.md) checks analysability under maintainability.
A student must identify why the Gym marked an on-time submission as late and reproduce the error in a focused test.

## Active

Status mirrors each record's frontmatter.

| QR                     | Title                                     | Status   | Characteristic         | Sub-characteristic     | Review question                                                                     |
| ---------------------- | ----------------------------------------- | -------- | ---------------------- | ---------------------- | ----------------------------------------------------------------------------------- |
| [QR-001](qr/QR-001.md) | Exercise correctness                      | accepted | Functional suitability | Functional correctness | How does an author know that a supplied exercise works?                             |
| [QR-002](qr/QR-002.md) | Verify submissions without network access | mixed    | Security               | Resistance             | Can both suites run with the shared runtime while external connections are blocked? |
| [QR-003](qr/QR-003.md) | Run the Gym on every student VM           | mixed    | Flexibility            | Installability         | Can the whole class start and inspect individual instances?                         |
| [QR-004](qr/QR-004.md) | Fit verification within VM memory         | accepted | Performance efficiency | Resource utilization   | Can verification run alongside the editor and Gym services on every VM profile?     |
| [QR-005](qr/QR-005.md) | Trace an incorrect verdict to a Gym rule  | accepted | Maintainability        | Analysability          | Can a student locate and reproduce the cause of an incorrect lateness verdict?      |

## Inactive

| QR  | Title | Reason | Successor |
| --- | ----- | ------ | --------- |

## Record template

Describe one concrete situation in the scenario table.
State what an observer can see in the response and how they decide whether it passes in the response measure.
Readers should be able to make that decision from the table alone.

Use QRT-01 to show how to reproduce the scenario.
Keep fixtures, controls, measurements to record and expected results for specific examples in the checks.
Give independently repeatable checks their own QRT numbers and preserve existing numbers when adding checks.
Link to the functional requirement that defines the underlying rule.

Copy this skeleton for a new quality requirement.
Header fields live in YAML frontmatter before the title, in this order:

```markdown
---
status: mixed
status_note: >-
  <Accepted or proposed parts, when the status does not cover the whole record>
characteristic: <Characteristic>
sub_characteristic: <Sub-characteristic>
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
  `business_importance`, `technical_risk`, `teaching_goal` and `traces_to` appear only when the record carries them, and `status_note` and `successor` follow the conditions below.
- **status** is `accepted`, `proposed`, `mixed` or `superseded`, so the accepted baseline can be read from the frontmatter.
  Use `mixed` when accepted and proposed parts coexist in this record.
- **status_note** is a folded string (`>-`) required whenever the status does not cover the whole record: always for `mixed` records, and for `accepted` or `proposed` records whose scope is qualified.
  It enumerates the accepted and proposed parts, using Markdown links instead of bare identifiers.
  Omit it when the status covers the whole record without qualification.
- **characteristic** and **sub_characteristic** are required plain strings.
  Use one characteristic and one of its sub-characteristics from the [quality model](#quality-model).
  Copy both names into the active index.
- **business_importance**, **technical_risk** and **teaching_goal** are folded strings (`>-`).
  Keep their prose verbatim in the frontmatter rather than restating it in the body.
- **traces_to** lists related requirements, constraints and ADRs as quoted Markdown-link strings.
- **successor** lists the replacing records as quoted Markdown-link strings and is required when the status is `superseded`.
  The record body explains why it was replaced, and the record moves to the Inactive index above.
- Header fields live in frontmatter, not in a bold header list in the body.
  Converting a header to frontmatter must not change the record's normative content.
