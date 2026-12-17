# Constraints

Use these constraints to check design choices against course commitments. See the [project context](../context.md) for teaching goals and the [handoff](../../handoff.md#remaining-work) for open limits and proposals.

## Active

| CON | Title |
| --- | --- |
| [CON-001](con/CON-001.md) | Complete required work without an AI agent |
| [CON-002](con/CON-002.md) | Run an independent instance for each learner |
| [CON-003](con/CON-003.md) | Account for VM administrator access |
| [CON-004](con/CON-004.md) | Use only project modules and the Python standard library |
| [CON-005](con/CON-005.md) | Build the checked-out revision on the VM |
| [CON-006](con/CON-006.md) | Bundle fixed service images |
| [CON-007](con/CON-007.md) | Share VM resources across services and tools |
| [CON-008](con/CON-008.md) | Initialize lab data in one transaction |
| [CON-009](con/CON-009.md) | Run each submission in a fresh offline container |
| [CON-010](con/CON-010.md) | Serialize server-side checks on each VM |
| [CON-011](con/CON-011.md) | Separate execution time from the submission cooldown |
| [CON-012](con/CON-012.md) | Allow tests and solutions to share an interpreter |
| [CON-013](con/CON-013.md) | Review hidden test labels before publication |
| [CON-014](con/CON-014.md) | Handle unexplained runner exits without retrying |
| [CON-015](con/CON-015.md) | Distinguish hidden assertion failures from unexpected exceptions |
| [CON-016](con/CON-016.md) | Count skipped tests and prevent a pass |
| [CON-017](con/CON-017.md) | Report confirmed memory limit violations |
| [CON-018](con/CON-018.md) | Apply one memory limit to all exercises |
| [CON-019](con/CON-019.md) | Queue submissions and publication requests in arrival order |

## Inactive

| CON | Title | Reason | Successor |
| --- | --- | --- | --- |

## How to maintain the register

Give each constraint a stable `CON-NNN` ID, create `con/CON-NNN.md` and link it in the Active table.
Record its status, scope, source and design consequence.

- **Agreed** means the instructor or an accepted course decision established the constraint.
- **Environment** describes conditions to verify when a VM profile or lab changes.

Keep proposals in the relevant requirement or architecture record until decided.
When replacing a constraint, mark the old record superseded, move its row to Inactive and link its successor. Keep the old ID for readers of earlier lab releases.
