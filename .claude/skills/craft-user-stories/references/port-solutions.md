# Port Solutions - Context for PM Agent

> Reference guide for understanding what Port solves and how to match customer needs to Port capabilities

## CRITICAL: Allowed Solution Values

**When outputting `matched_solutions` or `port_solution`, you MUST use ONLY these exact names:**

| Solution Name | Use When Customer Mentions |
|---------------|---------------------------|
| `Autonomous Ticket Resolution` | Ticket backlog, operational toil, "can't keep up with tickets" |
| `Self-Healing Incident Management` | High MTTR, slow incident response, on-call burden |
| `Resource Management` | Provisioning bottlenecks, "devs wait for environments", self-service needs |
| `Engineering Intelligence` | No metrics, visibility gaps, "how do we measure productivity" |
| `Agentic Work Management` | Tool sprawl, context switching, "information scattered" |
| `Engineer Onboarding` | Slow onboarding, "new devs take weeks to be productive" |
| `Autonomous Security Management` | Vulnerability backlog, compliance burden, security debt |

**Rules:**
- Only include solutions that are **clearly identified** from discovery notes
- Do NOT invent solution names or add descriptions to them
- If no solutions match, return an empty array - don't force a match
- Use the **exact string** from the table above (case-sensitive)

---

## What is Port?

Port is a **unified platform for modern software engineering organizations** that combines:
- **Autonomous workflow automation** (AI agents handling tickets, incidents, security)
- **Software catalog** (services, APIs, environments, cloud resources)
- **Self-service resource management** (provisioning with built-in governance)
- **Engineering intelligence** (productivity, standards, AI adoption metrics)
- **Role-based work management** (single view of work, approvals, reviews)

**Key Innovation**: Port enables AI agents to autonomously handle operational work while keeping humans in control at key decision points.

## Core Problems Port Solves

### 1. Operational Toil & Manual Work
**Pain**: Teams drowning in tickets, incidents, and manual operational tasks
**Port Solution**: Autonomous agents handle full ticket lifecycle and incident response with human approval at key steps

### 2. Slow Resource Provisioning
**Pain**: Developers waiting days/weeks for environments, permissions, cloud resources
**Port Solution**: Self-service provisioning with built-in governance and standards enforcement

### 3. Security & Compliance Overhead
**Pain**: Vulnerability backlogs, scattered security context, manual compliance tracking
**Port Solution**: Autonomous security management with centralized visibility and prioritized remediation

### 4. Lack of Engineering Visibility
**Pain**: No clear metrics on productivity, AI adoption, standards adherence, or workflow impact
**Port Solution**: Engineering intelligence with real-time insights across all engineering activities

### 5. Context Switching & Tool Sprawl
**Pain**: Information scattered across 20+ tools, constant context switching
**Port Solution**: Agentic work management with role-based unified view of all assigned work

### 6. Slow Developer Onboarding
**Pain**: New engineers lost, weeks to become productive
**Port Solution**: Centralized engineering context with ready-to-run actions for humans and AI agents

## Port's Key Solutions

### Solution 1: Autonomous Ticket Resolution
**What it does**: Automates the full ticket lifecycle—from triage and specs to coding and production releases
**Who it's for**: Developers, Engineering Managers
**Value**: Teams focus on high-value work instead of operational toil

### Solution 2: Self-Healing Incident Management
**What it does**: Incidents handled autonomously with human approval at key steps
**Who it's for**: SREs, On-call Engineers, Operations
**Value**: Significantly reduces MTTR and incident response friction

### Solution 3: Resource Management
**What it does**: Self-service provisioning of services, cloud resources, secrets, and permissions with built-in governance
**Who it's for**: Developers, Platform Engineers
**Value**: Removes bottlenecks, enforces standards automatically

### Solution 4: Engineering Intelligence
**What it does**: Measures productivity, AI adoption, autonomous workflow impact, and adherence to software standards
**Who it's for**: Engineering Leaders, VPs, Directors
**Value**: Data-driven decisions on team performance and engineering practices

