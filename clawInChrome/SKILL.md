---
name: clawInChrome
description: Run Claw/OpenClaw workflows through Chrome/browser context safely.
metadata: {"openclaw":{"skillKey":"clawInChrome"}}
---

# clawInChrome

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "clawInChrome" or its workflow objective.

## Procedure
1. Define deterministic preconditions: URL, auth state, viewport, locale.
2. Use resilient selectors plus fallback selectors per critical action.
3. After each action, assert expected state with explicit pass/fail checks.
4. On mismatch, collect console/network evidence before retrying once.
5. Return a replayable action log and root-cause hypothesis for any failure.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
