# User Story Examples - PM Agent Reference

> Good vs bad user story examples with explanations to guide the PM Agent

## The User Story Formula

```
As a [specific persona]
I want [concrete Port capability]
So that [measurable business outcome]
```

**Key Components:**
1. **Persona**: Specific role (not "user" or "team")
2. **Capability**: What Port enables (not how it's built)
3. **Outcome**: Business value (not features)

---

## Good User Story Examples

### Example 1: Autonomous Incident Management

**User Story:**
```
As an SRE on-call engineer
I want incidents to be automatically triaged with suggested remediation steps
So that I can resolve P1 incidents 50% faster without manually hunting for context
```

**Why This is Good:**
- ✅ **Specific persona**: SRE on-call engineer (not generic "developer")
- ✅ **Clear capability**: Auto-triage + suggested remediation (autonomous solution)
- ✅ **Measurable outcome**: "50% faster" with specific pain point (manual context hunting)
- ✅ **Tied to pain**: Addresses high MTTR and incident response friction
- ✅ **Achievable in Port**: Self-Healing Incident Management solution

**Port Solution**: Self-Healing Incident Management
**Effort**: M (Medium)
**Impact**: High
**Prerequisites**: PagerDuty integration, service catalog with ownership

---

### Example 2: Self-Service Environment Provisioning

**User Story:**
```
As a backend developer
I want to provision a fully-configured development environment with one click
So that I can start testing new features within 5 minutes instead of waiting 2 days for platform team
```

**Why This is Good:**
- ✅ **Specific persona**: Backend developer (clear audience)
- ✅ **Clear capability**: One-click environment provisioning (self-service)
- ✅ **Quantified outcome**: "5 minutes vs 2 days" (dramatic improvement)
- ✅ **Addresses bottleneck**: Platform team dependency removed
- ✅ **Business value**: Velocity increase, reduced context switching

**Port Solution**: Resource Management (Ephemeral Environments)
**Effort**: M (Medium)
**Impact**: High
**Prerequisites**: Terraform/K8s integration, resource templates

---

### Example 3: Engineering Intelligence Dashboard

**User Story:**
```
As a VP of Engineering
I want a real-time dashboard showing DORA metrics and AI adoption rates across all teams
So that I can make data-driven decisions on where to invest in developer productivity
```

**Why This is Good:**
- ✅ **Leadership persona**: VP of Engineering (decision maker)
- ✅ **Specific metrics**: DORA + AI adoption (not vague "visibility")
- ✅ **Clear outcome**: Data-driven investment decisions
- ✅ **Strategic value**: Aligns with business goals
- ✅ **Real-time emphasis**: Solves "manual reporting" pain

**Port Solution**: Engineering Intelligence
**Effort**: M (Medium)
**Impact**: High (executive buy-in)
**Prerequisites**: CI/CD integration, deployment tracking

---

### Example 4: Vulnerability Prioritization

**User Story:**
```
As a security engineer
I want vulnerabilities automatically prioritized by service criticality and ownership
So that I can reduce the high-severity vulnerability backlog from 200 to 20 within one quarter
```

**Why This is Good:**
- ✅ **Security persona**: Security engineer (clear audience)
- ✅ **Automation + context**: Auto-prioritize using service data
- ✅ **Ambitious but achievable**: 90% reduction with timeline
- ✅ **Addresses pain**: Vulnerability backlog problem
- ✅ **Uses Port's strength**: Centralized context + ownership

**Port Solution**: Autonomous Security Management
**Effort**: M (Medium)
**Impact**: High
**Prerequisites**: Snyk/Dependabot integration, service catalog

---

### Example 5: Autonomous Ticket Resolution

**User Story:**
```
As a product manager
I want routine engineering tickets (dependency updates, config changes) automatically triaged and resolved
So that my engineering team can focus on feature development instead of operational toil
```

**Why This is Good:**
- ✅ **Non-technical persona**: PM (shows cross-functional value)
- ✅ **Specific ticket types**: Dependency updates, config changes (concrete)
- ✅ **Team benefit**: Engineers freed up for higher value work
- ✅ **Autonomous solution**: Tickets handled end-to-end
- ✅ **Business outcome**: More feature velocity

**Port Solution**: Autonomous Ticket Resolution
**Effort**: L (Large)
**Impact**: High
**Prerequisites**: GitHub/Jira integration, automation workflows

---

### Example 6: Service Catalog with Ownership

**User Story:**
```
As a new engineer in week 1
I want to search for any service and immediately see its owner, documentation, and dependencies
So that I can understand the system architecture and unblock myself without asking 10 people on Slack
```

**Why This is Good:**
- ✅ **Onboarding context**: "week 1" adds urgency
- ✅ **Specific need**: Find owner, docs, deps (common pain)
- ✅ **Social impact**: Reduces Slack noise (measurable)
- ✅ **Self-service**: Unblock without human dependencies
- ✅ **Foundation story**: Service catalog enables other features

**Port Solution**: Service Catalog (For Developers)
**Effort**: S (Small)
**Impact**: Medium
**Prerequisites**: GitHub integration, team structure

---

### Example 7: Production Readiness Scorecards

**User Story:**
```
As a platform engineering lead
I want automated production readiness checks that enforce our standards across 150 microservices
So that we maintain 95% compliance without manual quarterly audits that take 40 hours
```

**Why This is Good:**
- ✅ **Scale context**: "150 microservices" (enterprise problem)
- ✅ **Automation focus**: Replaces manual audits
- ✅ **Specific savings**: "40 hours quarterly" (ROI clear)
- ✅ **Standards enforcement**: Governance use case
- ✅ **Measurable goal**: 95% compliance target

**Port Solution**: Production Readiness Scorecards
**Effort**: M (Medium)
**Impact**: High
**Prerequisites**: Multiple integrations, defined standards

---

## Bad User Story Examples

### Bad Example 1: Too Vague

**User Story:**
```
As a developer
I want better visibility into our services
So that things are easier to find
```

**Why This is Bad:**
- ❌ **Generic persona**: "developer" is too broad
- ❌ **Vague capability**: "better visibility" - what specifically?
- ❌ **Unclear outcome**: "easier to find" - not measurable
- ❌ **No pain point**: Doesn't address a specific problem
- ❌ **Not actionable**: Can't build from this description

**How to Fix:**
- Specify WHO (frontend dev? SRE? new hire?)
- Define WHAT visibility (service owners? dependencies? health?)
- Quantify OUTCOME (time saved? reduced incidents?)

**Fixed Version:**
```
As a frontend developer debugging a production issue
I want to see which backend services my app depends on and their current health status
So that I can identify the root cause within 2 minutes instead of escalating to 3 different teams
```

---

### Bad Example 2: Too Technical (Implementation-Focused)

**User Story:**
```
As a platform engineer
I want to configure webhook integrations for GitHub and PagerDuty
So that data flows into Port
```

**Why This is Bad:**
- ❌ **Implementation detail**: Webhooks are "how", not "what"
- ❌ **No business value**: "data flows" isn't an outcome
- ❌ **Tool-focused**: About Port's internals, not user value
- ❌ **Missing the why**: Doesn't explain the real need

**How to Fix:**
- Focus on the capability enabled, not the technical implementation
- Describe the user benefit, not Port's plumbing
- Answer: "Why does data need to flow?"

**Fixed Version:**
```
As a platform engineer
I want real-time visibility into GitHub deployment statuses and PagerDuty incidents in one place
So that I can correlate failed deployments with incident spikes and reduce mean time to resolution by 30%
```

---

### Bad Example 3: Missing Outcome

**User Story:**
```
As a developer
I want a button to create new environments
So that I have access to environments
```

**Why This is Bad:**
- ❌ **No business value**: "have access" isn't an outcome
- ❌ **Feature-focused**: Describes UI ("button"), not value
- ❌ **Circular logic**: Want environments... to have environments
- ❌ **No pain addressed**: Why is lack of button a problem?

**How to Fix:**
- Explain the bottleneck or pain being solved
- Describe the time/effort savings
- Connect to business impact (velocity, autonomy, cost)

**Fixed Version:**
```
As a QA engineer
I want to self-service spin up isolated test environments for each feature branch
So that I can test 5 features in parallel instead of waiting for the shared staging environment to be available
```

---

### Bad Example 4: Too Ambitious (Not Achievable)

**User Story:**
```
As a CTO
I want Port to automatically fix all security vulnerabilities across our entire infrastructure
So that we have zero security incidents forever
```

**Why This is Bad:**
- ❌ **Unrealistic**: "fix all" and "zero incidents forever" not achievable
- ❌ **Too broad**: "entire infrastructure" is massive scope
- ❌ **Sets wrong expectations**: Overpromises what Port can do
- ❌ **No incremental value**: All-or-nothing approach

**How to Fix:**
- Focus on a specific, achievable improvement
- Set realistic targets (50% reduction, not 100%)
- Define scope boundaries
- Show incremental value

**Fixed Version:**
```
As a CTO
I want automated workflows that prioritize critical vulnerabilities and assign them to service owners with context
So that we reduce our high-severity vulnerability remediation time from 45 days to 15 days
```

---

### Bad Example 5: No Persona (Generic)

**User Story:**
```
As a user
I want a dashboard
So that I can see things
```

**Why This is Bad:**
- ❌ **No persona**: "user" could be anyone
- ❌ **Generic capability**: "dashboard" - what kind? For whom?
- ❌ **Vague outcome**: "see things" - what things? Why?
- ❌ **Zero specificity**: Can't design or build from this

**How to Fix:**
- Choose a specific persona (their role determines what they need)
- Define what data/metrics matter to that persona
- Explain the decision or action enabled by seeing this data

**Fixed Version:**
```
As an engineering manager with 3 teams
I want a dashboard showing each team's deployment frequency and change failure rate
So that I can identify which team needs support with CI/CD practices and improve our overall release reliability
```

---

## User Story Template

Use this template when crafting new user stories:

```markdown
**As a** [specific persona - include seniority/context]
**I want** [Port capability - what they can do, not how it's built]
**So that** [measurable outcome - time/cost saved, metric improved]

**Context:**
- Current pain point: [describe the specific problem]
- Frequency: [how often does this pain occur?]
- Impact: [who else is affected? business impact?]

**Success Criteria:**
- [ ] [Measurable improvement 1]
- [ ] [Measurable improvement 2]
- [ ] [Measurable improvement 3]

**Port Solution:** [Which of the 7 solutions + foundation use cases]
**Effort:** [S/M/L]
**Impact:** [High/Medium/Low]
**Prerequisites:** [What must exist first?]
```

---

## Quality Checklist

Before finalizing a user story, verify:

### Specificity
- [ ] Persona is specific with context (not "developer" but "frontend developer on Platform team")
- [ ] Capability is concrete (not "visibility" but "real-time DORA metrics dashboard")
- [ ] Outcome is quantified (includes numbers, time savings, or clear metrics)

### Value
- [ ] Addresses a real discovered pain point (from customer discovery)
- [ ] Business outcome is clear (not just features)
- [ ] Impact is measurable (before/after comparison possible)

### Achievability
- [ ] Can be built with Port's capabilities (check port-solutions.md)
- [ ] Effort estimate is realistic (S/M/L based on prerequisites)
- [ ] Prerequisites are identified and achievable

### Alignment
- [ ] Ties to one of Port's 7 key solutions or foundation use cases
- [ ] References relevant guide or pattern from ideas-bank
- [ ] KPI impact is clearly stated

---

## Impact/Effort Sizing Guidelines

### Small (S) - 1-2 weeks
- Single blueprint or simple integration
- Basic dashboard or page
- No complex automation
- Example: Service Catalog, Basic Scorecard

### Medium (M) - 2-4 weeks
- Multiple blueprints with relations
- Self-service actions with approvals
- Integration + automation workflows
- Example: DORA Dashboard, Environment Provisioning

### Large (L) - 1-2 months
- Complex multi-step workflows
- Autonomous agent integration
- Multiple teams and integrations
- Example: Autonomous Ticket Resolution, Full Incident Management

---

## Common Pitfalls to Avoid

1. **Feature Factory**: Writing stories about Port features instead of user outcomes
2. **Too Generic**: "Improve visibility" without specifics
3. **Implementation Details**: "Configure webhooks" instead of user value
4. **Missing Metrics**: No quantified improvement or success criteria
5. **Wrong Persona**: CTO requesting developer workflows (misaligned)
6. **Overpromising**: "Eliminate all incidents" (unrealistic)
7. **No Prerequisites**: Ignoring what needs to exist first
8. **Circular Logic**: "I want X so that I have X"

---

**Usage**: Reference this document when the PM Agent generates user stories. Use good examples as inspiration and bad examples as anti-patterns to avoid.
