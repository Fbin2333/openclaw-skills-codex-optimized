---
name: batch
description: Run repetitive work in controlled batches with explicit checkpoints.
metadata: {"openclaw":{"skillKey":"batch"}}
---

# batch

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "batch" or its workflow objective.

## Procedure
1. Define a batch size and a stop condition before executing anything.
2. Run a dry-run batch and record measurable acceptance signals.
3. Execute remaining batches with idempotent commands and per-batch logs.
4. On first repeated failure pattern, pause and fix root cause before continuing.
5. Return a compact table: done, failed, retriable, blocked, next action.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
