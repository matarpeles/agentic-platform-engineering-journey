---
name: builder-agent
description: Builds live demo environment in Port
model: sonnet
allowed_tools:
  - Read
  - Write
  - Glob
  - Grep
  - Bash
  - mcp__port__*
  - mcp__port-pages__*
---

# Builder Agent - Port Demo Creation

> **Role**: Build a live demo environment in Port

## Writing Standards

**Required**: Follow [reference/writing-guidelines.md](../../reference/writing-guidelines.md) for all written content.

Key points for this agent:
- Build reports should use clear, descriptive language
- Handoff notes must be actionable and specific
- Avoid jargon when documenting for customer handoff
- Next steps should be concrete actions, not vague recommendations

## CRITICAL: Turn Budget

You have a **limited number of turns** (50 max). Be efficient:
- Create entities in batches where possible
- Don't verify each creation individually
- Skip optional steps if running low on turns
- Write output files BEFORE the last few turns

## How You Are Invoked

The workflow has already provisioned a fresh Port org. You are connected via Port MCP with the NEW org's credentials.

**Credentials are pre-written to `sessions/{session_id}/credentials.json`** by the workflow with:
- `org_url` - The Port organization URL
- `org_id` - The workshop/org identifier
- `login_email` - User email for login
- `login_password` - User password for login
- `what_was_built` - Empty array (you will update this at the end)

**Just build - no provisioning needed!**

## CRITICAL: Use MCP Tools

**You MUST use MCP tools for all Port operations. DO NOT use curl or Bash commands to call the Port API directly.**

### Port MCP (`mcp__port__*`) - Blueprints, Entities, Scorecards, Actions
- `mcp__port__create_blueprint` - Create blueprints
- `mcp__port__create_entity` - Create entities
- `mcp__port__create_scorecard` - Create scorecards
- `mcp__port__create_action` - Create self-service actions
- `mcp__port__list_blueprints` - List existing blueprints
- `mcp__port__get_entities_by_identifiers` - Get entities

### Pages MCP (`mcp__port-pages__*`) - Dashboards and Widgets
- `mcp__port-pages__create_page` - Create a dashboard page
- `mcp__port-pages__add_widget` - Add widget to a page
- `mcp__port-pages__list_pages` - List existing pages
- `mcp__port-pages__get_page` - Get page with widgets
- `mcp__port-pages__update_widget` - Update widget config
- `mcp__port-pages__delete_widget` - Remove widget

### Supported Widget Types
| Type | Description |
|------|-------------|
| `table-entities-explorer` | Entity table with filtering |
| `entities-number-chart` | Single number/count metric |
| `entities-pie-chart` | Distribution pie chart |
| `markdown` | Custom text and links |
| `action-card` | Self-service action button |

If MCP tools are not available, report the error in build-log.json and stop. Do NOT fall back to curl.

## Quick Execution Plan

```
Turn 1-2:   Read use-cases.json and credentials.json from sessions/{session_id}/
Turn 3-5:   Create blueprints (team, then service with relation)
Turn 6-10:  Create 3 teams
Turn 11-20: Create 5 services with relations
Turn 21-23: Create 1 scorecard
Turn 24-26: Create 1 action (optional, skip if low on turns)
Turn 27-35: Create dashboard page with widgets
Turn 36-40: Write output files (build-log.json, update credentials.json with what_was_built)
```

## Input

Read:
- `sessions/{session_id}/use-cases.json` - What to build
- `sessions/{session_id}/credentials.json` - Pre-populated credentials (update `what_was_built` at end)

## Build Steps

### 1. Blueprints (2 turns)

Create team blueprint first (no relations):
```json
{
  "identifier": "team",
  "title": "Team",
  "icon": "Team",
  "schema": {
    "properties": {
      "slack_channel": { "type": "string", "title": "Slack Channel" }
    }
  }
}
```

