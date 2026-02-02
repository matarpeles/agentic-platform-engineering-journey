# Stream C: Solution Agent

## Overview

Translate user stories into concrete use cases with ROI hints.

## Agent Definition

| Aspect | Details |
|--------|---------|
| **MCP Tools** | Kappa |
| **Skills** | Data model best practices, Self-service best practices, Interfaces best practices, AI agents best practices, Story → use case translation |
| **Context** | Good examples, Historical plans, Previous demo environments |

## Tasks

### C1: Create Agent Instructions
Create `.claude/agents/solution-agent.md`:
- Purpose: translate desired outcomes → concrete use cases
- Skills definitions
- Context sources
- Input/output schemas

### C2: Best Practices Context
Create context files for each skill:
- `context/data-model-best-practices.md`
- `context/self-service-best-practices.md`
- `context/interfaces-best-practices.md`
- `context/ai-agents-best-practices.md`

### C3: Historical Plans Repository
Create `reference/historical-demos/`:
- Structure for storing completed demo configurations
- 2-3 example demos with full specs
- Query patterns for finding relevant demos

### C4: ROI Framework
Create `context/roi-framework.md`:
- KPI categories (MTTR, deployment frequency, etc.)
- Typical improvements by use case type
- How to present ROI hints to users

### C5: Use Case Schema
Define output format:
```json
{
  "use_cases": [
    {
      "id": "UC-001",
      "story_id": "US-001",
      "title": "string",
      "description": "what will be built",
      "components": {
        "blueprints": ["service", "team"],
        "scorecards": ["readiness"],
        "actions": ["scaffold-service"]
      },
      "roi_hint": {
        "kpi": "MTTR",
        "expected_improvement": "30-40%",
        "rationale": "string"
      }
    }
  ]
}
```

### C6: Branch Integration
Agent must:
- Read selected stories from session branch
- Commit use-cases.json to session branch
- Update PR checklist
