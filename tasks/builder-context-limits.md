# Builder Agent Context Limits

## Problem

The builder agent is hitting the **50-turn limit** before completing all tasks.

### Failed Job

**URL**: https://github.com/port-experimental/agentic-platform-engineering-journey/actions/runs/20901934756/job/60049172461

**Error**: `error_max_turns` - Agent used all 50 turns without completing.

### What Was Completed (before hitting limit)

- Team blueprint
- Microservice blueprint with relations
- Environment blueprint
- Infrastructure blueprint
- 3 team entities
- 8 microservice entities
- 3 environment entities
- Sample infrastructure entities
- Terragrunt Standards Compliance scorecard
- Production Readiness scorecard
- Self-service actions for environments
- Infrastructure Code Catalog dashboard
- **In progress**: My Environments dashboard (last successful call)

### What Was NOT Completed

- Microservices Standards Dashboard
- build-log.json output file
- credentials.json output file

### Stats

| Metric | Value |
|--------|-------|
| Turns used | 50 (max) |
| Duration | ~4 minutes |
| Cost | $1.27 USD |
| Model | claude-sonnet-4-5 |

---

## Root Cause

The builder agent is doing **two jobs**:

1. **Planning**: Analyzing use-cases.json, deciding what blueprints/entities/widgets to create
2. **Executing**: Making individual MCP tool calls to Port API

Each tool call typically takes 1 turn, and the agent is making calls sequentially rather than in parallel batches.

---

## Solutions

### Option 1: Two-Phase Workflow (Recommended)

Split builder into two sequential GitHub Action steps:

```
Phase 1: builder-planner (10-15 turns, Sonnet)
├── Read use-cases.json
├── Analyze requirements
└── Output: build-plan.json (machine-readable execution plan)

Phase 2: builder-executor (40-50 turns, Haiku)
├── Read build-plan.json
├── Execute plan mechanically (no thinking)
└── Output: build-log.json, credentials.json
```

**Benefits**:
- Planner uses Sonnet for intelligence
- Executor uses Haiku (20x cheaper, sufficient for API calls)
- Clear separation of concerns
- Executor doesn't waste turns on planning

### Option 2: Pre-computed Build Plan from Solution Agent

Have the solution agent output a **machine-readable build plan** instead of just use-cases.json:

```json
{
  "blueprints": [
    {"identifier": "team", "title": "Team", "schema": {...}},
    {"identifier": "service", "title": "Service", "schema": {...}}
  ],
  "entities": [
    {"blueprint": "team", "identifier": "platform-team", "properties": {...}}
  ],
  "scorecards": [...],
  "dashboards": [...]
}
```

Then builder agent **only executes** - no planning needed.

**Benefits**:
- Builder becomes a simple executor
- Solution agent already understands requirements
- Single source of truth for what gets built

### Option 3: Parallel Tool Calls (Optimize Current Agent)

Claude can call **multiple tools in a single turn**. Update builder-agent.md:

```markdown
## CRITICAL: Parallel Execution

When creating multiple items of the same type, call ALL in ONE turn:

WRONG (3 turns):
Turn 1: create_entity("team-1")
Turn 2: create_entity("team-2")
Turn 3: create_entity("team-3")

RIGHT (1 turn):
Turn 1: create_entity("team-1") + create_entity("team-2") + create_entity("team-3")
```

**Benefits**:
- No architecture change
- Could reduce turns from 50 → 20
- Simple prompt update

### Option 4: Increase Turn Limit + Use Haiku

Simple configuration change:

```yaml
claude_args: "--max-turns 100 --model haiku"
```

**Benefits**:
- Minimal change
- Haiku is ~20x cheaper than Sonnet
- Good enough for mechanical API calls

**Drawbacks**:
- Doesn't address underlying inefficiency
- May still hit limits on complex builds

### Option 5: Sub-agents for Parallel Execution

Use Task tool to spawn specialized workers:

```
Main Agent (orchestrator)
├── Task("builder-blueprints", "Create blueprints...")
├── Task("builder-entities", "Create entities...")
├── Task("builder-scorecards", "Create scorecards...")
└── Task("builder-dashboards", "Create dashboards...")
```

**Important Constraints**:
- Sub-agents CANNOT spawn other sub-agents (flat hierarchy)
- Sub-agents need MCP tool access (verify this works in GitHub Action)
- Main orchestrator uses Task tool, workers use MCP tools

**Benefits**:
- True parallelization
- Each worker has isolated context
- Can use Haiku for workers

---

## Recommendation

**Implement Option 1 + Option 3**:

1. Update solution agent to output detailed `build-plan.json`
2. Update builder agent to:
   - Read the pre-computed plan (no analysis)
   - Use parallel tool calls for batched creates
   - Use Haiku model for execution
3. Optionally split into planner/executor phases if still hitting limits

### Implementation Steps

1. [ ] Define `build-plan.json` schema
2. [ ] Update solution-agent to generate build-plan.json
3. [ ] Update builder-agent.md with parallel execution instructions
4. [ ] Test with `--model haiku` and `--max-turns 75`
5. [ ] If needed, split into two workflow steps

---

## Related Files

- [.claude/agents/builder-agent.md](../.claude/agents/builder-agent.md) - Current builder agent
- [.github/workflows/run-agent.yml](../.github/workflows/run-agent.yml) - Workflow config (line 377: claude_args)
