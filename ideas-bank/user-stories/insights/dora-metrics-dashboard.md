# DORA Metrics Dashboard

## User Story

**As a** Engineering Leader
**I want** to track DORA metrics (deployment frequency, lead time, MTTR, change failure rate) across teams
**So that** I can identify bottlenecks and measure engineering performance improvements

## Context

Organizations struggle to measure engineering effectiveness:
- No standardized metrics across teams
- Data scattered across CI/CD, monitoring, and incident tools
- Manual effort to compile performance reports
- Difficulty identifying trends and bottlenecks

## Solution Pattern

Build a DORA metrics dashboard in Port:

1. **Deployment Frequency**: How often teams deploy to production
2. **Lead Time for Changes**: Time from commit to production
3. **Mean Time to Recovery**: How quickly incidents are resolved
4. **Change Failure Rate**: Percentage of deployments causing incidents

## Port Implementation

| Component | Configuration |
|-----------|---------------|
| Blueprint | `deployment` with timestamp properties |
| Integration | CI/CD (GitHub Actions, Jenkins), PagerDuty |
| Dashboard | DORA metrics with team/service filters |
| Automation | Calculate metrics on deployment events |

## Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Time to compile metrics | 8 hours/month | Real-time | 100% reduction |
| Visibility into performance | Quarterly | Daily | Continuous |
| Bottleneck identification | Reactive | Proactive | Significant |

## Prerequisites

- CI/CD integration configured
- Deployment events tracked in Port
- Incident management integration

## Effort Estimate

**Size**: M (Medium)
**Timeline**: 2-3 weeks
**Resources**: 1 SE

## Related Guides

- Kappa: `guides/engineering-metrics/dora-setup.md`
- Port Docs: `guides-and-tutorials/create-and-track-dora-metrics/`

---

**Tags**: insights, dora, metrics, engineering-performance, leadership
