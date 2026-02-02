# Personalized Developer Homepage

## User Story

**As a** developer
**I want** a personalized homepage showing my services, on-call status, PRs, and relevant alerts
**So that** I can start my day with full context without hunting through multiple tools

## Context

Developers context-switch between many tools daily:
- GitHub/GitLab for PRs
- PagerDuty for on-call
- Jira for tickets
- Slack for notifications
- Monitoring dashboards for alerts

This scattered experience wastes time and causes missed items.

## Solution Pattern

Build a personalized developer homepage in Port:

1. **My Services**: Services owned by the logged-in developer/team
2. **On-Call Status**: Current on-call schedule and active incidents
3. **Pending PRs**: Pull requests awaiting review or action
4. **My Tasks**: Jira issues assigned to me
5. **Relevant Alerts**: Alerts for services I own

## Port Implementation

| Component | Configuration |
|-----------|---------------|
| Page | Personalized homepage with dynamic widgets |
| Properties | Current user filter for owned services |
| Integration | GitHub PRs, PagerDuty on-call, Jira issues |
| Widget | My services, my PRs, my on-call, my alerts |

## Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Morning context gathering | 30 min | 5 min | 83% reduction |
| Tool switching per day | 5-8 tools | 1 portal | 80% reduction |
| Missed PRs/alerts | Common | Rare | Significant |

## Prerequisites

- Service ownership defined
- User/developer identity in Port
- PR and on-call integrations configured

## Effort Estimate

**Size**: S (Small)
**Timeline**: 1 week
**Resources**: 1 SE

## Related Guides

- Kappa: `guides/pages/personalized-homepage.md`
- Port Docs: `customize-pages-dashboards-and-plugins/`

---

**Tags**: for-developers, homepage, personalization, productivity