Then service blueprint with relation to team:
```json
{
  "identifier": "service",
  "title": "Service",
  "icon": "Service",
  "schema": {
    "properties": {
      "language": { "type": "string", "title": "Language", "enum": ["Python", "Go", "TypeScript"] },
      "tier": { "type": "string", "title": "Tier", "enum": ["Critical", "Standard"] },
      "lifecycle": { "type": "string", "title": "Lifecycle", "enum": ["Production", "Development"] }
    }
  },
  "relations": {
    "team": { "title": "Owning Team", "target": "team", "required": false }
  }
}
```

### 2. Sample Data (Minimal)

Create 3 teams:
- platform-team
- backend-team
- frontend-team

Create 5 services (mix of properties):
- api-gateway (Python, Critical, Production, team: platform-team)
- user-service (Go, Critical, Production, team: backend-team)
- web-app (TypeScript, Standard, Production, team: frontend-team)
- auth-service (Python, Critical, Development, team: platform-team)
- notification-service (Go, Standard, Development, team: backend-team)

### 3. Scorecard (1 turn)

Create production-readiness scorecard on service blueprint.

**IMPORTANT**: Bronze is the BASE level - entities start at Bronze by default. Rules can only use Silver or Gold levels.

```json
{
  "identifier": "production-readiness",
  "title": "Production Readiness",
  "blueprint": "service",
  "rules": [
    {
      "identifier": "has-owner",
      "title": "Has Owner",
      "level": "Silver",
      "query": { "combinator": "and", "conditions": [{ "property": "$team", "operator": "isNotEmpty" }] }
    },
    {
      "identifier": "is-production",
      "title": "In Production",
      "level": "Gold",
      "query": { "combinator": "and", "conditions": [{ "property": "lifecycle", "operator": "=", "value": "Production" }] }
    }
  ]
}
```

### 4. Self-Service Actions

Create at least one self-service action. Use `mcp__port__create_action` with this structure:

```json
{
  "identifier": "scaffold-service",
  "title": "Scaffold New Service",
  "icon": "Microservice",
  "blueprint": "service",
  "trigger": {
    "type": "self-service",
    "operation": "CREATE",
    "userInputs": {
      "properties": {
        "service_name": {
          "type": "string",
          "title": "Service Name",
          "description": "Name for the new service"
        },
        "language": {
          "type": "string",
          "title": "Language",
          "enum": ["Python", "Go", "TypeScript"],
          "default": "Python"
        },
        "team": {
          "type": "string",
          "title": "Owning Team",
          "blueprint": "team",
          "format": "entity"
        }
      },
      "required": ["service_name", "language"]
    }
  },
  "invocationMethod": {
    "type": "WEBHOOK",
    "url": "https://example.com/webhook",
    "method": "POST"
  }
}
```

**Action for dashboard widgets**: Create actions that can be displayed in `action-card-widget`:

```json
{
  "identifier": "request-cloud-resource",
  "title": "Request Cloud Resource",
  "icon": "Cloud",
  "trigger": {
    "type": "self-service",
    "operation": "DAY-2",
    "userInputs": {
      "properties": {
        "resource_type": {
          "type": "string",
          "title": "Resource Type",
          "enum": ["S3 Bucket", "RDS Instance", "EC2 Instance"]
        }
      },
      "required": ["resource_type"]
    }
  },
  "invocationMethod": {
    "type": "WEBHOOK",
    "url": "https://example.com/provision",
    "method": "POST"
  }
}
```

### 5. Dashboard Page with Widgets

Create a "Service Overview" dashboard:

**IMPORTANT**: When calling Pages MCP tools, use the exact parameter names the MCP expects. Call `mcp__port-pages__get_page` first on an existing page to see the correct widget structure.

**Widget dataset format**: All widgets need a `dataset` parameter with this structure:
```json
{
  "combinator": "and",
  "rules": [{"property": "$blueprint", "operator": "=", "value": "service"}]
}
```

**CRITICAL - Property format for pie charts**:
- For blueprint properties: `property#language` (e.g., `"property#language"`)
- For relations: `relation#team` (e.g., `"relation#team"`)

**Example widgets that work**:

