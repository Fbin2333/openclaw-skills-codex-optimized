---
name: clawApi
description: Work directly with Claw/OpenClaw API endpoints and auth flows.
metadata: {"openclaw":{"skillKey":"clawApi"}}
---

# clawApi

Mode: optimized for shorter path, stronger gates, and measurable verification.

## Trigger
Use this skill when the task explicitly matches "clawApi" or its workflow objective.

## Procedure
1. Pin endpoint, auth source, and timeout policy before the first call.
2. Probe with a contract test request and capture exact schema deviations.
3. Normalize responses into a strict internal shape before downstream steps.
4. Classify errors into auth, quota, validation, transport, and server buckets.
5. Propose one targeted remediation per bucket, then re-run only failing probes.

## Output Contract
Return a compact decision-focused result: action taken, evidence, remaining risk, and next step.
