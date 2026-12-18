# Constraints

Use these constraints to check design choices against course commitments. See the [project context](../context.md) for teaching goals.

See [assumptions](../assumptions/README.md) for claims about the environment and workload that still need evidence.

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
| [CON-008](con/CON-008.md) | Use separate transactions for lab data and optional examples |
| [CON-009](con/CON-009.md) | Run each submission in a fresh offline container |
| [CON-011](con/CON-011.md) | Limit both submission suites to 10 seconds total |
| [CON-018](con/CON-018.md) | Apply one memory limit to all exercises |

## Reclassified

These IDs still resolve for earlier references. The linked requirements and decisions remain in force.

| Former ID | Topic | Current records |
| --- | --- | --- |
| [CON-010](con/CON-010.md) | Queue storage and concurrency | [ADR-004](../architecture/adr/ADR-004.md), [FR-003](../functional-requirements/fr/FR-003.md), [FR-006](../functional-requirements/fr/FR-006.md) |
| [CON-012](con/CON-012.md) | Shared interpreter and its risks | [ADR-005](../architecture/adr/ADR-005.md) |
| [CON-013](con/CON-013.md) | Hidden label review | [FR-006](../functional-requirements/fr/FR-006.md), [FR-003](../functional-requirements/fr/FR-003.md) |
| [CON-014](con/CON-014.md) | Unexplained runner exits | [FR-003](../functional-requirements/fr/FR-003.md) |
| [CON-015](con/CON-015.md) | Hidden failure categories | [FR-003](../functional-requirements/fr/FR-003.md) |
| [CON-016](con/CON-016.md) | Skipped tests | [FR-003](../functional-requirements/fr/FR-003.md), [QR-001](../quality-requirements/qr/QR-001.md) |
| [CON-017](con/CON-017.md) | Memory limit violations | [FR-003](../functional-requirements/fr/FR-003.md) |
| [CON-019](con/CON-019.md) | Queue order and retry priority | [FR-003](../functional-requirements/fr/FR-003.md), [FR-006](../functional-requirements/fr/FR-006.md) |
| [CON-020](con/CON-020.md) | Publication recovery | [FR-006](../functional-requirements/fr/FR-006.md) |
| [CON-021](con/CON-021.md) | Submission file limits | [FR-012](../functional-requirements/fr/FR-012.md) |
| [CON-024](con/CON-024.md) | Submission retention and access | [FR-003](../functional-requirements/fr/FR-003.md), [FR-009](../functional-requirements/fr/FR-009.md), [FR-015](../functional-requirements/fr/FR-015.md), [FR-017](../functional-requirements/fr/FR-017.md) |
| [CON-025](con/CON-025.md) | Session approval and revocation | [FR-018](../functional-requirements/fr/FR-018.md), [FR-017](../functional-requirements/fr/FR-017.md) |

## Inactive

| CON | Title | Reason | Successor |
| --- | --- | --- | --- |
| [CON-022](con/CON-022.md) | Delete submitted files after saving the final result | Later review requires the original source | [CON-023](con/CON-023.md) |
| [CON-023](con/CON-023.md) | Retain at least the latest submission per student and assignment | Earlier attempts must remain reviewable | [CON-024](con/CON-024.md) |

## How to maintain the register

Record a constraint when the course or operating environment limits the available designs. Agreement alone does not determine the record type.

- Describe what the Gym must do in a [functional requirement](../functional-requirements/README.md), including rejection, timing and recovery rules.
- Describe how well it must work in a [quality requirement](../quality-requirements/README.md).
- Explain a chosen solution and its tradeoffs in an [architecture decision](../architecture/README.md).

For example, [CON-018](con/CON-018.md) imposes one memory budget across exercises. [FR-003](../functional-requirements/fr/FR-003.md#ac-31) specifies what students see when a check exceeds it.

Give each constraint a stable `CON-NNN` ID, create `con/CON-NNN.md` and link it in the Active table.
Record its status, scope, source and design consequence.

- **Agreed** means the instructor or an accepted course decision established the constraint.
- **Environment** describes conditions to verify when a VM profile or lab changes.

Keep proposals in the relevant requirement or architecture record until decided.
When replacing a constraint, mark the old record superseded, move its row to Inactive and link its successor. Keep the old ID for readers of earlier lab releases.
