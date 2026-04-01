---
name: loop
description: Run persistent execution loops with explicit stop rules and health checks.
metadata: {"openclaw":{"skillKey":"loop"}}
---

# loop

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "loop" or its workflow objective.

## Procedure
1. Specify iteration SLA, max budget, and invariant checks up front.
2. Track convergence metrics each iteration, not just pass/fail.
3. Auto-escalate when metric trend stalls for N iterations.
4. Separate retriable vs non-retriable failures with different handlers.
5. Return convergence chart data and final decision rationale.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
