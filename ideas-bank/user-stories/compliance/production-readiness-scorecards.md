# Production Readiness Scorecards

## User Story

**As a** member of the governance/platform team
**I want** automated scorecards tracking production-readiness criteria per service
**So that** we can enforce standards without manual audits and drive improvement initiatives

## Context

Organizations lack visibility into service compliance:
- Manual audits are time-consuming and infrequent
- No single view of which services meet standards
- Hard to drive org-wide improvement initiatives
- Production incidents caused by missing basic requirements

## Solution Pattern

Build production readiness scorecards in Port:

1. **Define Standards**: Documentation, testing, monitoring, ownership
2. **Auto-Calculate Scores**: Rules evaluate service properties automatically
3. **Surface Non-Compliant**: Dashboard showing services needing attention
4. **Track Trends**: Measure compliance improvement over time
5. **Drive Initiatives**: Create actions to fix common gaps

## Port Implementation

| Component | Configuration |
|-----------|---------------|
| Scorecard | Production readiness with weighted rules |
| Rules | Has docs, has tests, has owner, has runbook |
| Dashboard | Compliance overview by team/service |
| Automation | Slack notifications on compliance drops |

## Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Manual audit time | 40 hrs/quarter | 2 hrs | 95% reduction |
| Compliance visibility | Quarterly | Real-time | Continuous |
| Non-compliant services | Unknown | Tracked | 100% visibility |
| Time to fix gaps | Weeks | Days | 70% reduction |

## Prerequisites

- Service catalog with properties to evaluate
- Defined standards/rules
- Source control integration for property data

## Effort Estimate

**Size**: M (Medium)
**Timeline**: 2 weeks
**Resources**: 1 SE

## Related Guides

- Kappa: `guides/scorecards/production-readiness.md`
- Port Docs: `promote-scorecards/`

---

**Tags**: compliance, scorecards, governance, standards, production-readiness
