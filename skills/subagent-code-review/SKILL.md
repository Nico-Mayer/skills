---
name: subagent-code-review
description: >-
  Checks for the availability of ponytail-review and delegates independent code reviews to an isolated subagent with minimal change context, returning actionable findings to the parent agent.
pattern: reviewer
category: quality
---
# Subagent Code Review

## Steps

### Step 1: Check Skill Availability

Check whether the `ponytail-review` skill is available. If unavailable, report the issue to the parent agent and stop.

### Step 2: Prepare Context

Collect the minimum context required for the review:
- Change description and requirements.
- Git diff of the changes.
- Relevant file paths and surrounding code.

Do not include parent conversation history or unrelated context.

### Step 3: Delegate Review

Spawn an isolated subagent with no dependency on the parent agent's conversation history.

Provide only the prepared context and instruct the subagent to:
- Load and follow the `ponytail-review` skill.
- Independently review the changes.
- Avoid modifying files or implementing fixes.
- Return actionable findings with severity and file/line references.

### Step 4: Report

Wait for the subagent to complete and forward its report to the parent agent, including:
1. Summary (pass/fail + one-line verdict).
2. Findings (severity, location, description).
3. Recommended fixes.
4. Explicit confirmation if no actionable findings were identified.

If delegation fails, report the failure rather than claiming the review succeeded.
