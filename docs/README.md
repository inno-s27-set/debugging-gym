# Debugging Gym

Debugging Gym lets learners practise debugging by repairing faulty Python programs.
In SET labs, students also investigate and change the Gym itself.

**This is a product draft for review.**
The behavior described here has yet to be verified in an implementation.

## How the Gym works

Each SET student runs an independent instance on a course VM and can try all three roles.
The administrator manages accounts.
The instructor publishes an exercise and assigns it to a group.
The learner reproduces the defect in VS Code, checks a repair against visible tests and submits it.
A worker runs visible and hidden tests, and the instructor can review each attempt.

The student controls the VM and can inspect its files, including hidden tests.
SET assessment takes place separately.

## Start here

- [Project context](context.md) explains the teaching goals and operating model.
- [Workflows](workflows.md) follow each role through common tasks.
- [Glossary](glossary.md) defines the terms used across records.
- [Counting distinct learners](example.md) gives the shared example used in acceptance criteria.

## Record indexes

See [record conventions](conventions.md) for how to interpret accepted and proposed choices.

- [Functional requirements](functional-requirements/README.md) describe behavior and acceptance criteria.
- [Quality requirements](quality-requirements/README.md) describe how to evaluate the system.
- [Architecture](architecture/README.md) explains design choices and tradeoffs.
- [Constraints](constraints/README.md) lists limits the design must respect.
- [Assumptions](assumptions/README.md) lists claims that still need evidence.