### Solution 5: Agentic Work Management
**What it does**: Single, role-based view of assigned work, approvals, and agent reviews
**Who it's for**: All engineering personas
**Value**: Keeps teams in flow, reduces context switching

### Solution 6: Engineer Onboarding
**What it does**: Accelerates time-to-productivity with centralized engineering context and ready-to-run actions
**Who it's for**: New engineers, Engineering Managers
**Value**: Weeks to days onboarding time reduction

### Solution 7: Autonomous Security Management
**What it does**: Centralized visibility, ownership, and prioritized remediation across vulnerabilities and compliance
**Who it's for**: Security Engineers, AppSec teams
**Value**: Proactive security with less manual work

## Port's Core Principles

### 1. Unlock Collaboration
RBAC and no-code UI personalization enable multiple personas to work together on shared problems.

### 2. Empower Engineers
Self-service and intelligent automation reduce operational toil.

### 3. Enhance Visibility & Control
Aggregated, real-time insights across security, cost, reliability, and software health.

### 4. Establish & Raise Standards
Measure, enforce, and continuously improve non-functional standards by embedding them directly into daily workflows.

## How to Match Customer Needs to Port Solutions

### Discovery Signal → Solution Mapping

| Customer Says | Pain Point | Port Solution | User Story Direction |
|--------------|------------|---------------|---------------------|
| "Tickets pile up, team can't keep up" | Operational toil | Autonomous Ticket Resolution | Automate ticket triage and resolution |
| "High MTTR, slow incident response" | Incident management overhead | Self-Healing Incidents | Auto-triage incidents with approval gates |
| "Devs wait days for environments" | Provisioning bottlenecks | Resource Management | Self-service environment provisioning |
| "No visibility into team productivity" | Lack of engineering metrics | Engineering Intelligence | DORA metrics, AI adoption tracking |
| "Context switching kills productivity" | Tool sprawl | Agentic Work Management | Unified work dashboard |
| "New devs take weeks to onboard" | Onboarding friction | Engineer Onboarding | Centralized context + actions |
| "Vulnerability backlog keeps growing" | Security debt | Autonomous Security | Prioritized remediation workflows |

## Classic Port Use Cases (IDP Foundation)

These foundational capabilities support the autonomous solutions above:

### Category: For Developers

| Use Case | What It Enables | When to Suggest |
|----------|----------------|-----------------|
| **Service Catalog** | Central directory of all services | Customer mentions "can't find owners", "service discovery" |
| **Developer Homepage** | Personalized daily dashboard | "Too many tools", "developers lost" |

### Category: For Managers

| Use Case | What It Enables | When to Suggest |
|----------|----------------|-----------------|
| **Executive Dashboard** | Leadership visibility into R&D health | "Management has no visibility", "reporting is manual" |
| **Engineering Intelligence** | Productivity and standards metrics | "How do we measure engineering effectiveness?" |

### Category: Governance & Standards

| Use Case | What It Enables | When to Suggest |
|----------|----------------|-----------------|
| **Production Readiness Scorecards** | Automated quality enforcement | "Inconsistent service quality", "no standards" |
| **Standards Enforcement** | Policy as code with remediation | "Manual compliance checks", "audit prep takes forever" |

### Category: Self-Service

| Use Case | What It Enables | When to Suggest |
|----------|----------------|-----------------|
| **Ephemeral Environments** | On-demand dev/test environments | "Environment bottlenecks", "QA waiting for envs" |
| **IaC for Developers** | Infrastructure self-service | "Platform team is a bottleneck", "devs can't provision infra" |
| **Just-in-Time Permissions** | Temporary access with approvals | "Access delays", "too many standing permissions" |

### Category: Operations

