# Success Metrics Reference

> Guide for selecting measurable, collectible KPIs for user stories

## Core Principle

**Metrics must measure business/engineering outcomes, not tool adoption.**

Ask: "Can we actually collect this number from existing tools?" If not, don't use it.

## Metric Categories

### Velocity (How fast do we ship?)

| Metric | What it measures | Data source |
|--------|------------------|-------------|
| Deployment frequency | Deploys per day/week/month | CI/CD (GitHub Actions, Jenkins, ArgoCD) |
| Lead time for changes | Commit → production time | Git + CI/CD |
| PR cycle time | PR open → merge time | GitHub/GitLab |
| Time to provision environment | Request → ready time | IaC logs, ticketing system |
| Time to first commit (new hire) | Onboarding start → first merged PR | Git + HR system |

### Quality (How good is what we ship?)

| Metric | What it measures | Data source |
|--------|------------------|-------------|
| Change failure rate | % of deploys causing incidents | CI/CD + incident management |
| Rollback frequency | Rollbacks per week/month | CI/CD, Kubernetes |
| Failed builds caught in CI | Build failures before production | CI/CD |
| Test pass rate | % of test suites passing | CI/CD |
| Pre-production defect catch rate | Issues found before prod vs after | CI/CD + incident management |

### Reliability (How stable are we?)

| Metric | What it measures | Data source |
|--------|------------------|-------------|
| MTTR (Mean Time to Resolve) | Incident open → resolved | PagerDuty, Opsgenie |
| MTTA (Mean Time to Acknowledge) | Alert fired → acknowledged | PagerDuty, Opsgenie |
| Incident frequency | Incidents per week by severity | PagerDuty, Opsgenie |
| On-call pages per engineer | Pages per person per rotation | PagerDuty, Opsgenie |
| Service availability | Uptime % | Datadog, Prometheus |
| P1/P2 incidents per month | Critical incident count | Incident management |

### Security (How secure are we?)

| Metric | What it measures | Data source |
|--------|------------------|-------------|
| Critical vulnerability MTTR | Time to fix critical CVEs | Snyk, Wiz, Dependabot |
| High vulnerability MTTR | Time to fix high severity | Snyk, Wiz, Dependabot |
| Open critical vulnerabilities | Count of unresolved criticals | Security scanners |
| % services with security scans | Coverage of scanning | Security scanners |
| Days since last critical vuln | Time exposure metric | Security scanners |

### Efficiency (How much toil do we have?)

| Metric | What it measures | Data source |
|--------|------------------|-------------|
| Platform ticket volume | Requests to platform team/week | Jira, ServiceNow |
| Ticket fulfillment time | Request → completed | Jira, ServiceNow |
| Manual vs automated ratio | % of tasks automated | Workflow logs |
| Environment wait time | Request → available | IaC, ticketing |
| Self-service adoption rate | Automated requests / total requests | Workflow logs |

### Ownership & Standards (Do we know who owns what?)

| Metric | What it measures | Data source |
|--------|------------------|-------------|
| % services with owners | Services with assigned team | Service catalog |
| % services with runbooks | Documentation coverage | Service catalog + docs |
| % services meeting prod standards | Compliance with defined rules | CI checks, scorecards |
| Orphaned services count | Services with no owner | Service catalog |
| Time to find service owner | Discovery time during incidents | Measured manually or via incident notes |

---

## Good vs Bad Metrics

### Good Metrics (Use These)

| Pain Point | Good Metric |
|------------|-------------|
| "Deploys are scary" | Change failure rate: 15% → 5% |
| "Deploys are scary" | Rollback time: 30 min → 5 min |
| "Nobody knows who owns what" | % services with owners: 40% → 95% |
| "Incidents take too long" | MTTR: 60 min → 20 min |
| "Vulns never get fixed" | Critical vuln MTTR: 45 days → 7 days |
| "Platform team is bottleneck" | Ticket volume: 200/week → 50/week |
| "New devs take forever to onboard" | Time to first commit: 30 days → 7 days |
| "We ship too slowly" | Deployment frequency: 2/week → 2/day |
| "PRs sit forever" | PR cycle time: 5 days → 1 day |

### Bad Metrics (Never Use These)

| Bad Metric | Why It's Bad | Use Instead |
|------------|--------------|-------------|
| Developer confidence: Low → High | Subjective, unmeasurable | Change failure rate, rollback frequency |
| Reduced Slack noise | Can't track systematically | Ticket volume, MTTR |
| Better security posture | Vague | Critical vuln count, vuln MTTR |
| Improved visibility | Not quantifiable | % services cataloged, time to find owner |
| Higher satisfaction | Survey-dependent | Concrete efficiency metrics |
| Fewer meetings | Hard to attribute | Ticket volume, self-service rate |
| More automation | Too vague | Manual vs automated ratio |
| Faster code reviews | Vague | PR cycle time (specific number) |

---

## Format for User Stories

When writing KPIs in user stories, use this structured JSON format:

```json
{
  "metric": "MTTR",
  "direction": "down",
  "magnitude": "high",
  "target": "67%",
  "description": "Reduce incident resolution from 60 min to 20 min"
}
```

| Field | Values | Description |
|-------|--------|-------------|
| `metric` | string | Short name (e.g., "MTTR", "Deployment Frequency", "Change Failure Rate") |
| `direction` | `up` / `down` / `neutral` | Whether improvement means increase or decrease |
| `magnitude` | `high` / `medium` / `low` | Expected impact size |
| `target` | string (optional) | Percentage reduction/increase (e.g., "67%", "50%") |
| `description` | string | Human-readable "Reduce X from Y to Z" or "Increase X from Y to Z" |

**Examples:**
```json
[
  {
    "metric": "MTTR",
    "direction": "down",
    "magnitude": "high",
    "target": "67%",
    "description": "Reduce incident resolution from 60 min to 20 min"
  },
  {
    "metric": "Change Failure Rate",
    "direction": "down",
    "magnitude": "medium",
    "target": "67%",
    "description": "Reduce failed deployments from 15% to 5%"
  },
  {
    "metric": "Service Ownership",
    "direction": "up",
    "magnitude": "high",
    "target": "138%",
    "description": "Increase services with assigned owners from 40% to 95%"
  },
  {
    "metric": "Deployment Frequency",
    "direction": "up",
    "magnitude": "high",
    "target": "600%",
    "description": "Increase deploys from 2/week to 2/day"
  }
]
```

---

## Mapping Pain Points to Metrics

| If they say... | Look at these metrics |
|----------------|----------------------|
| "Deploys are risky/scary" | Change failure rate, rollback frequency, rollback time |
| "We ship too slowly" | Deployment frequency, lead time, PR cycle time |
| "Incidents take forever" | MTTR, MTTA, on-call pages |
| "Nobody knows who owns X" | % with owners, time to find owner, orphaned services |
| "Security is ignored" | Vuln MTTR, open critical count, scan coverage |
| "Platform team is swamped" | Ticket volume, fulfillment time, self-service rate |
| "Onboarding takes too long" | Time to first commit, time to provision env |
| "No standards" | % meeting prod standards, services with runbooks |
| "Can't prove ROI" | DORA metrics (all four), ticket reduction, MTTR |
