---
name: debug
description: Perform root-cause debugging instead of symptom-only fixes.
metadata: {"openclaw":{"skillKey":"debug"}}
---

# debug

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "debug" or its workflow objective.

## Procedure
1. Write a failure statement: expected, actual, first observed commit/environment.
2. Instrument only the suspected path and collect one high-signal trace.
3. Prove or falsify each hypothesis in priority order; do not patch blindly.
4. Fix the earliest invariant break and add regression checks.
5. Publish post-fix evidence: before/after behavior and residual risk.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
