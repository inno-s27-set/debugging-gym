# Using Debugging Gym

These workflows follow an exercise from setup through review.
On a [student VM](context.md#who-operates-the-system), one person can try the entire sequence by switching accounts.

## Set up an instance

The Gym starts empty.
For a SET lab, the student runs `./lab deploy` to [load the lab’s starting data](functional-requirements/fr/FR-020.md).
Redeploying preserves their work.

To explore a ready-made assignment, run [`./lab seed`](functional-requirements/fr/FR-028.md) and save the credentials it displays.
Sign in as the sample learner and [investigate the counting defect](#investigate-and-repair-a-defect), or set up a group of your own.

## Prepare a group

The administrator [creates an instructor account](functional-requirements/fr/FR-017.md) through the CLI.
The instructor creates a group in the web application and shares its [invitation code](functional-requirements/fr/FR-031.md).
Learners use the code to [register](functional-requirements/fr/FR-016.md) or [join with an existing account](functional-requirements/fr/FR-068.md).

## Author and publish an exercise

The instructor [connects VS Code to the Gym](functional-requirements/fr/FR-018.md) by approving the pairing request in the browser.
In VS Code, they [create a project from the template](functional-requirements/fr/FR-006.md), write the faulty starter and a reference solution, and prepare visible and hidden tests.

The instructor [validates the exercise](functional-requirements/fr/FR-027.md) locally and [reviews the feedback labels](functional-requirements/fr/FR-026.md) learners will see.
When the instructor [publishes](functional-requirements/fr/FR-065.md#behavior), the server validates the exercise again.
If validation fails, the instructor corrects the local project and tries again.

## Assign an exercise

In the web application, the instructor [selects a published revision and a group](functional-requirements/fr/FR-019.md), then optionally sets a [deadline](functional-requirements/fr/FR-071.md).
Group members can now open the exercise.
Publishing a correction later [leaves the existing assignment unchanged](functional-requirements/fr/FR-007.md).

## Investigate and repair a defect

The learner signs in to VS Code and [opens the assignment](functional-requirements/fr/FR-004.md).
Before [trusting the workspace](functional-requirements/fr/FR-078.md#behavior), they check [who published the exercise and where its code will run](functional-requirements/fr/FR-038.md).
Local tests run with the permissions of the [current operating system account](assumptions/asm/ASM-003.md).

The learner [runs the visible tests](functional-requirements/fr/FR-035.md#behavior) to [reproduce the failure](functional-requirements/fr/FR-001.md).
In the [counting exercise](example.md), they can [step through the loop](functional-requirements/fr/FR-037.md#behavior) and watch what happens when Ana appears twice.
After changing the code, they [run the suite again](functional-requirements/fr/FR-002.md) and try a case that could disprove their explanation.

## Submit and verify a repair

The learner [submits the saved solution](functional-requirements/fr/FR-005.md) from VS Code.
The server records an attempt and [queues it for verification](functional-requirements/fr/FR-021.md).
The learner can keep editing while the worker runs both visible and hidden tests against the submitted files.

The learner [checks the result](functional-requirements/fr/FR-003.md) and uses the [feedback](functional-requirements/fr/FR-022.md) to decide what to investigate next.
If the connection drops during submission, VS Code [checks whether the server received it](functional-requirements/fr/FR-030.md).
A [new submission](functional-requirements/fr/FR-013.md) creates a separate attempt.

## Review learner work

The assigning instructor can [filter the assignment history by learner](functional-requirements/fr/FR-084.md#behavior) to follow successive repairs.
In the Gym web application, the instructor [opens an attempt and selects a file](functional-requirements/fr/FR-029.md#behavior) to see the code that produced the result.
The instructor can switch to a read-only diff to see what changed from the starter assigned to that group.
To review the whole group, the instructor [exports the assignment’s attempts as CSV](functional-requirements/fr/FR-015.md).
The export covers only that Gym instance.

## Create an exercise independently

A student can also [create an exercise](functional-requirements/fr/FR-010.md), [check structure](functional-requirements/fr/FR-074.md) and [run validation locally](functional-requirements/fr/FR-075.md) without a Gym account or assignment.
They can work from the template manually or with a coding agent and use the local validator to check their work.
Local checks create no submission history.
To share the exercise through the Gym, an instructor [publishes it](#author-and-publish-an-exercise).
