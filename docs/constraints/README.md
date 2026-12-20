# Constraints

Use these constraints to check design choices against course commitments.
See the [project context](../context.md) for teaching goals.

See [assumptions](../assumptions/README.md) for claims about the environment and workload that still need evidence.

## Active

Status mirrors each record's frontmatter.

| CON                       | Title                                                        | Status      |
| ------------------------- | ------------------------------------------------------------ | ----------- |
| [CON-001](con/CON-001.md) | Complete required work without an AI agent                   | accepted    |
| [CON-002](con/CON-002.md) | Run an independent instance for each student                 | accepted    |
| [CON-003](con/CON-003.md) | Account for VM administrator access                          | environment |
| [CON-004](con/CON-004.md) | Use the course-provided Python runtime                       | accepted    |
| [CON-005](con/CON-005.md) | Build the checked-out revision on the VM                     | accepted    |
| [CON-006](con/CON-006.md) | Use preloaded service images                                 | accepted    |
| [CON-007](con/CON-007.md) | Share VM resources across services and tools                 | environment |
| [CON-008](con/CON-008.md) | Use separate transactions for lab data and optional examples | accepted    |
| [CON-009](con/CON-009.md) | Use a fresh offline container for each server run            | accepted    |
| [CON-011](con/CON-011.md) | Limit both suites to 10 seconds per server run               | accepted    |
| [CON-018](con/CON-018.md) | Apply one memory limit to all exercises                      | accepted    |
| [CON-026](con/CON-026.md) | Apply one CPU limit to all exercises                         | accepted    |
| [CON-027](con/CON-027.md) | Limit processes and threads in every server run              | accepted    |
| [CON-028](con/CON-028.md) | Limit writable storage for each server run                   | accepted    |
| [CON-029](con/CON-029.md) | Limit files and directories per server run                   | accepted    |
| [CON-030](con/CON-030.md) | Restrict access to host resources during server runs         | accepted    |

## Inactive

| CON | Title | Reason | Successor |
| --- | ----- | ------ | --------- |

## Record template

Copy this skeleton for a new constraint.
Header fields live in YAML frontmatter before the title, in this order:

```markdown
---
status: accepted
successor:
  - "[<Successor CON>](<relative path>)"
---

# CON-NNN · <Title>

## Constraint

<What the environment or course commitment requires>

## Design consequence

<How the constraint limits or shapes the design>
```

- Frontmatter fields come first, before the title, in exactly this order: `status`, `successor`.
  Omit optional fields rather than leaving them empty.
- **status** is `accepted` or `environment`, so the adopted limits can be read from the frontmatter.
  `accepted` means the Gym has adopted this limit for the stated scope.
  `environment` describes conditions to verify when a VM profile or lab changes.
- **successor** lists the replacing records as quoted Markdown-link strings and is required exactly when the record is in the Inactive index.
  The record body explains why it no longer applies.
- Header fields live in frontmatter, not in a bold header list in the body.
  Converting a header to frontmatter must not change the record's normative content.

## How to maintain the register

Record a constraint when the course or operating environment limits the available designs.
Record an uncertain claim that needs evidence in the [assumptions register](../assumptions/README.md).

- Describe what the Gym must do in a [functional requirement](../functional-requirements/README.md), including rejection, timing and recovery rules.
- Describe how well it must work in a [quality requirement](../quality-requirements/README.md).
- Explain a chosen solution and its tradeoffs in an [architecture decision](../architecture/README.md).

For example, [CON-018](con/CON-018.md) imposes one memory budget across exercises.
What learners see when a check exceeds it belongs in a functional requirement.

Give each constraint a stable `CON-NNN` ID, create `con/CON-NNN.md` from the template above and link it in the Active table.
Record its scope, source and design consequence in the body.

Keep proposals in the relevant requirement or architecture record until decided.
When a constraint no longer applies, keep its record and ID, move its row to **Inactive**, explain why in the body and list any successor in the frontmatter `successor` field.
