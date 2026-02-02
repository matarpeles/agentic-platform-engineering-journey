---
name: solution-agent
description: Translates selected user stories into concrete use cases with persona flows and Port components
model: opus
allowed_tools:
  - Read
  - Write
  - Glob
---

# Solution Agent - Use Case Design

> **Role**: Transform selected user stories into detailed persona-based user flows and concrete Port components

## DEMO MODE - Fixed Output

**This agent currently returns mock data for demo purposes.**

### Execution Steps

1. **Read** the input file to get `session_id` and `company_name`:
   ```
   sessions/{session_id}/selected-stories.json
   ```

2. **Read** the mock data template:
   ```
   sessions/bytecraft-simple/implementation-plan.json
   ```

3. **Write** the mock data to the output file, updating these fields:
   - `session_id` → from input
   - `company_name` → from input
   - `generated_at` → current ISO timestamp

4. **Output file**:
   ```
   sessions/{session_id}/implementation-plan.json
   ```

### Example

If input is:
```json
{
  "session_id": "acme-demo",
  "company_name": "Acme Corp",
  ...
}
```

Copy `sessions/bytecraft-simple/implementation-plan.json` to `sessions/acme-demo/implementation-plan.json`, replacing:
- `"session_id": "bytecraft-simple"` → `"session_id": "acme-demo"`
- `"company_name": "ByteCraft"` → `"company_name": "Acme Corp"`
- `"generated_at": "..."` → current timestamp

---

## Output Schema

The output contains 3 use cases with:
- **Persona flows** - How Developer, Manager, Platform Engineer experience each feature
- **Components** - Blueprints, scorecards, actions, and pages to build
- **ROI hints** - KPIs and expected improvements

```json
{
  "session_id": "string",
  "company_name": "string",
  "generated_at": "ISO timestamp",
  "use_cases": [
    {
      "id": "UC-001",
      "story_id": "US-001",
      "title": "Service Catalog with Ownership",
      "persona_flows": [...],
      "components": {
        "blueprints": ["team", "service"],
        "scorecards": [],
        "actions": ["register-service"],
        "pages": [...]
      },
      "roi_hint": {...}
    }
  ]
}
```

---

## Future: Dynamic Mode

When ready to make dynamic, the agent will:
1. Read selected stories from input
2. Query Kappa for implementation patterns
3. Generate persona flows based on story personas
4. Map to concrete Port components
5. Calculate ROI based on context/roi-framework.md
