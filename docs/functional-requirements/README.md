# Functional requirements

Active requirements describe behavior in the current scope.
Each record identifies accepted behavior and details still under review.
See the [Gym glossary](../glossary.md) for terms used across requirements.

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
- **Behavior**, **Open issues** and **Out of scope** are separate top-level sections.
  Behavior states observable behavior only; unresolved decisions and values go under Open issues, and non-goals or rules owned elsewhere go under Out of scope.
  Additional subsections inside Behavior are welcome, but Open issues and Out of scope must not be folded into it.

## Hygiene rules

- **Choose the owner before adding a criterion.**
  Create a requirement when the change introduces a new user goal, a trigger that can occur independently, a separate recovery policy or behavior shared by several workflows.
  Link other workflows to the owner of a shared rule.
  For example, [refreshing assignments](fr/FR-045.md#behavior) can happen on window focus without opening an assignment, and both submission checks and publication validation rely on [one scheduler](fr/FR-021.md#behavior).
  Keep an edge case in the existing requirement when it changes only the circumstances of the same outcome.
  For example, a second folder name collision still tests whether [opening an assignment](fr/FR-004.md#behavior) preserves unrelated files.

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
- **Criterion numbering.**
  Number acceptance criteria consecutively from `AC-01` within each record.
  After a split, renumber each affected record independently and leave the mapping to earlier numbers in Git history.

Existing records keep their established structure; new and substantially edited records follow this template.
Header fields live in frontmatter, not in a bold header list in the body.
Renaming a field or a status in an existing record must not change its normative content, and neither must converting its header to frontmatter.

## Checklist

- [ ] Frontmatter present in template order with valid `status` and `priority` values, a linked `status_note` where the status needs qualification, a `successor` when superseded, and no empty optional fields or duplicated header fields in the body.
- [ ] Size reviewed against the splitting triggers; one assertion per acceptance criterion.
- [ ] Duplicated rules linked, not restated; mechanisms deferred to ADRs.
- [ ] Cross-links target FR plus heading; Source and rationale, Behavior, Open issues and Out of scope kept separate.
- [ ] Criteria numbered consecutively from `AC-01` and the index below plus the [review table](../README.md) updated so every link resolves and the index Status and Priority columns match the frontmatter.

## Active

Status and priority mirror each record's frontmatter.

| FR                     | Title                                                 | Status   | Priority | Components                                                                             | Review question                                                                                        |
| ---------------------- | ----------------------------------------------------- | -------- | -------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [FR-001](fr/FR-001.md) | Reproduce a defect                                    | accepted | should   | Local workspace                                                                        | Can the learner see which result was wrong and repeat the failure?                                     |
| [FR-002](fr/FR-002.md) | Check a repair                                        | accepted | should   | Local workspace                                                                        | Can the learner distinguish a passing check from a broken test run?                                    |
| [FR-003](fr/FR-003.md) | Verify a submission in the background                 | accepted | must     | verification worker                                                                    | How do the two test suites determine the result?                                                       |
| [FR-004](fr/FR-004.md) | Open an assignment in VS Code                         | accepted | must     | Gym API, VS Code workspace extension                                                   | Where do files go, and what happens to saved edits?                                                    |
| [FR-005](fr/FR-005.md) | Submit saved files from VS Code                       | accepted | must     | VS Code workspace extension, Gym API                                                   | Which version is checked when saved edits differ from Git history?                                     |
| [FR-006](fr/FR-006.md) | Author an exercise in VS Code                         | accepted | must     | VS Code workspace extension, local validator                                           | Can instructors check changes before uploading them?                                                   |
| [FR-007](fr/FR-007.md) | Keep assignments on the published revision            | accepted | must     | Gym API, VS Code workspace extension, verification worker                              | What happens to existing work when an instructor publishes an update?                                  |
| [FR-008](fr/FR-008.md) | Restrict exercise access to assignments               | accepted | must     | Gym API, web application, VS Code extension                                            | Does publication alone give learners access?                                                           |
| [FR-009](fr/FR-009.md) | Authorize submissions by assignment                   | accepted | must     | Gym API                                                                                | Can a learner submit with only a revision ID?                                                          |
| [FR-010](fr/FR-010.md) | Create exercises locally                              | accepted | should   | Exercise specification, template, agent instructions                                   | Can authors work offline without a Gym account or AI provider?                                         |
| [FR-011](fr/FR-011.md) | Use a consistent Python runtime                       | accepted | must     | VS Code workspace extension, local validator, publication service, verification worker | How do local tools and server checks use compatible packages?                                          |
| [FR-012](fr/FR-012.md) | Limit solution uploads                                | accepted | must     | VS Code workspace extension, Gym API                                                   | What happens when one file or the entire solution exceeds a limit?                                     |
| [FR-013](fr/FR-013.md) | Allow repeated submissions with a cooldown            | accepted | should   | Gym API, VS Code workspace extension                                                   | When can a learner submit again?                                                                       |
| [FR-014](fr/FR-014.md) | Make deadlines optional and accept late submissions   | accepted | should   | Gym API, learner and instructor views                                                  | Which timestamp determines whether an attempt is late?                                                 |
| [FR-015](fr/FR-015.md) | Export assignment results as CSV                      | accepted | should   | Gym API, instructor web interface                                                      | Which local attempts appear in the assigning instructor's CSV, with which fields?                      |
| [FR-016](fr/FR-016.md) | Register a learner without email                      | accepted | must     | Gym API, web application                                                               | How does a new learner join the first group?                                                           |
| [FR-017](fr/FR-017.md) | Create an instructor through the CLI                  | accepted | should   | Administrator CLI, account management use cases                                        | How does an operator provision an instructor?                                                          |
| [FR-018](fr/FR-018.md) | Sign in to VS Code through the browser                | accepted | must     | VS Code extension, Gym web application, Gym API                                        | Which installation can use an approval, and when does it expire?                                       |
| [FR-019](fr/FR-019.md) | Create an assignment for one group                    | accepted | must     | Gym API, instructor web interface                                                      | Can two groups use the same revision with separate deadlines and results?                              |
| [FR-020](fr/FR-020.md) | Initialize lab data on first deployment               | accepted | must     | Local Gym instance, deployment script, administrator CLI                               | How does first deployment load required lab records exactly once, and what happens on retry?           |
| [FR-021](fr/FR-021.md) | Schedule verification work on one VM                  | accepted | must     | Gym API, verification worker                                                           | Which check runs next, including after a restart?                                                      |
| [FR-022](fr/FR-022.md) | Give hidden-test feedback without disclosing details  | accepted | must     | Web application, VS Code extension, verification worker                                | What does a learner see for a failed hidden test, and what is withheld?                                |
| [FR-023](fr/FR-023.md) | Stop a solution at the execution limit                | accepted | must     | Web application, VS Code extension, verification worker                                | When does the shared timer expire?                                                                     |
| [FR-024](fr/FR-024.md) | Retry a submission after infrastructure failure       | accepted | should   | Web application, VS Code extension, verification worker                                | Which failures trigger a retry, and what happens if it fails?                                          |
| [FR-025](fr/FR-025.md) | Report a verification error with a reference ID       | accepted | should   | Web application, VS Code extension, verification worker                                | What does a learner see when verification ends without a usable result?                                |
| [FR-026](fr/FR-026.md) | Confirm hidden-test labels before publication         | accepted | must     | VS Code workspace extension, Gym API                                                   | Can the instructor review the exact learner-facing label and block a disclosure before publication?    |
| [FR-027](fr/FR-027.md) | Validate an exercise before publication               | accepted | must     | VS Code workspace extension, local validator, Gym API, verification worker             | Does the exercise pass the same four-run validation gate locally and on the server before publication? |
| [FR-028](fr/FR-028.md) | Offer optional sample data with `./lab seed`          | accepted | could    | Deployment script, administrator CLI                                                   | How does `./lab seed` create the example once, and what happens on conflict or repeat?                 |
| [FR-029](fr/FR-029.md) | Inspect submitted files for an assignment             | accepted | should   | Gym API, instructor web interface                                                      | Can the assigning instructor open the exact files behind every attempt, including after deactivation?  |
| [FR-030](fr/FR-030.md) | Recover an interrupted submission                     | accepted | should   | VS Code workspace extension, Gym API                                                   | How can learners confirm acceptance after losing a response?                                           |
| [FR-031](fr/FR-031.md) | Manage invitation codes                               | accepted | should   | Gym API, web application                                                               | Can an instructor invalidate an invitation code?                                                       |
| [FR-032](fr/FR-032.md) | Initialize local Git history                          | accepted | must     | VS Code workspace extension                                                            | What baseline can learners compare their edits against if Git has no configured identity?              |
| [FR-033](fr/FR-033.md) | Recover a missing working copy                        | accepted | must     | VS Code workspace extension                                                            | How can a learner reconnect a moved folder without linking the wrong assignment?                       |
| [FR-034](fr/FR-034.md) | Open or reuse an assignment window                    | accepted | must     | VS Code workspace extension                                                            | Which window opens for the selected assignment?                                                        |
| [FR-035](fr/FR-035.md) | Run visible tests and save pending edits              | accepted | must     | VS Code workspace extension                                                            | Which edits must reach disk before a test run or retry?                                                |
| [FR-036](fr/FR-036.md) | Control local test runs                               | accepted | must     | VS Code workspace extension                                                            | How can a learner stop or repeat a run and review its output?                                          |
| [FR-037](fr/FR-037.md) | Debug visible tests                                   | accepted | must     | VS Code workspace extension                                                            | Can learners inspect one test or the whole suite using the project interpreter?                        |
| [FR-038](fr/FR-038.md) | Identify the publisher and execution host             | accepted | must     | VS Code workspace extension                                                            | What does the learner see before the folder first opens?                                               |
| [FR-039](fr/FR-039.md) | Customize workspace configuration                     | accepted | must     | Gym API, VS Code workspace extension                                                   | Which defaults apply to Python files, and which local edits survive reopening?                         |
| [FR-040](fr/FR-040.md) | Preview, back up and restore configuration            | accepted | must     | VS Code workspace extension                                                            | How does Gym protect unsaved changes during restoration and retries?                                   |
| [FR-041](fr/FR-041.md) | Retrieve configuration for restoration                | accepted | must     | Gym API, VS Code workspace extension                                                   | Which version is available offline, and what if the recovery copy is corrupt?                          |
| [FR-042](fr/FR-042.md) | Continue local work during a server outage            | accepted | must     | Gym API, VS Code workspace extension                                                   | Which actions remain available, and what refreshes after reconnection?                                 |
| [FR-043](fr/FR-043.md) | Isolate working copies across accounts                | accepted | must     | Gym API, VS Code workspace extension                                                   | Which folder opens when two accounts share an assignment?                                              |
| [FR-044](fr/FR-044.md) | List assignments by group                             | accepted | must     | VS Code workspace extension                                                            | How can learners distinguish two assignments of the same revision?                                     |
| [FR-045](fr/FR-045.md) | Refresh assignments                                   | accepted | must     | Gym API, VS Code workspace extension                                                   | Which requests share a follow-up refresh?                                                              |
| [FR-046](fr/FR-046.md) | Show assignment loading and recovery states           | accepted | must     | VS Code workspace extension                                                            | How does the sidebar distinguish an empty list from a failed refresh?                                  |
| [FR-047](fr/FR-047.md) | Display assignment deadlines                          | accepted | must     | VS Code workspace extension                                                            | Which time zone applies in a remote window?                                                            |
| [FR-048](fr/FR-048.md) | Track accepted attempts                               | accepted | should   | VS Code workspace extension, Gym API                                                   | How do learners find results after a restart?                                                          |
| [FR-049](fr/FR-049.md) | Submit while acceptance is unconfirmed                | accepted | should   | VS Code workspace extension, Gym API                                                   | How does a newer submission affect recovery of an earlier one?                                         |
| [FR-050](fr/FR-050.md) | Pause and resume submission tracking                  | accepted | should   | VS Code workspace extension, Gym API                                                   | Which checks resume when access returns?                                                               |
| [FR-051](fr/FR-051.md) | Restrict Gym commands to the working copy’s owner     | accepted | must     | VS Code workspace extension                                                            | Which commands remain available in another account’s copy?                                             |
| [FR-052](fr/FR-052.md) | Handle operations in progress when accounts change    | accepted | must     | VS Code workspace extension                                                            | Which operations continue and which require a new request?                                             |
| [FR-053](fr/FR-053.md) | Remove members and control rejoining                  | accepted | should   | Gym API, web application                                                               | When can a removed learner rejoin?                                                                     |
| [FR-054](fr/FR-054.md) | Update workspace access after membership changes      | accepted | should   | Gym API, VS Code workspace extension                                                   | What can a learner do locally after removal and after rejoining?                                       |
| [FR-055](fr/FR-055.md) | Accept submissions durably                            | accepted | must     | Gym API                                                                                | When can the learner rely on an attempt ID?                                                            |
| [FR-056](fr/FR-056.md) | Retain accepted submission snapshots                  | accepted | must     | Gym API, verification worker                                                           | Which files survive retries and workspace cleanup?                                                     |
| [FR-057](fr/FR-057.md) | Show verification status                              | accepted | must     | Web application, VS Code extension                                                     | Which labels and transitions do learners and instructors see?                                          |
| [FR-058](fr/FR-058.md) | Recover publication after interruptions               | accepted | must     | Gym API, verification worker                                                           | When must the instructor publish again?                                                                |
| [FR-059](fr/FR-059.md) | Ignore duplicate verification jobs                    | accepted | should   | verification worker                                                                    | What prevents a repeated job from changing a result?                                                   |
| [FR-060](fr/FR-060.md) | Support Python tests with state, exceptions and files | accepted | must     | local validator, verification worker                                                   | Which Python behaviors can exercise authors test?                                                      |
| [FR-061](fr/FR-061.md) | Retry Python environment setup                        | accepted | must     | VS Code workspace extension                                                            | How can learners recover without downloading again?                                                    |
| [FR-062](fr/FR-062.md) | Separate assignments in a combined workspace          | accepted | must     | VS Code workspace extension                                                            | How can learners separate folders and save only the selected edits?                                    |
| [FR-063](fr/FR-063.md) | Check terminal availability before running tests      | accepted | must     | VS Code workspace extension                                                            | What happens when the terminal is busy or its activity is unknown?                                     |
| [FR-064](fr/FR-064.md) | Sign out of one VS Code installation                  | accepted | must     | VS Code extension, Gym API                                                             | Which sessions survive local sign-out?                                                                 |
| [FR-065](fr/FR-065.md) | Publish an exercise revision                          | accepted | must     | VS Code workspace extension, Gym API                                                   | Who can publish, and what survives a failed request?                                                   |
| [FR-066](fr/FR-066.md) | Reset a password through the CLI                      | accepted | should   | Administrator CLI, account management use cases                                        | How does an account holder recover access without email?                                               |
| [FR-067](fr/FR-067.md) | Deactivate or reactivate an account through the CLI   | accepted | should   | Administrator CLI, account management use cases                                        | What access survives deactivation and reactivation?                                                    |
| [FR-068](fr/FR-068.md) | Join another group                                    | accepted | must     | Gym API, web application                                                               | How can a learner add a group to an existing account?                                                  |
| [FR-069](fr/FR-069.md) | Display acceptance times                              | accepted | should   | learner and instructor views                                                           | How precisely do both clients show when the server accepted an attempt?                                |
| [FR-070](fr/FR-070.md) | Display deadlines in the browser                      | accepted | should   | learner and instructor views                                                           | Which local time does a viewer see for a deadline?                                                     |
| [FR-071](fr/FR-071.md) | Enter an assignment deadline                          | accepted | must     | instructor web interface                                                               | How does the form handle skipped or repeated local times?                                              |
| [FR-072](fr/FR-072.md) | Authorize access to recorded attempts                 | accepted | must     | Gym API, web application                                                               | Who can see results and files when assignments share a revision?                                       |
| [FR-073](fr/FR-073.md) | Retrieve files from an earlier attempt                | accepted | must     | Gym API                                                                                | Which files can the learner recover by attempt ID?                                                     |
| [FR-074](fr/FR-074.md) | Check exercise structure locally                      | accepted | should   | local validator                                                                        | Can authors find missing files and metadata without executing code?                                    |
| [FR-075](fr/FR-075.md) | Run exercise validation locally                       | accepted | should   | local validator                                                                        | How are failures and inconsistent runs reported to the author?                                         |
| [FR-076](fr/FR-076.md) | Select files for a solution snapshot                  | accepted | must     | VS Code workspace extension, Gym API                                                   | Which saved files reach verification?                                                                  |
| [FR-077](fr/FR-077.md) | Report confirmed memory limit termination             | accepted | must     | Web application, VS Code extension, verification worker                                | What distinguishes a memory termination from an incomplete report?                                     |
| [FR-078](fr/FR-078.md) | Enforce workspace trust                               | accepted | must     | VS Code workspace extension                                                            | What can learners inspect before trusting an exercise?                                                 |
| [FR-079](fr/FR-079.md) | Refresh an open attempt                               | accepted | must     | Web application, VS Code extension                                                     | When does a learner’s view stop updating?                                                              |
| [FR-080](fr/FR-080.md) | Resolve conflicting edits across windows              | accepted | must     | VS Code workspace extension                                                            | What happens before saving two different versions of the same file?                                    |
| [FR-081](fr/FR-081.md) | Revoke a VS Code session from the browser             | accepted | must     | VS Code extension, Gym web application, Gym API                                        | How can a user end access on a different installation?                                                 |
| [FR-082](fr/FR-082.md) | Retry a failed CSV export                             | accepted | should   | Gym API, instructor web interface                                                      | What changes when the instructor retries a failed export?                                              |
| [FR-083](fr/FR-083.md) | Recover an export retry after sign-in                 | accepted | should   | Gym API, instructor web interface                                                      | When can the instructor resume an export after signing in again?                                       |
| [FR-084](fr/FR-084.md) | Browse assignment attempts by learner                 | accepted | should   | Gym API, instructor web interface                                                      | How can an instructor follow one learner’s submissions in assignment history?                          |
| [FR-085](fr/FR-085.md) | Refresh assignment history                            | accepted | should   | Gym API, instructor web interface                                                      | When does assignment history refresh and which learner stays selected?                                 |
| [FR-086](fr/FR-086.md) | Load assignment history and explain empty results     | accepted | should   | Gym API, instructor web interface                                                      | How does the instructor distinguish a failed load, an empty group and no submissions?                  |
| [FR-087](fr/FR-087.md) | Navigate files in a submission comparison             | accepted | should   | instructor web interface                                                               | Can an instructor find changed files including empty and removed modules?                              |
| [FR-088](fr/FR-088.md) | Resume an instructor’s submission review              | accepted | should   | Gym API, instructor web interface                                                      | Can the instructor resume an attempt without exposing files after an account change?                   |
| [FR-089](fr/FR-089.md) | Check isolation before accepting and running work     | accepted | must     | Deployment script, Gym API, verification worker, web application, VS Code extension    | What happens if the VM cannot enforce a required control?                                              |

## Inactive

| FR  | Title | Reason | Successor |
| --- | ----- | ------ | --------- |
