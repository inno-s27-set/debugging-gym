# Constraints

Use these constraints to check design choices against course commitments.
See the [project context](../context.md) for teaching goals.

See [assumptions](../assumptions/README.md) for claims about the environment and workload that still need evidence.

## Active

| CON                       | Title                                                        |
| ------------------------- | ------------------------------------------------------------ |
| [CON-001](con/CON-001.md) | Complete required work without an AI agent                   |
| [CON-002](con/CON-002.md) | Run an independent instance for each learner                 |
| [CON-003](con/CON-003.md) | Account for VM administrator access                          |
| [CON-004](con/CON-004.md) | Use the course-provided Python runtime                       |
| [CON-005](con/CON-005.md) | Build the checked-out revision on the VM                     |
| [CON-006](con/CON-006.md) | Bundle fixed service images                                  |
| [CON-007](con/CON-007.md) | Share VM resources across services and tools                 |
| [CON-008](con/CON-008.md) | Use separate transactions for lab data and optional examples |
| [CON-009](con/CON-009.md) | Run each submission in a fresh offline container             |
| [CON-011](con/CON-011.md) | Limit both submission suites to 10 seconds total             |
| [CON-018](con/CON-018.md) | Apply one memory limit to all exercises                      |

## Inactive

| CON | Title | Reason | Successor |
| --- | ----- | ------ | --------- |

## How to maintain the register

Record a constraint when the course or operating environment limits the available designs.
Record an uncertain claim that needs evidence in the [assumptions register](../assumptions/README.md).

- Describe what the Gym must do in a [functional requirement](../functional-requirements/README.md), including rejection, timing and recovery rules.
- Describe how well it must work in a [quality requirement](../quality-requirements/README.md).
- Explain a chosen solution and its tradeoffs in an [architecture decision](../architecture/README.md).

For example, [CON-018](con/CON-018.md) imposes one memory budget across exercises.
What students see when a check exceeds it belongs in a functional requirement.

Give each constraint a stable `CON-NNN` ID, create `con/CON-NNN.md` and link it in the Active table.
Record its status, scope, source and design consequence.

- **Accepted** means the Gym has adopted this limit for the stated scope.
- **Environment** describes conditions to verify when a VM profile or lab changes.

Keep proposals in the relevant requirement or architecture record until decided.
When a constraint no longer applies, keep its record and ID, move its row to **Inactive**, explain why and link any successor.
