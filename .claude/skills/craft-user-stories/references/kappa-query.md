# Kappa Query Patterns - PM Agent Guide

> How to query Kappa (Port's documentation system) to find relevant guides for user stories

## What is Kappa?

Kappa is Port's technical documentation and guide repository. It contains:
- Step-by-step implementation guides
- Use case tutorials
- Integration setup instructions
- Best practices and patterns
- Reference architectures

**PM Agent's Goal**: Query Kappa to find guides that match the customer's discovered tech stack and pain points, then reference them in user stories.

---

## Query Strategy

### 1. Discovery-Driven Queries

Based on what you discover about the customer, query Kappa in this order:

```
Priority 1: Pain Point Queries
├─ Query by stated pain ("incident management", "vulnerability tracking")
├─ Most relevant to immediate needs
└─ Highest conversion to user stories

Priority 2: Tech Stack Queries
├─ Query by discovered integrations ("kubernetes", "github actions", "pagerduty")
├─ Shows what's possible with existing tools
└─ Lower friction (already using these tools)

Priority 3: Use Case Queries
├─ Query by Port use case category ("service catalog", "dora metrics")
├─ Broader exploration
└─ Good for "what else is possible?"
```

---

## Query Patterns by Discovery Signal

### When Customer Says: "High MTTR / Slow Incident Response"

**Kappa Queries:**
```
1. "incident management guide"
2. "pagerduty integration setup"
3. "on-call rotation automation"
4. "mttr reduction best practices"
5. "incident context aggregation"
```

**Expected Guides:**
- How to set up PagerDuty integration
- Creating incident response workflows
- Building on-call dashboards
- Incident postmortem automation

**User Story Direction:**
→ Self-Healing Incident Management
→ Service Catalog (for ownership context)
→ Automated incident triage

---

### When Customer Says: "Developers waiting for environments"

**Kappa Queries:**
```
1. "ephemeral environments setup"
2. "self-service infrastructure guide"
3. "terraform integration"
4. "kubernetes namespace provisioning"
5. "developer self-service portal"
```

**Expected Guides:**
- Setting up Terraform Cloud actions
- K8s namespace self-service
- Environment lifecycle management
- TTL-based cleanup automation

**User Story Direction:**
→ Resource Management (Ephemeral Environments)
→ Self-Service Actions with guardrails
→ Developer Homepage

---

### When Customer Says: "No engineering metrics / Management has no visibility"

**Kappa Queries:**
```
1. "dora metrics dashboard setup"
2. "engineering intelligence guide"
3. "deployment frequency tracking"
4. "change failure rate calculation"
5. "executive dashboard examples"
```

**Expected Guides:**
- DORA metrics implementation
- CI/CD integration for deployment tracking
- Building leadership dashboards
- Team performance analytics

**User Story Direction:**
→ Engineering Intelligence
→ DORA Metrics Dashboard
→ Executive Dashboard

---

### When Customer Says: "Service discovery problems / Can't find owners"

**Kappa Queries:**
```
1. "service catalog setup guide"
2. "github service discovery"
3. "service ownership best practices"
4. "software catalog architecture"
5. "developer portal homepage"
```

**Expected Guides:**
- Service catalog blueprint design
- Automatic service discovery from GitHub
- Ownership mapping patterns
- Search and discovery UI

**User Story Direction:**
→ Service Catalog
→ Developer Homepage
→ Ownership clarity

---

### When Customer Says: "Vulnerability backlog / Security debt"

**Kappa Queries:**
```
1. "appsec vulnerability management"
2. "snyk integration guide"
3. "security remediation workflows"
4. "vulnerability prioritization"
5. "compliance tracking setup"
```

**Expected Guides:**
- Integrating Snyk/Dependabot
- Building security scorecards
- Automated remediation workflows
- Vulnerability ownership assignment

**User Story Direction:**
→ Autonomous Security Management
→ Production Readiness Scorecards
→ Compliance tracking

---

### When Customer Says: "Manual processes / Too many tickets"

**Kappa Queries:**
```
1. "automation workflows guide"
2. "self-service actions setup"
3. "approval workflows"
4. "github actions integration"
5. "ticket automation patterns"
```

**Expected Guides:**
- Creating self-service actions
- Workflow automation with approvals
- Integrating with CI/CD
- Autonomous ticket handling

**User Story Direction:**
→ Autonomous Ticket Resolution
→ Self-Service Actions
→ Workflow Automation

---

### When Customer Says: "Inconsistent quality / No standards"

**Kappa Queries:**
```
1. "production readiness scorecards"
2. "standards enforcement guide"
3. "compliance scorecard setup"
4. "quality metrics tracking"
5. "remediation initiatives"
```

**Expected Guides:**
- Creating scorecard rules
- Automated compliance checks
- Remediation workflows
- Policy as code patterns

**User Story Direction:**
→ Production Readiness Scorecards
→ Standards Enforcement
→ Governance automation

---

## Query Patterns by Discovered Tech Stack

### Discovered: Kubernetes + ArgoCD

**Kappa Queries:**
```
1. "kubernetes integration setup"
2. "argocd deployment tracking"
3. "k8s resource visibility"
4. "cluster cost tracking"
5. "k8s namespace management"
```

**User Story Direction:**
→ K8s & ArgoCD visibility
→ Cluster resource catalog
→ Deployment status tracking

---

### Discovered: GitHub / GitLab

**Kappa Queries:**
```
1. "github integration guide"
2. "service discovery from git"
3. "pull request workflows"
4. "github actions self-service"
5. "repository catalog setup"
```

**User Story Direction:**
→ Service Catalog (from repos)
→ DORA metrics (from deployments)
→ Self-service GitHub Actions

---

### Discovered: PagerDuty / Opsgenie

**Kappa Queries:**
```
1. "pagerduty integration"
2. "incident management setup"
3. "on-call schedule visibility"
4. "alert correlation patterns"
5. "incident postmortem automation"
```

**User Story Direction:**
→ Incident Management
→ Self-Healing Incidents
→ On-call visibility

---

### Discovered: AWS / GCP / Azure

**Kappa Queries:**
```
1. "cloud resource catalog setup"
2. "aws integration guide"
3. "cloud cost tracking"
4. "finops dashboard setup"
5. "cloud resource provisioning"
```

**User Story Direction:**
→ Cloud Resource Catalog
→ FinOps / Cost tracking
→ Self-service cloud provisioning

---

### Discovered: Datadog / Prometheus

**Kappa Queries:**
```
1. "datadog integration"
2. "service health metrics"
3. "monitoring data aggregation"
4. "slo tracking setup"
5. "performance dashboard"
```

**User Story Direction:**
→ Service health visibility
→ SLO/SLI tracking
→ Performance dashboards

---

### Discovered: Snyk / Dependabot / SonarQube

**Kappa Queries:**
```
1. "snyk vulnerability integration"
2. "security scanning automation"
3. "dependency vulnerability tracking"
4. "code quality scorecards"
5. "security remediation workflows"
```

**User Story Direction:**
→ Autonomous Security Management
→ Vulnerability prioritization
→ Security scorecards

---

## Query Syntax (MCP Tool or REST API)

### If using Kappa MCP Tool

```javascript
// Query by keyword
mcp__kappa__search({
  query: "incident management guide",
  limit: 5
})

// Query by use case category
mcp__kappa__search({
  query: "service catalog",
  category: "for-developers",
  limit: 3
})

// Query by technology
mcp__kappa__search({
  query: "kubernetes",
  tags: ["integration", "setup"],
  limit: 5
})
```

### If using Kappa REST API

```bash
# Search by keyword
GET /api/guides?q=incident+management&limit=5

# Filter by category
GET /api/guides?category=self-service&limit=5

# Search by tech stack
GET /api/guides?tech=kubernetes&tech=argocd&limit=5
```

---

## Matching Blueprints to Guides

When you discover existing blueprints in Port, map them to Kappa guides:

| Discovered Blueprint | Kappa Query | Likely Guide |
|---------------------|-------------|--------------|
| `service` | "service catalog setup" | Service catalog architecture |
| `incident` | "incident management" | PagerDuty incident tracking |
| `deployment` | "dora metrics guide" | Deployment frequency tracking |
| `vulnerability` | "security remediation" | Snyk vulnerability management |
| `cloud_resource` | "cloud catalog setup" | AWS/GCP resource discovery |
| `team` | "ownership mapping" | Team structure best practices |
| `environment` | "ephemeral environments" | Self-service env provisioning |

---

## Guide Prioritization Logic

When multiple guides match, prioritize by:

### 1. Relevance to Pain (Highest Priority)
- Customer explicitly mentioned this problem
- Direct alignment with their stated goals

### 2. Tech Stack Match (High Priority)
- Guide requires tools they already have
- Lower implementation friction

### 3. Quick Wins (Medium Priority)
- Guides marked as "Small" effort
- Can show value in POC timeframe

### 4. Strategic Value (Medium Priority)
- Aligns with executive priorities
- High ROI potential

### 5. Prerequisites Met (Required)
- Don't suggest guides requiring integrations they don't have
- Unless the integration is part of the recommendation

---

## Fallback Strategy: When Kappa is Unavailable

If Kappa MCP/API is down or unavailable, use the **Ideas Bank** as backup:

```
1. Read from ideas-bank/user-stories/[category]/
2. Match category to discovered pain:
   - Pain: "incidents" → ideas-bank/user-stories/incident-management/
   - Pain: "environments" → ideas-bank/user-stories/ephemeral-environments/
   - Pain: "security" → ideas-bank/user-stories/security/
3. Reference example stories instead of guides
4. Note in output: "Limited guide coverage (Kappa unavailable)"
```

**Ideas Bank Structure:**
```
ideas-bank/user-stories/
├── for-developers/
├── for-managers/
├── insights/
├── compliance/
├── api-management/
├── incident-management/
├── ephemeral-environments/
├── kubernetes-argocd/
└── security/
```

---

## Output Format: Referencing Guides in User Stories

When crafting user stories, reference guides like this:

```json
{
  "id": "US-001",
  "title": "Self-Service Environment Provisioning",
  "story": "As a backend developer, I want to...",
  "inspired_by": "Kappa Guide: Ephemeral Environments Setup",
  "implementation_reference": "kappa://guides/ephemeral-environments/setup",
  "related_guides": [
    "Terraform Cloud Integration",
    "K8s Namespace Self-Service",
    "Environment Lifecycle Management"
  ]
}
```

---

## Example: Full Discovery → Query → Story Flow

### 1. Discovery Input
```json
{
  "company": "Acme Corp",
  "tech_stack": ["Kubernetes", "GitHub", "PagerDuty"],
  "pain_points": ["High MTTR", "Manual environment setup"],
  "blueprints_found": ["service", "deployment", "incident"]
}
```

### 2. Kappa Queries Executed
```
Query 1: "incident management pagerduty" → Found 3 guides
Query 2: "kubernetes self-service environments" → Found 4 guides
Query 3: "github service catalog" → Found 2 guides
Query 4: "dora metrics deployment tracking" → Found 3 guides
```

### 3. User Stories Generated (with guide references)

**Story 1:**
```
As an SRE on-call engineer
I want automated incident triage with service ownership context
So that I can resolve P1 incidents 50% faster

Inspired by: Kappa Guide - "PagerDuty Incident Response Workflows"
Related: Service Catalog setup, On-call rotation management
```

**Story 2:**
```
As a backend developer
I want one-click K8s namespace provisioning with Terraform
So that I can spin up dev environments in 5 minutes instead of 2 days

Inspired by: Kappa Guide - "Kubernetes Self-Service Environments"
Related: Terraform Cloud actions, TTL-based cleanup
```

---

## Quality Check: Are Your Queries Working?

Good query results should:
- ✅ Return 2-5 relevant guides per query
- ✅ Match the customer's tech stack
- ✅ Address their stated pain points
- ✅ Be actionable (not too theoretical)
- ✅ Have clear implementation steps

Bad query results:
- ❌ Too many results (>10) - query too broad
- ❌ No results - try synonyms or broader terms
- ❌ Guides for tools they don't have - check tech stack match
- ❌ Overly theoretical - look for "setup" or "guide" suffixed queries

---

**Usage**: The PM Agent should use these query patterns during Step 2 of the discovery process (after environment discovery, before crafting user stories).
