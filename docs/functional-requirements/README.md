# Functional requirements

Active requirements describe behavior in the current scope.
Each record identifies accepted behavior and details still under review.

## Record template

Copy this skeleton for a new requirement.
Header fields come first, in this order:

```markdown
# FR-NNN · <Title>

- **Status** — Accepted | Proposed | Mixed. <Which statements are accepted or proposed>
- **Priority** — High | Medium | Low. <First-SET-offering rationale>
- **Source/rationale** — <Where this came from and why it is needed>
- **Traces to** — <Related requirements, constraints, quality requirements and ADRs>
- **Components** — <Each component once>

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

- **Status** is stated per statement.
  Start the field with exactly one of `Accepted`, `Proposed` or `Mixed`, so the accepted baseline can be read from the header.
  A wholly `Accepted` or `Proposed` record needs no per-statement labels.
  In a `Mixed` record, label each differing Behavior paragraph or acceptance criterion — for example a `**Proposed**` paragraph lead-in or an `### AC-02 · Proposed` heading — and enumerate the accepted and proposed parts in the Status field.
  A proposed mechanism cited from an ADR does not relabel the accepted outcome it implements.
- **Priority** is the requirement's priority for the first SET offering: `High` for the core classroom workflow, `Medium` for behavior needed in that workflow but with a workable alternative, and `Low` for deferrable behavior.
- **Source/rationale** says where the requirement came from (a lab workflow, an interview decision, a linked record) and why it is needed.
  **Traces to** lists related records; it does not replace the source or rationale.
  When a split creates a record or moves criteria into it, add a `Moved here` or `Moved to successor FRs` line after **Components** mapping the predecessor FR and criterion numbers.
- The component field is always named **Components** — not `Container` or `Containers`.
- **Behavior**, **Open issues** and **Out of scope** are separate top-level sections.
  Behavior states observable behavior only; unresolved decisions and values go under Open issues, and non-goals or rules owned elsewhere go under Out of scope.
  Additional subsections inside Behavior are welcome, but Open issues and Out of scope must not be folded into it.

## Hygiene rules

- **Size.**
  Review a record for splitting when it has more than roughly 10 acceptance criteria, more than 2 actors or more than 2 components.
  Actors are the roles that initiate or observe the behavior; components are the entries in the **Components** field.
  Split at a cohesive seam, or record in Source/rationale why the parts must stay together.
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
  When criteria move in a split, the predecessor keeps its retained numbers and the receiving record renumbers its own criteria from `AC-01`, with the `Moved` line above recording the mapping.

Existing records keep their established structure; new and substantially edited records follow this template.
Renaming a field or a status in an existing record must not change its normative content.

## Checklist

- [ ] Header fields present in template order, with per-statement `Accepted`/`Proposed` status and the uniform **Components** field name.
- [ ] Size reviewed against the splitting triggers; one assertion per acceptance criterion.
- [ ] Duplicated rules linked, not restated; mechanisms deferred to ADRs.
- [ ] Cross-links target FR plus heading; Behavior, Open issues and Out of scope kept separate.
- [ ] Criterion IDs unique, with split mappings recorded, and the index below plus the [review table](../README.md) updated so every link resolves.

## Active

| FR                     | Title                                                                | Components                                                                             |
| ---------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [FR-001](fr/FR-001.md) | Reproduce a defect                                                   | Local workspace                                                                        |
| [FR-002](fr/FR-002.md) | Check a repair                                                       | Local workspace                                                                        |
| [FR-003](fr/FR-003.md) | Verify a submission in the background                                | Web application, VS Code extension, verification worker                                |
| [FR-004](fr/FR-004.md) | Open an assignment in VS Code                                        | Gym API, VS Code workspace extension                                                   |
| [FR-005](fr/FR-005.md) | Submit saved files from VS Code                                      | VS Code workspace extension, Gym API                                                   |
| [FR-006](fr/FR-006.md) | Author an exercise in VS Code                                        | VS Code workspace extension, Gym API                                                   |
| [FR-007](fr/FR-007.md) | Keep assignments on the published revision                           | Gym API, VS Code workspace extension, verification worker                              |
| [FR-008](fr/FR-008.md) | Restrict exercise access to assignments                              | Gym API, web application, VS Code extension                                            |
| [FR-009](fr/FR-009.md) | Keep attempts tied to assignments                                    | Gym API, web application, VS Code extension                                            |
| [FR-010](fr/FR-010.md) | Create and validate exercises locally                                | Exercise specification, template, agent instructions and local validator               |
| [FR-011](fr/FR-011.md) | Prepare a multi-file Python exercise                                 | VS Code workspace extension, local validator, publication service, verification worker |
| [FR-012](fr/FR-012.md) | Limit solution uploads                                               | VS Code workspace extension, Gym API                                                   |
| [FR-013](fr/FR-013.md) | Allow repeated submissions with a cooldown                           | Gym API, VS Code workspace extension                                                   |
| [FR-014](fr/FR-014.md) | Make deadlines optional and accept late submissions                  | Gym API, student and teacher views                                                     |
| [FR-015](fr/FR-015.md) | Export assignment results as CSV                                     | Gym API, teacher web interface                                                         |
| [FR-016](fr/FR-016.md) | Register and join a group without email                              | Gym API, web application, administrator CLI                                            |
| [FR-017](fr/FR-017.md) | Administer accounts through the CLI                                  | Administrator CLI, account management use cases                                        |
| [FR-018](fr/FR-018.md) | Sign in to VS Code through the browser                               | VS Code extension, Gym web application, Gym API                                        |
| [FR-019](fr/FR-019.md) | Create an assignment for one group                                   | Gym API, teacher web interface                                                         |
| [FR-020](fr/FR-020.md) | Initialize lab data on first deployment                              | Local Gym instance, deployment script, administrator CLI                               |
| [FR-021](fr/FR-021.md) | Schedule verification work on one VM                                 | Gym API, verification worker                                                           |
| [FR-022](fr/FR-022.md) | Give hidden-test feedback without disclosing details                 | Web application, VS Code extension, verification worker                                |
| [FR-023](fr/FR-023.md) | End a check that exceeds a resource limit                            | Web application, VS Code extension, verification worker                                |
| [FR-024](fr/FR-024.md) | Retry an infrastructure failure once and ignore duplicate deliveries | Web application, VS Code extension, verification worker                                |
| [FR-025](fr/FR-025.md) | Report a verification error with a reference ID                      | Web application, VS Code extension, verification worker                                |
| [FR-026](fr/FR-026.md) | Confirm hidden-test labels before publication                        | VS Code workspace extension, Gym API                                                   |
| [FR-027](fr/FR-027.md) | Validate an exercise before publication                              | VS Code workspace extension, local validator, Gym API, verification worker             |
| [FR-028](fr/FR-028.md) | Offer optional sample data with `./lab seed`                         | Deployment script, administrator CLI                                                   |
| [FR-029](fr/FR-029.md) | Inspect submitted files for an assignment                            | Gym API, teacher web interface                                                         |
| [FR-030](fr/FR-030.md) | Recover an interrupted submission and follow its attempt             | VS Code workspace extension, Gym API                                                   |
| [FR-031](fr/FR-031.md) | Manage invitation codes and removals                                 | Gym API, web application                                                               |

## Inactive

| FR  | Title | Reason | Successor |
| --- | ----- | ------ | --------- |
