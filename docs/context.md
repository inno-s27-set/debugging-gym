# Why SET uses Debugging Gym

Debugging Gym gives first-year students practice taking responsibility for a software change.
A learner should be able to reproduce a failure, trace it to its cause, explain why a repair should work and check a case that could prove them wrong.
Those skills carry into the summer Software Project (SWP), including work on code generated with an AI agent.
The [SET teaching goals](../../design/design-handoff.md#what-the-instructor-decided) require a learner to be able to complete the work with documentation and conventional tools.

## Two ways to use the Gym

**Debug a small program.** A teacher asks how many distinct students submitted work.
Ana submitted twice and Ben once. The starter returns three.
A learner can trace the count in VS Code and try a repair that collapses adjacent duplicates.
The [example tests](README.md#example-used-in-the-criteria) show why changing the order to Ana, Ben, Ana matters.
A useful explanation identifies what the repair assumed about the order of submissions.

**Investigate the application itself.** The same counting mistake could appear on a teacher’s dashboard.
A learner can compare stored attempts in PostgreSQL with a query result, inspect the service in the debugger, deploy a change and check the dashboard again.
The [week 7 pilot](../../design/pilots/week7/week7.md) uses a second exercise to reveal a missing filter.
A passing result for one exercise alone would miss that defect.

These are different kinds of work. A **Gym exercise** is a Python project assigned inside the application.
A **SET lab** is a course activity that can change the application, its deployment or its data.
The standard-library restriction applies to exercise code and tests. The Gym itself uses services such as PostgreSQL.

## Who operates the system

Each learner runs a complete, independent Gym on a course VM.
The same person can administer accounts from the CLI, publish an exercise as a teacher, assign it through the web app, then sign in as a student to reproduce and submit a repair.
The application enforces each role’s permissions. The learner also controls the VM and can inspect its database and files.

That control makes experiments possible. A learner can stop the worker, submit a solution, inspect the pending job and restart the worker to see the result.
A mistake on one VM should leave classmates’ instances usable.
Local results and timestamps serve the investigation. SET assessment is separate, and the Gym requires no central class server.

## What the course supplies

Course maintainers use Nix to prepare the environment and bundle fixed dependencies.
Students work with Git, SSH, Docker Compose, VS Code and SQL.
They build the application from their own fork so they can connect a particular change to the behavior they observe on staging.
The [deployment decision](../../design/decisions/C001-staging.md) introduces a supplied command, exposes its steps in week 4 and then returns to the command.

The application starts empty. A lab can supply a reproducible starting state, while an independent user can request sample data.
[FR-020](functional-requirements/fr/FR-020.md) explains how deployment preserves work when a learner retries or changes revisions.

## How to evaluate a proposed feature

Ask what the learner will do independently, what evidence they can inspect and whether the activity fits the available lab time on every supported VM.
For example, storing the queue in [PostgreSQL](architecture/adr/ADR-004.md) lets learners follow an attempt using tools they already encounter in the database lesson.
Introducing a separate broker would add another service to operate and another tool to learn.

Use the [constraints register](constraints/README.md) to check a proposal against course commitments and the [requirements index](README.md) to find the exact behavior and acceptance criteria.
The documents describe the intended first release. Classroom readiness and isolation still need implementation and testing.