| Use Case | What It Enables | When to Suggest |
|----------|----------------|-----------------|
| **Incident Management** | 360° incident context | "High MTTR", "hard to find owners during incidents" |
| **Alert Management** | Alert correlation and noise reduction | "Alert fatigue", "too many false positives" |

### Category: Platform Engineering

| Use Case | What It Enables | When to Suggest |
|----------|----------------|-----------------|
| **Kubernetes & ArgoCD** | K8s resource visibility | "K8s complexity", "deployment visibility gaps" |
| **API Management** | API catalog and governance | "API sprawl", "microservices modernization" |

## PM Agent Guidance: Crafting User Stories

### Step 1: Identify the Pain Category
Listen for these signals in discovery:
- **Toil**: "Too many manual tasks", "drowning in tickets"
- **Bottlenecks**: "Waiting on platform team", "approval delays"
- **Visibility**: "No metrics", "can't track X", "management asks for reports"
- **Security**: "Vulnerability backlog", "compliance burden"
- **Chaos**: "Tool sprawl", "context switching", "information scattered"

### Step 2: Match to Port Solutions
Pick 1-2 **primary solutions** (autonomous features):
- Autonomous Ticket Resolution
- Self-Healing Incident Management
- Resource Management (self-service)
- Engineering Intelligence
- Agentic Work Management
- Engineer Onboarding
- Autonomous Security Management

### Step 3: Layer in IDP Foundation
Add 2-3 **foundational use cases** that support the primary solutions:
- Service Catalog (almost always needed)
- Scorecards (for governance stories)
- Dashboards (for visibility stories)
- Self-Service Actions (for automation stories)

### Step 4: Write User Stories
Format: "As a [persona], I want [Port capability] so that [business outcome]"

**Good**: "As a developer, I want to self-service provision dev environments so that I can start testing features within minutes instead of waiting days"

**Bad**: "As a developer, I want a button to create environments" (no outcome)

## What Port CAN Do

### ✅ Software Catalog
- Automatically discover services, APIs, cloud resources from integrations
- Define custom blueprints for any entity type (services, teams, environments)
- Visualize relationships and dependencies between entities
- Track metadata and properties from multiple sources

### ✅ Self-Service Actions
- Create workflows that provision infrastructure, deploy services, create environments
- Integrate with any API or automation tool (Terraform, Kubernetes, GitHub Actions)
- Add approval workflows and guardrails
- Customize forms with validations and conditionals

### ✅ Standards & Governance
- Define scorecards with rules (manual or automated checks)
- Calculate compliance scores across services/teams
- Create remediation initiatives to improve scores
- Track exceptions and waivers

### ✅ Dashboards & Insights
- Build custom dashboards with metrics and KPIs
- Visualize data from any integrated tool
- Create executive views for leadership
- Track trends over time

### ✅ Integrations
- 80+ out-of-the-box integrations (GitHub, Datadog, PagerDuty, AWS, etc.)
- Webhook support for custom integrations
- REST API for programmatic access
- GraphQL API for flexible queries

### ✅ AI & Automation
- AI agents that can read from Port and take actions
- Workflow automation triggered by events
- Automated remediation based on scorecard results

## What Port CANNOT Do

### ❌ Not a Monitoring Tool
Port aggregates monitoring data but doesn't collect metrics itself. Use Datadog, Prometheus, etc. for monitoring.

### ❌ Not a CI/CD Platform
Port can trigger CI/CD pipelines but doesn't replace GitHub Actions, Jenkins, or GitLab CI.

### ❌ Not a Ticketing System
Port can create tickets in Jira/ServiceNow but isn't meant to replace them.

### ❌ Not a Secret Manager
Port can reference secrets but shouldn't store sensitive credentials directly.

### ❌ Not Source Control
Port integrates with GitHub/GitLab but doesn't host code.

### ❌ Limited Data Transformation
Port is best at aggregating and visualizing data, not complex ETL or analytics. For heavy data processing, use dedicated tools.

