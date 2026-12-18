# Functional requirements

Active requirements describe behavior in the current scope.
Each record identifies accepted behavior and details still under review.

## Record template

Copy this skeleton for a new requirement.
Header fields live in YAML frontmatter before the title, in this order:

```markdown
---
status: accepted
priority: must
status_note: >-
  <Accepted or proposed parts, when the status does not cover the whole record>
components:
  - <Each component once>
traces_to:
  - "[<Link text>](<relative path>)"
successor:
  - "[<Successor FR>](<relative path>)"
---

# FR-NNN · <Title>

- **Moved here** — <Predecessor FR and criterion numbers, when a split created this record>

## Source and rationale

<Where this came from and why it is needed>

## Behavior

<Observable behavior only>

## Acceptance criteria

### AC-01

<One Given/When/Then assertion>

## Open issues

<Unresolved decisions or values; write "None." rather than omitting the section>

## Out of scope

<Explicit non-goals and rules owned by other records; write "None." rather than omitting the section>
```

- Frontmatter fields come first, before the title, in exactly this order: `status`, `priority`, `status_note`, `components`, `traces_to`, `successor`.
  Omit optional fields rather than leaving them empty; `traces_to` appears only when the record traces to something, and `status_note` and `successor` follow the conditions below.
- **status** is `accepted`, `proposed`, `mixed` or `superseded`, so the accepted baseline can be read from the frontmatter.
  Use `mixed` when accepted and proposed statements coexist in this record, and label each differing Behavior paragraph or acceptance criterion in the body — for example a `**Proposed**` paragraph lead-in or an `### AC-02 · Proposed` heading.
  A wholly `accepted` or `proposed` record needs no per-statement labels.
  A proposed mechanism cited from an ADR does not relabel the accepted outcome it implements, so it does not by itself make a record `mixed`.
- **priority** is the MoSCoW priority for the first SET offering: `must` for the core classroom workflow, `should` for behavior needed in that workflow but with a workable alternative, `could` for deferrable behavior and `wont` for behavior agreed to be excluded from the first offering.
  Every active record carries a priority; omit it for a `superseded` record, whose successor carries its own.
- **status_note** is a folded string (`>-`) required whenever the status does not cover the whole record: always for `mixed` records, and for `accepted` or `proposed` records whose scope is qualified or whose parts are specified in linked records.
  It enumerates the accepted and proposed parts, using Markdown links instead of bare identifiers.
  Omit it when the status covers the whole record without qualification.
  [FR-003](fr/FR-003.md) is the migrated example.
- **components** lists each component once, as plain strings, with names copied verbatim until the architecture glossary normalizes them.
- **traces_to** lists related requirements, constraints, quality requirements and ADRs as quoted Markdown-link strings.
  It does not replace Source and rationale.
- **successor** lists the replacing records as quoted Markdown-link strings and is required exactly when the status is `superseded`.
  The record body explains why it was replaced, and the record moves to the Inactive index below.
- **Source and rationale** is a body section before Behavior.
  It says where the requirement came from (a lab workflow, an interview decision, a linked record) and why it is needed.
- `Moved here` and `Moved to successor FRs` lines stay in the body under the title.
  They map the predecessor FR and criterion numbers when a split creates a record or moves criteria into it.
- **Behavior**, **Open issues** and **Out of scope** are separate top-level sections.
  Behavior states observable behavior only; unresolved decisions and values go under Open issues, and non-goals or rules owned elsewhere go under Out of scope.
  Additional subsections inside Behavior are welcome, but Open issues and Out of scope must not be folded into it.

## Hygiene rules

- **Size.**
  Review a record for splitting when it has more than roughly 10 acceptance criteria, more than 2 actors or more than 2 components.
  Actors are the roles that initiate or observe the behavior; components are the entries in the frontmatter `components` list.
  Split at a cohesive seam, or record in Source and rationale why the parts must stay together.
- **One assertion per acceptance criterion.**
  Each criterion gives one verdict that can pass or fail on its own.
  Shared setup is fine; outcomes that can fail independently belong in separate criteria.
- **Single-source duplicated rules.**
  State each rule once in its owning requirement, constraint, quality requirement or ADR.
  Other records link to it and name only the scope that applies to them; they do not restate its values or parameters.
- **Mechanism belongs in ADRs.**
  Functional requirements state outcomes, errors and timing that actors can observe.
  How a result is stored, transported or identified internally — generated IDs, queue and retry mechanics, output plumbing — belongs in an ADR that the requirement links to.
  If a change would be invisible to every actor, it is mechanism, not behavior.
- **Cross-links target headings, not criterion anchors.**
  Link to the requirement plus a heading anchor (for example `FR-021.md#behavior` or a named subsection slug), not to an individual `#ac-NN` anchor that renumbering breaks.
- **Stable criterion numbers.**
  Acceptance-criterion numbers are unique within a record.
  When criteria move in a split, the predecessor keeps its retained numbers and the receiving record renumbers its own criteria from `AC-01`, with the `Moved` line under the title recording the mapping.

Existing records keep their established structure; new and substantially edited records follow this template.
Records that still carry bold header fields keep them until migrated to frontmatter.
Renaming a field or a status in an existing record must not change its normative content, and neither must converting its header to frontmatter.

## Checklist

