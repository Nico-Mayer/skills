---
name: subagent-spec-review
description: >-
  Delegates an independent review of a proposed OpenSpec change to an isolated subagent that applies the ponytail skill, returning actionable findings on scope, design, specs, and tasks to the parent agent.
pattern: reviewer
category: quality
---
# Subagent Spec Review

## Steps

### Step 1: Check Skill Availability

Check whether the `ponytail` skill is available. If unavailable, report the issue to the parent agent and stop.

### Step 2: Find the Change

Identify the OpenSpec change to review: the name given by the user, else the only active change in `openspec/changes/` (excluding `archive/`). If several are active and none was named, ask which one.

### Step 3: Prepare Context

Collect the minimum context required for the review:
- Path to the change folder: `proposal.md`, `design.md`, `tasks.md`, and delta specs under `specs/`.
- Paths to the main specs in `openspec/specs/` that the delta specs modify.
- Path to `openspec/config.yaml` and the project's agent instructions (`AGENTS.md` or `CLAUDE.md`), if present.

Pass paths, not file contents. Do not include parent conversation history or unrelated context.

### Step 4: Delegate Review

Spawn an isolated subagent with no dependency on the parent agent's conversation history.

Provide only the prepared context and instruct the subagent to:
- Load and follow the `ponytail` skill, applying its lens to the plan instead of code.
- Read the change artifacts and the code they touch to check claims against reality.
- Look for: scope beyond the stated problem, features or options nobody asked for, abstractions or new dependencies the codebase or an existing library already covers, missing callers, tests, or platforms the change must reach, contradictions between proposal, design, specs, and tasks, conflicts with main specs, and violations of `openspec/config.yaml` rules.
- Avoid modifying files or implementing anything.
- Return actionable findings with severity and file/line references.

### Step 5: Report

Wait for the subagent to complete and forward its report to the parent agent, including:
1. Summary (ready/not ready + one-line verdict).
2. Findings (severity, location, description).
3. Recommended changes to the artifacts, smallest first.
4. Explicit confirmation if no actionable findings were identified.

If delegation fails, report the failure rather than claiming the review succeeded.
