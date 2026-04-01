---
name: verify
description: Verify implementation outcomes using the smallest sufficient test set.
metadata: {"openclaw":{"skillKey":"verify"}}
---

# verify

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "verify" or its workflow objective.

## Procedure
1. Derive verification matrix directly from changed files and risk map.
2. Run deterministic checks first, flaky/integration checks second.
3. Capture machine-readable evidence artifacts for each gate.
4. Fail the run if any critical path lacks verification evidence.
5. Return residual risk score with concrete mitigation options.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