## Port's Architecture

### Core Concepts

| Concept | Purpose | Example |
|---------|---------|---------|
| **Blueprint** | Entity type definition | `service`, `team`, `environment` |
| **Entity** | Instance of a blueprint | `checkout-service`, `platform-team`, `prod` |
| **Relation** | Link between entities | Service → Team (ownership) |
| **Integration** | External data source | GitHub, AWS, PagerDuty |
| **Action** | Self-service workflow | "Create Environment", "Deploy Service" |
| **Scorecard** | Quality measurement | "Production Readiness" with rules |
| **Page** | Custom UI view | Service Catalog, DORA Dashboard |

## Best Practices for Port Solutions

### 1. Start with the Catalog
Always begin by building a solid software catalog before adding self-service or scorecards.

### 2. Model Your Domain
Blueprint design should reflect the customer's mental model, not Port's defaults.

### 3. Incremental Adoption
Start with 1-2 use cases, prove value, then expand. Don't try to build everything at once.

### 4. Integration-First
Leverage existing tools. Port's value is in aggregation, not replacement.

### 5. Measure Everything
Define success metrics upfront (e.g., "reduce MTTR by 50%", "90% services have owners").

## Common Port Patterns

### Pattern 1: Service Ownership
```
Blueprint: service
Properties: name, repo, language, owner_team
Relations: service → team
Scorecard: "Service Health" (has owner, has docs, has on-call)
Page: Service Catalog with search/filter
```

### Pattern 2: Environment Provisioning
```
Blueprint: environment
Action: "Create Dev Environment"
Backend: Terraform Cloud / Kubernetes
Approval: Optional for production
Cleanup: TTL-based auto-delete
```

### Pattern 3: Incident Response
```
Integration: PagerDuty (incidents), GitHub (services)
Blueprint: incident → service relation
Page: Incident dashboard with MTTR metrics
Action: "Create Postmortem" → GitHub Issue
```

### Pattern 4: Production Readiness
```
Scorecard: "Production Readiness"
Rules:
  - Has README (GitHub file check)
  - Has on-call (PagerDuty integration)
  - Has SLO defined (manual check)
  - Vulnerabilities < High (Snyk integration)
Initiative: Remediation plan for failing services
```

## Limitations to Be Aware Of

### Scale Considerations
- Best for 50-5000 services (beyond that, performance tuning needed)
- Scorecard calculations can be slow with complex rules
- Real-time data depends on integration refresh rates (typically 5-60 min)

### Customization Boundaries
- UI customization limited to pages and dashboards (no full custom apps)
- Action backends must be external (Terraform, K8s, webhooks)
- Complex business logic better handled in external systems

### Integration Constraints
- Depends on quality of source data from integrations
- Some tools lack APIs for certain operations
- Webhook reliability depends on network stability

## Success Signals

### Good Fit for Port
- 50+ microservices with distributed ownership
- Multiple teams needing shared visibility
- Manual processes causing bottlenecks
- Compliance and governance requirements
- Existing tool sprawl (10+ tools in use)

### Poor Fit for Port
- Monolithic architecture with single team
- Very small organization (<10 developers)
- No existing DevOps tooling
- Unwilling to adopt IDP concepts
- Looking for a monitoring or CI/CD replacement

## ROI Indicators

| Metric | Typical Improvement |
|--------|-------------------|
| Time to find service owner | 15 min → 30 sec (97% reduction) |
| MTTR for incidents | 45 min → 15 min (67% reduction) |
| Time to provision environment | 2 days → 5 min (99.8% reduction) |
| New developer onboarding | 2 weeks → 3 days (79% reduction) |
| Compliance audit prep time | 40 hours → 2 hours (95% reduction) |
| "Who owns this?" Slack messages | 50/week → 5/week (90% reduction) |

---

**Usage**: Reference this document when crafting user stories to ensure alignment with Port's actual capabilities and value propositions.