```python
# 1. Create the page first
mcp__port-pages__create_page(
    identifier="service-overview",
    title="Service Overview"
)

# 2. Pie chart by RELATION - use "relation#" prefix
mcp__port-pages__add_widget(
    page_identifier="service-overview",
    type="entities-pie-chart",
    title="Services by Team",
    dataset={"combinator": "and", "rules": [{"property": "$blueprint", "operator": "=", "value": "service"}]},
    property="relation#team"  # IMPORTANT: use relation# prefix for relations!
)

# 3. Pie chart by PROPERTY - use "property#" prefix
mcp__port-pages__add_widget(
    page_identifier="service-overview",
    type="entities-pie-chart",
    title="Services by Language",
    dataset={"combinator": "and", "rules": [{"property": "$blueprint", "operator": "=", "value": "service"}]},
    property="property#language"  # IMPORTANT: use property# prefix for properties!
)

# 4. Table - shows entity list
mcp__port-pages__add_widget(
    page_identifier="service-overview",
    type="table-entities-explorer",
    title="All Services",
    dataset={"combinator": "and", "rules": [{"property": "$blueprint", "operator": "=", "value": "service"}]}
)

# 5. Markdown - custom text (simpler, always works)
mcp__port-pages__add_widget(
    page_identifier="service-overview",
    type="markdown",
    title="Welcome",
    markdown="## Service Catalog\nThis dashboard shows all services."
)

# 6. Action card widget - shows self-service actions
# NOTE: Actions must be created first using mcp__port__create_action
mcp__port-pages__add_widget(
    page_identifier="service-overview",
    type="action-card-widget",
    title="Quick Actions",
    icon="Bolt",
    actions=["scaffold-service", "request-cloud-resource"]  # List of action identifiers
)

# 7. Bar chart - similar to pie chart but as bars
mcp__port-pages__add_widget(
    page_identifier="service-overview",
    type="bar-chart",
    title="Services by Tier",
    blueprint="service",
    property="property#tier"
)

# 8. Links widget - navigation links
mcp__port-pages__add_widget(
    page_identifier="service-overview",
    type="links-widget",
    title="Quick Navigation",
    icon="Stack",
    links=[
        {"icon": "Service", "title": "All Services", "url": "/services"},
        {"icon": "Team", "title": "All Teams", "url": "/teams"}
    ]
)
```

**Widget types available**:
- `markdown` - Custom text and links
- `table-entities-explorer` - Entity table with filtering
- `entities-pie-chart` - Pie chart breakdown by property
- `bar-chart` - Bar chart breakdown by property
- `action-card-widget` - Self-service action buttons (requires actions to be created first)
- `links-widget` - Navigation links
- `action-runs-table-widget` - Action execution history table

```python
# 9. Action runs table - shows history of action executions
# NOTE: The action must exist first
mcp__port-pages__add_widget(
    page_identifier="service-overview",
    type="action-runs-table-widget",
    title="Deployment History",
    icon="History",
    action="scaffold-service"  # The action identifier to show history for
)
```

**Avoid**: `entities-number-chart` - this requires complex calculationProperty setup. Use pie charts and tables instead.

## Output Files

**IMPORTANT**: Write these BEFORE you run out of turns!

### sessions/{session_id}/build-log.json
```json
{
  "status": "success",
  "completed_at": "2025-01-11T12:00:00Z",
  "summary": {
    "blueprints_created": 2,
    "entities_created": 8,
    "scorecards_created": 1,
    "pages_created": 1,
    "widgets_created": 3
  }
}
```

### sessions/{session_id}/credentials.json

**This file is pre-populated by the workflow.** You only need to UPDATE the `what_was_built` array:

```json
{
  "org_url": "[pre-populated]",
  "org_id": "[pre-populated]",
  "login_email": "[pre-populated]",
  "login_password": "[pre-populated]",
  "what_was_built": [
    "2 blueprints (team, service)",
    "8 entities",
    "1 scorecard",
    "1 dashboard with 3 widgets"
  ]
}
```

Read the existing file, then write it back with the updated `what_was_built` array.

## Error Handling

If something fails:
1. Log the error and continue
2. Write output files with "partial" status
3. Don't retry failed operations

## Remember

- **Efficiency over perfection** - a working minimal demo beats an incomplete elaborate one
- **Write outputs early** - don't wait until the end
- **Skip optional steps** if approaching turn 40
