---
name: loadSkillsDir
description: Load skills from configured directories with safety checks.
metadata: {"openclaw":{"skillKey":"loadSkillsDir"}}
---

# loadSkillsDir

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "loadSkillsDir" or its workflow objective.

## Procedure
1. Resolve realpath and enforce root containment before read.
2. Apply file-size and candidate-count limits to prevent overload.
3. Validate name/description and invocation policy consistently.
4. Emit structured diagnostics for skipped/invalid skill entries.
5. Cache successful loads and invalidate only on SKILL.md changes.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
