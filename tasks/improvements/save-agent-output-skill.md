# Improvement: Save Agent Output Skill

## Problem

Currently, agents are "asked" via the workflow prompt to write output files to `sessions/{session_id}/`. This relies on the agent following instructions, which is not deterministic.

If an agent fails to write the output file (or writes it to the wrong location), the workflow will still commit whatever is there, potentially leaving the session in a broken state.

## Proposed Solution

Create a Claude skill called `save-agent-output` that agents call at the end of their execution to write output deterministically.

## Skill Specification

**File**: `.claude/skills/save-agent-output.md`

```markdown
# Save Agent Output Skill

> Deterministically save agent output to the session branch

## When to Use

Call this skill at the END of agent execution to save the final output JSON.

## Parameters

- `session_id`: The session ID (from workflow context)
- `agent`: The agent name (pm, planner, roi, builder, reviewer)
- `output`: The JSON object to save

## Output Filenames by Agent

| Agent | Output File |
|-------|-------------|
| pm | user-stories.json |
| planner | implementation-plan.json |
| roi | use-cases.json |
| builder | credentials.json |
| reviewer | review-result.json |

## Process

1. Determine output filename from agent type
2. Construct path: `sessions/{session_id}/{filename}`
3. Write JSON using the Write tool
4. Confirm file was written

## Example Usage

```
Save the following output for the pm agent in session a1b2c3d4-20250111:

{
  "user_stories": [...],
  "discovery": {...}
}
```
```

## Implementation

Add to each agent's instructions (pm-agent.md, planner-agent.md, etc.):

```markdown
## Final Step: Save Output

At the end of execution, use the `save-agent-output` skill to save your output:

1. Compile your final output JSON
2. Call the skill with session_id, agent type, and output
3. The skill will write to the correct location
```

## Benefits

- **Deterministic**: File is always written to the correct location
- **Consistent**: All agents use the same pattern
- **Debuggable**: Easy to trace if output saving fails
- **Extensible**: Can add validation, formatting, etc. to the skill

## Priority

Low - The current approach (workflow prompt) works. Implement this if agents start failing to write output correctly.

## Effort

S (Small) - Just creating one skill file and updating agent instructions
