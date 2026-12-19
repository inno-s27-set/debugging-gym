# Debugging Gym glossary

This glossary covers Debugging Gym’s roles, the work people create and the actions they take in the application.
Give each term its own section and link to the requirement that defines its behavior.
Explain SET-specific terms in the [project context](context.md).

## Roles

A student is a person enrolled in SET.
Each student can try all three Gym roles on their [own instance](context.md#who-operates-the-system).

### Administrator

An administrator uses the CLI to [create instructors](functional-requirements/fr/FR-017.md), [reset passwords](functional-requirements/fr/FR-066.md) and [deactivate or reactivate accounts](functional-requirements/fr/FR-067.md).

### Instructor

An instructor [assigns exercises](functional-requirements/fr/FR-019.md) to groups of learners.
Instructors can also [publish exercises](functional-requirements/fr/FR-065.md) and [review submissions](functional-requirements/fr/FR-029.md).

### Learner

A learner solves assigned exercises by [debugging the starter code](functional-requirements/fr/FR-037.md#behavior) and [submitting a repair](functional-requirements/fr/FR-005.md).

## From exercise to assignment

### Exercise

A Python problem that an instructor can [publish](functional-requirements/fr/FR-065.md) and reuse.
In the [counting exercise](example.md), learners repair a program that counts submissions when it should count distinct learners.

### Starter

The [code learners download](functional-requirements/fr/FR-004.md#behavior) to repair.

### Reference solution

The instructor’s working implementation of the exercise, used to [check both test suites](functional-requirements/fr/FR-027.md).

### Validation

During [validation](functional-requirements/fr/FR-027.md), the Gym checks that the starter fails as expected and the reference solution passes both test suites.

### Published revision

A [fixed version of an exercise](functional-requirements/fr/FR-007.md) created by a successful publication.
It includes the instructions, starter, reference solution, tests and runtime identity.
If the instructor adds a test and publishes revision 2, assignments using revision 1 keep their original tests.

### Group

A [set of learners](functional-requirements/fr/FR-016.md) an instructor can assign work to.
A learner can belong to several groups.

### Assignment

An instructor’s [choice of one published revision for one group](functional-requirements/fr/FR-019.md), optionally with a deadline.
Assigning the same revision of the counting exercise to two groups creates two assignments, each with its own history and results.

### Working copy

The [folder for a learner’s assignment](functional-requirements/fr/FR-004.md) on the machine hosting the VS Code workspace.
With Remote-SSH, the folder lives on the VM.
It has its own Git repository, and reopening the assignment reuses the folder.
A learner in both groups in the example above gets a separate working copy for each assignment, even though the starter code is identical.

## From local checks to results

### Visible tests

Tests included in the [working copy](#working-copy) so learners can [run them locally](functional-requirements/fr/FR-002.md).

### Hidden tests

Tests the server uses to check solutions but omits from the [learner download](functional-requirements/fr/FR-004.md#behavior).

### Verification

During [verification](functional-requirements/fr/FR-003.md), the server checks the submitted code against the [visible tests](#visible-tests) and [hidden tests](#hidden-tests) from the assignment’s published revision.
Editing a local test has no effect on those suites.

### Submission

A learner’s request to send the [saved solution files](functional-requirements/fr/FR-005.md) for one assignment to the Gym.

### Unconfirmed acceptance

VS Code [cannot yet tell](functional-requirements/fr/FR-030.md) whether the server accepted a particular submission.
For example, the connection may have dropped before VS Code received the attempt ID.

### Attempt

The [record the server creates](functional-requirements/fr/FR-009.md) when it accepts a submission.
Each attempt has an ID, a saved copy of the submitted code, an acceptance time and a [verification status](functional-requirements/fr/FR-057.md#behavior).
A rejected request creates no attempt.
An accepted submission that fails every test still counts as one attempt.

### Acceptance time

The instant the server accepts a submission.
It determines [lateness](functional-requirements/fr/FR-014.md) and starts the [cooldown](#cooldown).
An attempt accepted exactly at the deadline is on time even if verification finishes later.

### Cooldown

The [10-second wait](functional-requirements/fr/FR-013.md) after acceptance before the same learner can submit to the same assignment again.
If verification is still pending after those 10 seconds, the learner must also wait for it to finish.

### Retry

An [automatic repeat of verification](functional-requirements/fr/FR-024.md) after an eligible infrastructure failure.
The retry keeps the original attempt ID and acceptance time.
If the learner submits a correction and the server accepts it, that creates a new attempt.
