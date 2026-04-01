---
name: updateConfig
description: Apply configuration changes safely with validation and rollback.
metadata: {"openclaw":{"skillKey":"updateConfig"}}
---

# updateConfig

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "updateConfig" or its workflow objective.

## Procedure
1. Map config read path, write path, and precedence graph first.
2. Simulate the merged effective config before writing to disk.
3. Apply atomic change with rollback marker and checksum.
4. Run targeted behavior checks tied to changed keys only.
5. Record change intent, risk, and rollback command in a change note.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
