# Assumptions

Record an uncertain claim here when a design decision depends on it and evidence could change that decision.
The [constraints register](../constraints/README.md) lists limits the design must respect.

## Active

| ID                        | Assumption                                                      | Status     |
| ------------------------- | --------------------------------------------------------------- | ---------- |
| [ASM-001](asm/ASM-001.md) | One memory limit works across supported VM profiles             | Unverified |
| [ASM-002](asm/ASM-002.md) | Each VM can store a learner’s submission history for the course | Unverified |

## Inactive

| ID  | Assumption | Status | Reason | Successor |
| --- | ---------- | ------ | ------ | --------- |

## How to maintain the register

Give each assumption a stable `ASM-NNN` ID and its own file in `asm/`.
State the claim, link the decisions that depend on it, describe how to check it and identify what to revisit if it fails.

Start with **Unverified**.
When evidence supports or contradicts the claim, link the results, record the scope tested and update the record and index to **Validated** or **Invalidated**.
Reopen the assumption if the workload or environment changes beyond that scope.

Keep an assumption active while the design depends on it or the consequences of invalidation remain unresolved.
When it becomes obsolete or another assumption replaces it, move it to **Inactive**, retain its validation status, explain why and link any successor.
