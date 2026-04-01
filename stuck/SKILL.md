---
name: stuck
description: Recover when progress stalls or context becomes inconsistent.
metadata: {"openclaw":{"skillKey":"stuck"}}
---

# stuck

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "stuck" or its workflow objective.

## Procedure
1. Detect stall by timebox/iteration threshold, not by intuition.
2. Classify block type: missing info, tool failure, logic conflict, external dependency.
3. Run one discriminating experiment per block type to cut uncertainty fast.
4. Escalate with a concrete decision request when local unblock fails.
5. Log anti-patterns to prevent repeated stalls in future runs.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