- [ ] Frontmatter present in template order with valid `status` and `priority` values, a linked `status_note` where the status needs qualification, a `successor` when superseded, and no empty optional fields or duplicated header fields in the body.
- [ ] Size reviewed against the splitting triggers; one assertion per acceptance criterion.
- [ ] Duplicated rules linked, not restated; mechanisms deferred to ADRs.
- [ ] Cross-links target FR plus heading; Source and rationale, Behavior, Open issues and Out of scope kept separate.
- [ ] Criterion IDs unique, with split mappings recorded in the `Moved` lines, and the index below plus the [review table](../README.md) updated so every link resolves and the index Status and Priority columns match the frontmatter.

## Active

Status and priority mirror each record's frontmatter once migrated.
Until then, the Status column shows the header status and Priority shows `—`.

| FR                     | Title                                                                | Status   | Priority | Components                                                                             |
| ---------------------- | -------------------------------------------------------------------- | -------- | -------- | -------------------------------------------------------------------------------------- |
| [FR-001](fr/FR-001.md) | Reproduce a defect                                                   | proposed | —        | Local workspace                                                                        |
| [FR-002](fr/FR-002.md) | Check a repair                                                       | proposed | —        | Local workspace                                                                        |
| [FR-003](fr/FR-003.md) | Verify a submission in the background                                | accepted | must     | Web application, VS Code extension, verification worker                                |
| [FR-004](fr/FR-004.md) | Open an assignment in VS Code                                        | mixed    | —        | Gym API, VS Code workspace extension                                                   |
| [FR-005](fr/FR-005.md) | Submit saved files from VS Code                                      | accepted | —        | VS Code workspace extension, Gym API                                                   |
| [FR-006](fr/FR-006.md) | Author an exercise in VS Code                                        | mixed    | —        | VS Code workspace extension, Gym API                                                   |
| [FR-007](fr/FR-007.md) | Keep assignments on the published revision                           | accepted | —        | Gym API, VS Code workspace extension, verification worker                              |
| [FR-008](fr/FR-008.md) | Restrict exercise access to assignments                              | accepted | —        | Gym API, web application, VS Code extension                                            |
| [FR-009](fr/FR-009.md) | Keep attempts tied to assignments                                    | accepted | —        | Gym API, web application, VS Code extension                                            |
| [FR-010](fr/FR-010.md) | Create and validate exercises locally                                | accepted | —        | Exercise specification, template, agent instructions and local validator               |
| [FR-011](fr/FR-011.md) | Prepare a multi-file Python exercise                                 | accepted | —        | VS Code workspace extension, local validator, publication service, verification worker |
| [FR-012](fr/FR-012.md) | Limit solution uploads                                               | accepted | —        | VS Code workspace extension, Gym API                                                   |
| [FR-013](fr/FR-013.md) | Allow repeated submissions with a cooldown                           | accepted | —        | Gym API, VS Code workspace extension                                                   |
| [FR-014](fr/FR-014.md) | Make deadlines optional and accept late submissions                  | accepted | —        | Gym API, student and teacher views                                                     |
| [FR-015](fr/FR-015.md) | Export assignment results as CSV                                     | accepted | —        | Gym API, teacher web interface                                                         |
| [FR-016](fr/FR-016.md) | Register and join a group without email                              | accepted | —        | Gym API, web application, administrator CLI                                            |
| [FR-017](fr/FR-017.md) | Administer accounts through the CLI                                  | accepted | —        | Administrator CLI, account management use cases                                        |
| [FR-018](fr/FR-018.md) | Sign in to VS Code through the browser                               | mixed    | —        | VS Code extension, Gym web application, Gym API                                        |
| [FR-019](fr/FR-019.md) | Create an assignment for one group                                   | accepted | —        | Gym API, teacher web interface                                                         |
| [FR-020](fr/FR-020.md) | Initialize lab data on first deployment                              | accepted | —        | Local Gym instance, deployment script, administrator CLI                               |
| [FR-021](fr/FR-021.md) | Schedule verification work on one VM                                 | accepted | —        | Gym API, verification worker                                                           |
| [FR-022](fr/FR-022.md) | Give hidden-test feedback without disclosing details                 | mixed    | —        | Web application, VS Code extension, verification worker                                |
| [FR-023](fr/FR-023.md) | End a check that exceeds a resource limit                            | accepted | —        | Web application, VS Code extension, verification worker                                |
| [FR-024](fr/FR-024.md) | Retry an infrastructure failure once and ignore duplicate deliveries | accepted | —        | Web application, VS Code extension, verification worker                                |
| [FR-025](fr/FR-025.md) | Report a verification error with a reference ID                      | accepted | —        | Web application, VS Code extension, verification worker                                |
| [FR-026](fr/FR-026.md) | Confirm hidden-test labels before publication                        | accepted | —        | VS Code workspace extension, Gym API                                                   |
| [FR-027](fr/FR-027.md) | Validate an exercise before publication                              | accepted | —        | VS Code workspace extension, local validator, Gym API, verification worker             |
| [FR-028](fr/FR-028.md) | Offer optional sample data with `./lab seed`                         | accepted | —        | Deployment script, administrator CLI                                                   |
| [FR-029](fr/FR-029.md) | Inspect submitted files for an assignment                            | accepted | —        | Gym API, teacher web interface                                                         |
| [FR-030](fr/FR-030.md) | Recover an interrupted submission and follow its attempt             | accepted | —        | VS Code workspace extension, Gym API                                                   |
| [FR-031](fr/FR-031.md) | Manage invitation codes and removals                                 | accepted | —        | Gym API, web application                                                               |

## Inactive

| FR  | Title | Reason | Successor |
| --- | ----- | ------ | --------- |
