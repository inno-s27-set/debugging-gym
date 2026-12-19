# Counting distinct learners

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
