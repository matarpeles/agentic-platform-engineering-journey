# Craft User Stories Skill

> Orchestrates the user story creation process using bundled reference documents and the ideas bank

## When to Use This Skill

Use this skill after you have gathered customer context through either:

**For Existing Customers:**
- Port environment discovery (blueprints, integrations from Port MCP)
- Identified pain points from discovery
- Understanding of stakeholder personas

**For New Customers (No Port Environment):**
- Manually provided tech stack
- Stated pain points and goals
- Understanding of stakeholder personas

**Note**: Customer environment context is optional - the skill works with just pain points and tech stack.

## How This Skill Works

This skill orchestrates the user story crafting process by referencing bundled documents.

**Reference documents are in this skill's folder:**
- `references/port-solutions.md` - Port's solutions and pain mapping
- `references/story-quality.md` - Good/bad examples and quality criteria
- `references/success-metrics.md` - Measurable KPIs
- `references/kappa-query.md` - How to query for guides
- `references/writing-guidelines.md` - Professional writing standards

## Step-by-Step Process

### Step 1: Load Port Solutions Context

Read `references/port-solutions.md` to understand:
- Port's 7 key solutions (Autonomous Tickets, Self-Healing Incidents, Resource Management, etc.)
- Classic IDP use cases (Service Catalog, DORA Metrics, Scorecards, etc.)
- Pain point → Solution mapping table
- Discovery signals for each solution

**Use this to**: Match customer pain points to the right Port solutions

### Step 2: Review Story Quality Standards

Read `references/story-quality.md` to learn:
- Good user story examples (7 examples with explanations)
- Bad user story examples (5 anti-patterns to avoid)
- User story template and quality checklist
- Impact/effort sizing guidelines (S/M/L)

**Use this to**: Ensure your stories meet quality standards

### Step 3: Load Success Metrics Reference

Read `references/success-metrics.md` to understand:
- Which metrics are measurable and collectible
- How to map pain points to appropriate KPIs
- Good vs bad metric examples
- Required format: `[Metric]: [Current] → [Target] ([Data source])`

**Use this to**: Ensure KPIs in user stories are quantifiable and trackable

### Step 4: Query for Relevant Guides

Read `references/kappa-query.md` to understand:
- How to query Kappa by pain point, tech stack, or use case
- Query patterns for common discovery signals
- Guide prioritization logic
- Fallback strategy when Kappa unavailable

**Use this to**: Find relevant Port guides to reference in stories

### Step 5: Browse Ideas Bank Examples

Browse `ideas-bank/user-stories/[category]/` matching your use cases:

| Category | Path | When to Use |
|----------|------|-------------|
| For Developers | `ideas-bank/user-stories/for-developers/` | Service discovery, onboarding |
| For Managers | `ideas-bank/user-stories/for-managers/` | Visibility, dashboards |
| Insights | `ideas-bank/user-stories/insights/` | DORA metrics, analytics |
| Compliance | `ideas-bank/user-stories/compliance/` | Standards, scorecards |
| Security | `ideas-bank/user-stories/security/` | Vulnerabilities, AppSec |
| Incident Management | `ideas-bank/user-stories/incident-management/` | MTTR, on-call |
| Ephemeral Environments | `ideas-bank/user-stories/ephemeral-environments/` | Dev env provisioning |
| Kubernetes | `ideas-bank/user-stories/kubernetes-argocd/` | K8s visibility |
| API Management | `ideas-bank/user-stories/api-management/` | API catalog |

**Use this to**: Get inspiration from real user story examples

### Step 6: Draft User Stories

Follow the format from `references/story-quality.md`:

```
**As a** [specific persona]
**I want** [Port capability]
**So that** [measurable business outcome]
```

Apply quality criteria:
- Specific to discovered pain
- Actionable in Port
- Measurable outcome
- Business value clear

Avoid pitfalls:
- Too vague
- Too technical
- Missing outcome
- Unrealistic scope

### Step 7: Rank and Select

Rank stories by:
1. **Impact/Effort ratio** - High impact + Low effort = top priority
2. **Pain severity** - How much does this hurt the customer?
3. **Stakeholder alignment** - Does this matter to decision makers?
4. **Quick wins** - Can we show value in POC timeframe?

Return the top 10-15 stories.

## Output Format

Generate the full JSON output matching the PM Agent schema:

```json
{
  "session_id": "string (if provided)",
  "company_name": "string",
  "generated_at": "ISO timestamp",
  "discovery_summary": {
    "tech_stack": ["string"],
    "primary_pain_points": ["string"],
    "stakeholders": ["string"],
    "matched_solutions": ["<SOLUTION_ENUM>"]
  },
  "user_stories": [
    {
      "id": "US-001",
      "title": "Short descriptive title",
      "story": "As a [role], I want [action] so that [outcome]",
      "addresses_pain": "Quote or description of pain point",
      "port_solution": "<SOLUTION_ENUM>",
      "impact": "High | Medium | Low",
      "effort": "S | M | L",
      "kpis": [
        {
          "metric": "string",
          "direction": "up" | "down" | "neutral",
          "magnitude": "high" | "medium" | "low",
          "target": "string (optional)",
          "description": "string"
        }
      ],
      "prerequisites": ["What needs to be in place first"]
    }
  ]
}
```

**CRITICAL - `<SOLUTION_ENUM>` must be one of these exact values:**
- `Autonomous Ticket Resolution`
- `Self-Healing Incident Management`
- `Resource Management`
- `Engineering Intelligence`
- `Agentic Work Management`
- `Engineer Onboarding`
- `Autonomous Security Management`

**Rules:**
- Only include solutions **clearly identified** from discovery - don't force matches
- Use **exact strings** above (case-sensitive, no modifications)
- `matched_solutions` can be empty `[]` if no clear match
- Each `port_solution` must map to an identified pain point

Generate 10-15 user stories in the `user_stories` array.
