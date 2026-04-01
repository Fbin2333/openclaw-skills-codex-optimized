---
name: clawApiContent
description: Normalize and validate content block payloads used in Claw/OpenClaw API calls.
metadata: {"openclaw":{"skillKey":"clawApiContent"}}
---

# clawApiContent

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "clawApiContent" or its workflow objective.

## Procedure
1. Define canonical block schema and reject unknown fields early.
2. Run deterministic normalization for text/tool/image blocks.
3. Generate a diff view between original and normalized payload.
4. Fail fast on lossy transformations and request explicit user confirmation.
5. Emit a validation summary with counts by block type and error class.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
