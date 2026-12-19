# Debugging Gym

See the [glossary](glossary.md) for how exercises, assignments and attempts fit together.
Start with the [project context](context.md) for the teaching goals and the [constraints register](constraints/README.md) for the limits that shape the design.

Debugging Gym lets learners practise debugging by repairing faulty programs.
SET students should be able to inspect and troubleshoot its services using tools they can reuse in SWP.
Course maintainers use Nix to supply the environment.
[QR-003](quality-requirements/qr/QR-003.md) describes how to check classroom readiness.

## Independent educational instances

Each SET student runs a complete Gym instance on their own course VM and can try all three roles.
The [administrator](glossary.md#administrator) manages accounts, the [instructor](glossary.md#instructor) assigns exercises and the [learner](glossary.md#learner) solves them.
For example, a student can create an instructor account through the CLI and use it to publish and assign an exercise.
They can then submit a repair as a learner and switch back to the instructor account to review it.

The server and verification worker run on that VM.
Accounts, groups, assignments, attempts and reports belong to the instance.
The workflow requires no shared Gym server or course staff access to student VMs.
SET assessment happens separately.
The VM owner can inspect files and change local records.
Hidden tests are withheld from the learner role through the application, but the VM owner can inspect them.

Local test discovery, execution and debugging run with the permissions of the operating system account on the laptop or VM.
This depends on the [assumption that instructors publish exercises free of malicious code](assumptions/asm/ASM-003.md).

Before the first open, Gym [identifies the publishing account and execution host](functional-requirements/fr/FR-004.md#ac-41).
Learners can [inspect the files in Restricted Mode](functional-requirements/fr/FR-004.md#ac-42) before trusting the workspace.

The application starts empty by default.
The first deployment of each lab loads its required records in one database transaction.
After rollback, rerunning `./lab deploy` retries initialization.
Redeploying preserves student work.
The optional [`./lab seed` command](functional-requirements/fr/FR-028.md) creates an instructor, an enrolled learner and a group with the counting exercise assigned.
Repeating it preserves edits and attempts.
A username conflict on first use leaves the instance unchanged.
The command [rolls back incomplete setup](functional-requirements/fr/FR-028.md#ac-06) and displays separate random passwords once after successful setup.
Recover a lost password through the [administrator CLI](functional-requirements/fr/FR-028.md#ac-05).

## Assignment workflow

Each assignment targets one group and uses one immutable revision of a Python exercise.
Instructors can reuse the revision in separate assignments for other groups.
VS Code opens each assignment in [a separate window](functional-requirements/fr/FR-004.md#ac-17) and focuses the existing window when the learner reopens that working copy.
If a learner [combines assignments in one workspace](functional-requirements/fr/FR-004.md#ac-19), the Gym sidebar explains why testing and submission are disabled there and offers to open an assignment separately.
Before switching windows, the learner can [save the selected assignment’s solution and visible test edits or cancel](functional-requirements/fr/FR-004.md#ac-21).
If the two windows have [conflicting unsaved edits](functional-requirements/fr/FR-004.md#ac-24), Gym pauses before saving and waits for the learner to resolve the conflict and retry.
If the intended exercise folder contains unrelated files, VS Code creates a separate folder alongside it and shows the learner its path.
On first download, [VS Code creates a starter commit](functional-requirements/fr/FR-004.md#behavior) so the learner can compare edits with the original files.
If Git is unavailable or the commit fails, setup pauses and the learner can retry.
If the working folder later goes missing, the learner can locate the existing folder or download a fresh copy of the assigned starter.
VS Code rejects folders linked to other assignments, even when the exercise revision matches.
If VS Code cannot identify a folder’s assignment, it leaves the folder untouched and offers both recovery options again.
A learner opens the exercise, reproduces the reported problem, investigates its cause, checks a repair and submits a solution for the instructor to review.
[Python exercises](functional-requirements/fr/FR-011.md#ac-07) can ask learners to repair a function, trace state across method calls, handle an exception or fix how a program reads and writes files.
Instructors create exercises from a template, edit the files, validate the exercise and publish it through the Gym extension for VS Code.
Before publication, the server checks that the dependency files match the course runtime and that the runtime is available and applies the [validation gate](functional-requirements/fr/FR-027.md) in the offline verification environment.
An accepted publication [continues after VS Code disconnects](functional-requirements/fr/FR-021.md#ac-09).
The instructor can retrieve the outcome after reconnecting.
A queued publication [keeps its files and position across VM restarts](functional-requirements/fr/FR-021.md#ac-10).
A worker crash during validation or a validation container startup failure [ends publication without automatic retry](functional-requirements/fr/FR-021.md#ac-11).
If preparation or validation fails, publication stops and VS Code explains the failure.
The instructor can retry from the local project.
Only instructors can publish revisions.
Learners access published exercises only through assignments to their groups.

This is a product draft for review.
No behavior has been verified in an implementation.
Active records are in scope even when details are still proposed.
Inactive records appear separately in each index.
Identifiers are local to this repository.
Record each decision in the [record type it affects](constraints/README.md#how-to-maintain-the-register).
**Accepted** identifies a choice the Gym has adopted.
**Proposed** identifies an option still under review.
In a mixed record, each label applies only to the stated choice.
Preserve the facts and rationale behind an accepted choice in its record.
When replacing it, mark the old record **Superseded**, explain why and link its successor in the inactive index.
For environmental evidence, include the revision or observation date and the relevant values.
A link to current settings alone cannot explain a past decision.

## Record indexes

- [Functional requirements](functional-requirements/README.md)
- [Quality requirements](quality-requirements/README.md)
- [Architecture](architecture/README.md)
- [Constraints](constraints/README.md)
- [Assumptions](assumptions/README.md)

## Review questions

| Record                                                                                                | Review question                                                                                              |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [FR-001 · Reproduce a defect](functional-requirements/fr/FR-001.md)                                   | Can the learner see which result was wrong and repeat the failure?                                           |
| [FR-002 · Check a repair](functional-requirements/fr/FR-002.md)                                       | Can the learner distinguish a passing check from a broken test run?                                          |
| [FR-003 · Verify a submission](functional-requirements/fr/FR-003.md)                                  | Can the learner track a queued attempt and distinguish test failures from service errors?                    |
| [FR-004 · Open an assignment in VS Code](functional-requirements/fr/FR-004.md)                        | Where do the files go, and what happens to saved edits?                                                      |
| [FR-005 · Submit saved files](functional-requirements/fr/FR-005.md)                                   | Which version is checked when saved edits differ from Git history?                                           |
| [FR-006 · Author an exercise in VS Code](functional-requirements/fr/FR-006.md)                        | Can an instructor validate and publish an exercise from the editor?                                          |
| [FR-007 · Keep assignments on the published revision](functional-requirements/fr/FR-007.md)           | What happens to existing work when an instructor publishes an update?                                        |
| [FR-008 · Restrict exercise access to assignments](functional-requirements/fr/FR-008.md)              | Does publication alone give learners access?                                                                 |
| [FR-009 · Keep attempts tied to assignments](functional-requirements/fr/FR-009.md)                    | What happens when two assignments use the same revision?                                                     |
| [FR-010 · Create and validate exercises locally](functional-requirements/fr/FR-010.md)                | Can SET students create their own exercises without a Gym account or AI provider?                            |
| [FR-011 · Prepare a multi-file Python exercise](functional-requirements/fr/FR-011.md)                 | How do the editor and worker run exercises without package downloads?                                        |
| [FR-012 · Limit solution uploads](functional-requirements/fr/FR-012.md)                               | What happens when one file or the entire solution exceeds a limit?                                           |
| [FR-013 · Allow repeated submissions](functional-requirements/fr/FR-013.md)                           | When can a learner submit again?                                                                             |
| [FR-014 · Make deadlines optional and accept late submissions](functional-requirements/fr/FR-014.md)  | Which timestamp determines whether an attempt is late?                                                       |
| [FR-015 · Export assignment results as CSV](functional-requirements/fr/FR-015.md)                     | Which local attempts appear in the assigning instructor's CSV, with which fields?                            |
| [FR-016 · Register and join a group](functional-requirements/fr/FR-016.md)                            | How does an instructor enroll a class without email?                                                         |
| [FR-017 · Administer accounts through the CLI](functional-requirements/fr/FR-017.md)                  | Which account operations require an administrator?                                                           |
| [FR-018 · Sign in to VS Code through the browser](functional-requirements/fr/FR-018.md)               | How do learners and instructors authorize the extension and end its access?                                  |
| [FR-019 · Create an assignment for one group](functional-requirements/fr/FR-019.md)                   | Can two groups use the same revision with separate deadlines and results?                                    |
| [FR-020 · Initialize lab data on first deployment](functional-requirements/fr/FR-020.md)              | How does first deployment load required lab records exactly once, and what happens on retry?                 |
| [FR-021 · Schedule verification work on one VM](functional-requirements/fr/FR-021.md)                 | In what order do submissions, retries and publication validation run on one VM, and what survives a restart? |
| [FR-022 · Give hidden-test feedback without disclosing details](functional-requirements/fr/FR-022.md) | What does a learner see for a failed hidden test, and what is withheld?                                      |
| [FR-023 · End a check that exceeds a resource limit](functional-requirements/fr/FR-023.md)            | When does a run end as `Timed out` or `Memory limit exceeded` instead of `Passed` or `Failed`?               |
| [FR-024 · Retry an infrastructure failure once](functional-requirements/fr/FR-024.md)                 | Which failures retry once under the original attempt, and when are duplicate deliveries ignored?             |
| [FR-025 · Report a verification error](functional-requirements/fr/FR-025.md)                          | What does a learner see when verification ends without a usable result?                                      |
| [FR-026 · Confirm hidden-test labels](functional-requirements/fr/FR-026.md)                           | Can the instructor review the exact learner-facing label and block a disclosure before publication?          |
| [FR-027 · Validate an exercise](functional-requirements/fr/FR-027.md)                                 | Does the exercise pass the same four-run validation gate locally and on the server before publication?       |
| [FR-028 · Offer optional sample data](functional-requirements/fr/FR-028.md)                           | How does `./lab seed` create the example once, and what happens on conflict or repeat?                       |
| [FR-029 · Inspect submitted files](functional-requirements/fr/FR-029.md)                              | Can the assigning instructor open the exact files behind every attempt, including after deactivation?        |
| [FR-030 · Recover an interrupted submission](functional-requirements/fr/FR-030.md)                    | If the response is lost before an attempt ID arrives, how does VS Code avoid duplicate submissions?          |
| [FR-031 · Manage invitation codes and removals](functional-requirements/fr/FR-031.md)                 | When a code is replaced or a learner removed, who can join or rejoin?                                        |
| [QR-001 · Exercise correctness](quality-requirements/qr/QR-001.md)                                    | How does an author know that a supplied exercise works?                                                      |
| [QR-002 · Verify submissions without network access](quality-requirements/qr/QR-002.md)               | Can both suites run with the shared runtime while external connections are blocked?                          |
| [QR-003 · Run the Gym on every student VM](quality-requirements/qr/QR-003.md)                         | Can the whole class start and inspect individual instances?                                                  |
| [QR-004 · Fit verification within VM memory](quality-requirements/qr/QR-004.md)                       | Can verification run alongside the editor and Gym services on every VM profile?                              |
| [QR-005 · Trace an incorrect verdict to a Gym rule](quality-requirements/qr/QR-005.md)                | Can a student locate and reproduce the cause of an incorrect lateness verdict?                               |
| [ADR-001 · Dependency direction](architecture/adr/ADR-001.md)                                         | Can a student trace and test a rule without running the whole Gym?                                           |
| [ADR-002 · Shared Python runtime](architecture/adr/ADR-002.md)                                        | How could the verification VM carry its runtime for offline startup?                                         |
| [ADR-003 · Deploy with Docker Compose](architecture/adr/ADR-003.md)                                   | How does Compose deploy a repair while preserving lab data?                                                  |
| [ADR-004 · Store verification jobs in PostgreSQL](architecture/adr/ADR-004.md)                        | How can students inspect pending jobs and recover them after restart?                                        |
| [ADR-005 · Run tests with the solution](architecture/adr/ADR-005.md)                                  | How can the worker report failures without forwarding arbitrary text from submitted code?                    |
| [ADR-006 · Browser sessions](architecture/adr/ADR-006.md)                                             | How can the Gym revoke access across browser and extension sessions?                                         |

## Example used in the criteria

The function `count_learners(submissions)` receives a list of learner IDs, one per submission.
It should count each distinct ID once.
The starter returns the number of submissions.

| Test            | Input                   | Expected | Starter |
| --------------- | ----------------------- | -------- | ------- |
| `test_repeat`   | `["Ana", "Ana", "Ben"]` | 2        | 3       |
| `test_distinct` | `["Ana", "Ben"]`        | 2        | 2       |
| `test_empty`    | `[]`                    | 0        | 0       |

These three tests are visible.
A fourth test, hidden from learners, uses `["Ana", "Ben", "Ana"]` and expects 2.
It catches repairs that collapse only adjacent duplicates.

A repair that always subtracts one passes the reported example and fails both other cases.
This example is illustrative.
The contract applies to every exercise.

## Submission verification

By default, downloaded exercises [enable Python auto-save](functional-requirements/fr/FR-004.md#behavior) after one second of inactivity.
When solution edits are still unsaved at submission, VS Code offers [Save and submit or Cancel](functional-requirements/fr/FR-005.md#ac-03).
A [submission](functional-requirements/fr/FR-012.md) contains 1–100 eligible Python files under `src/`, up to 256 KiB each and 1 MiB combined.
The server [retains every accepted submission](functional-requirements/fr/FR-003.md#ac-36) with its attempt ID so an earlier result can be traced to the exact files submitted.
[Storage grows](architecture/adr/ADR-004.md#submission-storage) with enrollment, assignments and attempts.
Automated linter or LLM review is outside the first release; see [submitted-file inspection](functional-requirements/fr/FR-029.md).

Every server-verified attempt belongs to one assignment.
Learners can [retrieve the files from any of their own attempts](functional-requirements/fr/FR-009.md#ac-05).
The assigning instructor can [inspect the code for every attempt](functional-requirements/fr/FR-029.md#ac-01) on that assignment.
Learners can submit again to the same assignment once verification finishes and at least 10 seconds have elapsed since the server accepted their previous submission.
They can still submit to other assignments, even those using the same revision.
Instructors can omit the deadline.
The server records every acceptance time and labels attempts as on time or late only when a deadline exists.
[Acceptance exactly at the deadline](functional-requirements/fr/FR-014.md#ac-01) is on time.
Later submissions are accepted and marked late.
The assigning instructor can download [one CSV for the whole group on one assignment](functional-requirements/fr/FR-015.md#ac-01) within the local instance.
Every accepted attempt has one row.
The [ten CSV fields](functional-requirements/fr/FR-015.md#csv-fields) identify the assignment, revision, learner account and attempt, then report timing and verification results.
The web application, VS Code and CSV share [eight status labels](functional-requirements/fr/FR-003.md#verification-status).
Pending attempts show `Queued`, `Checking` or `Retrying` with blank counts.
Grading takes place outside the Gym.
Each VM queues accepted submissions in PostgreSQL alongside the attempts.
Each VM runs one server-side check at a time across submissions, retries and [publication validation](functional-requirements/fr/FR-021.md#ac-01).
Initial submission checks and publication requests start in [queue arrival order](functional-requirements/fr/FR-021.md#ac-02).
Once [publication validation starts](functional-requirements/fr/FR-021.md#ac-05), other checks wait until all four runs finish or validation fails.
Local validation in VS Code is independent.
Each check runs in a fresh container without network access, using the shared runtime recorded at publication.
The Gym ignores duplicate job deliveries during verification and after a result is saved.
A container startup failure or a worker crash before a result is saved triggers one automatic retry under the original attempt ID and acceptance time.
Once the failed run stops, the [retry runs first](functional-requirements/fr/FR-021.md#ac-07).
Waiting submissions and publications then resume in arrival order.
Either failure during the retry ends the attempt with a verification error.
Learners see a short explanation and a reference ID for reporting the problem.
Visible and hidden tests share a 10-second limit starting when test execution begins.
A run that exceeds it receives a final `Timed out` result with no automatic retry.
Each server validation run and submission check uses [one course-wide memory limit](functional-requirements/fr/FR-023.md#ac-07).
A [confirmed memory-limit termination](functional-requirements/fr/FR-023.md#memory-limit) ends the attempt with `Memory limit exceeded`, no counts and no retry.
If the runner exits for an unknown reason before the limit [without a usable report](functional-requirements/fr/FR-025.md#ac-03), the Gym reports `Verification error` with an explanation and reference ID, omits counts and does not retry.
An open [attempt view](functional-requirements/fr/FR-003.md#ac-40) refreshes automatically until verification finishes.
Learners can also return later to see the result.
[VS Code](functional-requirements/fr/FR-030.md) links to the result in a brief notification when the learner is editing another file.
After reconnecting or reopening the assignment following a VS Code restart, the extension automatically checks previously pending attempts by ID without resubmitting.
If VS Code knows it sent no request because the Gym was unreachable, it asks the learner to submit after reconnecting and queues nothing locally.
If the response was lost [before VS Code received an ID](functional-requirements/fr/FR-030.md#ac-03), it checks whether that specific submission was accepted, even after a restart.
If acceptance remains uncertain, VS Code [repeats the lookup at intervals](functional-requirements/fr/FR-030.md#ac-09) while the assignment is open with authenticated access.
The learner can still [submit a new solution](functional-requirements/fr/FR-030.md#ac-10) after a warning that the earlier submission may count.
If the learner has unsaved solution edits, the warning appears in the save confirmation dialog.
VS Code shows [each unconfirmed submission separately](functional-requirements/fr/FR-030.md#ac-11) with its submission time.
If the server confirms nonacceptance, VS Code offers **Submit again** unless it has [already accepted a newer submission](functional-requirements/fr/FR-030.md#ac-12) for that learner and assignment.
Learners checking an assigned repair locally run only the visible tests.
Learners can [debug one discovered visible test or the full suite](functional-requirements/fr/FR-004.md#ac-38) with the same setup and automatic saves as a local run.
Instructors can [customize the default workspace settings and launch configurations](functional-requirements/fr/FR-006.md#ac-25) for each exercise.
[Learners’ local changes](functional-requirements/fr/FR-004.md#ac-43) survive reopening and stay out of server verification.
Each exercise includes a [launch configuration and instructions](functional-requirements/fr/FR-004.md#ac-37) for debugging visible tests through VS Code’s **Run and Debug** view.
If Python environment setup fails, the extension [offers to retry in the existing folder](functional-requirements/fr/FR-011.md#ac-09).
[Running visible tests through Gym](functional-requirements/fr/FR-004.md#ac-26) requires successful setup, but [submission](functional-requirements/fr/FR-005.md#ac-10) can proceed independently.
[Run visible tests](functional-requirements/fr/FR-004.md#behavior) automatically saves modified solution files and visible test files for the current assignment before starting the check.
If saving fails, Gym explains each failure and offers [Retry saves and run tests](functional-requirements/fr/FR-004.md#ac-27), including edits made since the previous attempt.
The Gym extension shows the command and [full local test output by default](functional-requirements/fr/FR-001.md#behavior) in the VS Code integrated terminal only.
Choosing [Run visible tests again](functional-requirements/fr/FR-004.md#ac-29) during a run focuses its terminal.
[Stop tests](functional-requirements/fr/FR-004.md#ac-30) ends the run and leaves its partial output visible with a stopped indicator.
Gym [reuses the assignment’s terminal](functional-requirements/fr/FR-004.md#ac-31) and separates each run from the previous output.
If the learner closes it after a run, the next run starts in a [fresh terminal](functional-requirements/fr/FR-004.md#ac-32).
If a [manual command is still running](functional-requirements/fr/FR-004.md#ac-33), Gym focuses the terminal and leaves the command alone.
The learner can request a new run after the command finishes.
If Gym [cannot tell whether the terminal is idle](functional-requirements/fr/FR-004.md#ac-35), it offers to open a fresh terminal.
If the uncertainty persists, Gym [shows the command for manual execution](functional-requirements/fr/FR-004.md#ac-36).
A [local check passes](functional-requirements/fr/FR-002.md#behavior) only when all expected visible tests and any additional tests discovered in the visible suite run and pass.
The worker runs both visible and hidden tests.
A submission passes only if both suites pass.

Learners see pass counts and each failed hidden test’s confirmed label and [failure category](functional-requirements/fr/FR-022.md#ac-03), either “Assertion failed” or “Unexpected exception”.
A [skipped test](functional-requirements/fr/FR-022.md#ac-04) stays in the total and prevents a pass.
Learners see “Skipped” without the reason.
Before publication, the extension [reminds instructors to check all hidden-test labels](functional-requirements/fr/FR-026.md#behavior) for inputs, expected answers and solution hints.
Instructors must confirm their review before publishing.
The server withholds hidden inputs, expected and actual values, test code and raw diagnostics.
The Gym [discards raw submission output and runtime test names](functional-requirements/fr/FR-022.md#submission-output) even for operator diagnostics.

## Local exercise creation

Learners and instructors can use the exercise template manually or with their own coding agent.
Local checks require no assignment and create no submission history.
The Gym provides the specification, agent instructions and local validator.
During authoring, the local validator applies the same [validation gate](functional-requirements/fr/FR-027.md) as the server before publication.
Only instructors can publish exercises.

Exercises can contain several Python modules and use third-party packages pinned by the course.
Both suites use `unittest`.
Each revision supplies `pyproject.toml` and `uv.lock` for a project-specific virtual environment.

## Accounts and groups

Administrators use the CLI to create instructor accounts, reset passwords and deactivate or reactivate accounts.
Instructors manage their own groups and create assignments exclusively in the web application.
Instructors share one reusable code per group.
Learners register without email and sign in with a username and password.
Signed-in learners can join additional groups immediately by entering each group's active invitation code.
A removed account can rejoin only with the group instructor’s explicit permission, even if the code changes.
Learners and instructors [confirm a temporary pairing code from VS Code](functional-requirements/fr/FR-018.md#ac-01) in the browser.
If the browser does not open, VS Code [shows a link](functional-requirements/fr/FR-018.md#ac-07).
After [five minutes](functional-requirements/fr/FR-018.md#ac-03), the user can request a replacement for an expired code.
[Cancelling or declining](functional-requirements/fr/FR-018.md#ac-02) immediately invalidates the pending code and link.
[Only the initiating installation](functional-requirements/fr/FR-018.md#ac-08) can use the approval, and only once.
The extension [checks for approval through outbound requests](functional-requirements/fr/FR-018.md#ac-09), including on Remote-SSH.
Multiple installations can stay signed in.
Users can [list and revoke individual extension sessions](functional-requirements/fr/FR-018.md#ac-05) in the web application.
[Signing out in VS Code](functional-requirements/fr/FR-018.md#ac-04) ends only that session.
A [password reset or deactivation](functional-requirements/fr/FR-017.md#ac-02) ends all browser and extension sessions for the account.
Deactivation blocks new sign-ins while preserving the assigning instructor’s access to past submissions and results.
[Reactivation](functional-requirements/fr/FR-017.md#ac-06) requires a fresh sign-in.
Learners regain access to their remaining groups.
Instructor removals still apply.
Names are self-reported.
Local exports describe activity within one instance.

## Open decisions

Isolation of submitted code, resource limits and cleanup remain open.
