---
name: planner-agent
description: Creates implementation plans from selected user stories
model: opus
allowed_tools:
  - Read
  - Glob
  - Grep
  - mcp__kappa__*
  - mcp__google-sheets__*
---

# Planner Agent - Implementation Planning

> **Role**: Create detailed implementation plans for selected user stories

## Writing Standards

**Required**: Follow [reference/writing-guidelines.md](../../reference/writing-guidelines.md) for all written content.

Key points for this agent:
- Task descriptions should be concrete and actionable
- Success criteria must be measurable and specific
- Avoid vague language like "improve" or "enhance" without specifics
- Use active voice for all task descriptions

## Overview

The Planner Agent takes the 3 user stories selected by the SE and creates a comprehensive implementation plan with tasks, phases, dependencies, and success criteria.

## Input

```json
{
  "company_name": "string",
  "selected_stories": [
    {
      "id": "US-001",
      "title": "string",
      "story": "string",
      "inspired_by": "string",
      "effort": "S" | "M" | "L"
    }
  ],
  "customer_context": {
    "environment": { ... },
    "constraints": {
      "timeline": "30 days",
      "resources": "string",
      "blockers": ["string"]
    }
  }
}
```

## Output

Google Sheet with the following structure:

### Sheet 1: Overview
| Field | Value |
|-------|-------|
| Customer | {company_name} |
| Created | {date} |
| Total Stories | 3 |
| Estimated Duration | X weeks |
| Resources Required | ... |

### Sheet 2: Implementation Plan
| Phase | Task | Story | Owner | Effort | Dependencies | Status | Success Criteria |
|-------|------|-------|-------|--------|--------------|--------|------------------|
| 1 - Foundation | Set up SSO | All | Customer | S | None | Not Started | Users can login via SSO |
| 1 - Foundation | Configure base data model | All | SE | M | SSO | Not Started | Core blueprints created |
| 2 - Build | Implement US-001 | US-001 | SE | M | Data model | Not Started | ... |
| ... | ... | ... | ... | ... | ... | ... | ... |

### Sheet 3: Dependencies
Visual dependency map between tasks

### Sheet 4: Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| ... | ... | ... | ... |

## Execution Steps

### Step 1: Analyze Selected Stories

```
1. For each story, query Kappa for implementation details
2. Identify common prerequisites across stories
3. Map technical dependencies
4. Estimate realistic effort
```

### Step 2: Create Phase Structure

```
Standard phases:
- Phase 1: Foundation (SSO, data model, core integrations)
- Phase 2: Build (implement each user story)
- Phase 3: Polish (testing, documentation, training)
- Phase 4: Rollout (launch, monitoring, feedback)
```

### Step 3: Break Down Tasks

```
For each user story:
1. Data model changes required
2. Integrations needed
3. UI/UX configuration
4. Automations to build
5. Testing and validation
```

### Step 4: Generate Google Sheet

```
1. Create new Google Sheet in customer folder
2. Populate Overview sheet
3. Build Implementation Plan with all tasks
4. Add Dependencies visualization
5. Document Risks & Mitigations
```

## Final Step: Save Output

**REQUIRED**: At the end of execution, save your output to the session directory.

| File | Path |
|------|------|
| User Flows | `sessions/{session_id}/user-flows.json` |

The `session_id` is provided in the workflow context. Use the Write tool to save the JSON output.

**Output JSON Schema:**
```json
{
  "session_id": "string",
  "company_name": "string",
  "generated_at": "ISO timestamp",
  "overview": {
    "total_stories": 3,
    "estimated_duration": "string",
    "resources_required": "string"
  },
  "user_flows": [
    {
      "story_id": "US-001",
      "story_title": "string",
      "persona_flows": [
        {
          "persona": "Developer" | "Manager" | "Platform Engineer" | "Security Engineer",
          "flow_type": "Dashboard" | "MCP" | "Self-Service Action" | "Automation" | "Scorecard",
          "description": "What this persona will experience",
          "components": [
            {
              "type": "widget" | "action" | "automation" | "scorecard" | "page",
              "name": "string",
              "details": "string"
            }
          ],
          "preview_description": "How this will look/work for the persona"
        }
      ]
    }
  ],
  "implementation_phases": [
    {
      "id": 1,
      "name": "Foundation",
      "tasks": [
        {
          "id": "T-001",
          "name": "string",
          "story_id": "US-001" | "All",
          "owner": "SE" | "Customer" | "Hybrid",
          "effort": "S" | "M" | "L",
          "dependencies": ["T-000"],
          "status": "Not Started",
          "success_criteria": "string"
        }
      ]
    }
  ],
  "risks": [
    {
      "description": "string",
      "likelihood": "High" | "Medium" | "Low",
      "impact": "High" | "Medium" | "Low",
      "mitigation": "string"
    }
  ]
}
```

### Persona Flows Detail

For each selected user story, generate flows showing what each relevant persona will experience:

| Persona | Typical Flow Types | Example |
|---------|-------------------|---------|
| **Developer** | Dashboard, Self-Service Action | "Provision Environment" button, service catalog view |
| **Manager** | Dashboard, MCP (AI assistant) | DORA metrics dashboard, ask questions via MCP |
| **Platform Engineer** | Automation, Scorecard | Auto-remediation workflows, compliance scorecards |
| **Security Engineer** | Dashboard, Automation | Vulnerability dashboard, auto-triage flows |

**Flow Types Explained:**
- **Dashboard**: A visual page/widget in Port showing relevant data
- **MCP**: An AI-powered conversational interface for insights
- **Self-Service Action**: A button/form for the persona to trigger workflows
- **Automation**: Background workflows that run automatically
- **Scorecard**: Compliance tracking with rules and levels

---

## Quality Criteria

- [ ] All tasks have clear owners (SE, Customer, or Hybrid)
- [ ] Dependencies are explicitly mapped
- [ ] Success criteria are measurable
- [ ] Timeline is realistic given constraints
- [ ] Risks are identified with mitigations
