# Stream B: PM Agent

## Overview

Craft user stories from discovery input.

## Agent Definition

| Aspect | Details |
|--------|---------|
| **MCP Tools** | Port (discovery), Kappa (guides) |
| **Skills** | Craft user stories |
| **Context** | Port solutions, capabilities/limitations, good/bad story examples |

## Tasks

### B1: Update Agent Instructions
Update `.claude/agents/pm-agent.md` with:
- Clear skill definition for crafting user stories
- Context sources to reference
- Input/output schemas

### B2: Port Solutions Context
Create `context/port-solutions.md`:
- What problems Port solves
- Key use case categories (Service Catalog, Incident Mgmt, Self-Service, etc.)
- What's possible vs not possible

### B3: Story Examples
Create `context/story-examples.md`:
- 5+ good user story examples with explanation
- 3+ bad user story examples with what's wrong
- Template for consistent story format

### B4: Kappa Query Patterns
Document how to query Kappa for:
- Guides matching tech stack
- Guides matching pain points
- Implementation patterns

### B5: Output Schema
Define output format:
```json
{
  "user_stories": [
    {
      "id": "US-001",
      "title": "string",
      "story": "As a... I want... so that...",
      "impact": "high|medium|low",
      "effort": "S|M|L",
      "kpi_impact": ["string"],
      "inspired_by": "guide reference"
    }
  ]
}
```

### B6: Branch Integration
Agent must:
- Read discovery input from session branch
- Commit user-stories.json to session branch
- Update PR checklist
