# Assumptions

Record an uncertain claim here when a design decision depends on it and evidence could change that decision.
The [constraints register](../constraints/README.md) lists limits the design must respect.

## Active

Status mirrors each record's frontmatter.

| ID                        | Assumption                                                      | Status     |
| ------------------------- | --------------------------------------------------------------- | ---------- |
| [ASM-001](asm/ASM-001.md) | One memory limit works across supported VM profiles             | unverified |
| [ASM-002](asm/ASM-002.md) | Each VM can store a learner’s submission history for the course | unverified |
| [ASM-003](asm/ASM-003.md) | Instructors publish exercises free of malicious code            | unverified |

## Inactive

| ID  | Assumption | Status | Reason | Successor |
| --- | ---------- | ------ | ------ | --------- |

## Record template

Copy this skeleton for a new assumption.
Header fields live in YAML frontmatter before the title, in this order:

```markdown
---
status: unverified
successor:
  - "[<Successor ASM>](<relative path>)"
---

# ASM-NNN · <Title>

## Assumption

<The uncertain claim the design depends on>

## Why it matters

<The decisions that depend on this claim>

## Validation

<How to check the claim, and what to revisit if it fails>
```

- Frontmatter fields come first, before the title, in exactly this order: `status`, `successor`.
  Omit optional fields rather than leaving them empty.
- **status** is `unverified`, `validated` or `invalidated`, so the validation state can be read from the frontmatter.
  `unverified` means the claim has not yet been settled by evidence.
  `validated` means evidence supports the claim for the scope tested.
  `invalidated` means evidence contradicts the claim for the scope tested.
- **successor** lists the replacing records as quoted Markdown-link strings and is required exactly when the record is in the Inactive index.
  The record body explains why it became inactive.
- Header fields live in frontmatter, not in a bold header list in the body.
  Converting a header to frontmatter must not change the record's normative content.

## How to maintain the register

Give each assumption a stable `ASM-NNN` ID and its own file in `asm/`, created from the template above and linked in the Active table.
State the claim, link the decisions that depend on it, describe how to check it and identify what to revisit if it fails.

Start with `unverified` in the frontmatter.
When evidence supports or contradicts the claim, link the results, record the scope tested and update the frontmatter status and the index to `validated` or `invalidated`.
Reopen the assumption if the workload or environment changes beyond that scope, returning the frontmatter status to `unverified`.

Keep an assumption active while the design depends on it or the consequences of invalidation remain unresolved.
When it becomes obsolete or another assumption replaces it, move it to **Inactive**, retain its frontmatter status, explain why in the body and list any successor in the frontmatter `successor` field.
