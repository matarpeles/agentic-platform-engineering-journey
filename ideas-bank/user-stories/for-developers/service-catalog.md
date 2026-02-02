# Service Catalog & Ownership

## User Story

**As a** developer
**I want** to easily find any service, its owner, documentation, and status
**So that** I can quickly understand dependencies and reach the right people

## Context

In large organizations, developers struggle to:
- Find who owns a service
- Locate documentation
- Understand service dependencies
- Know the health/status of services they depend on

This leads to Slack noise, duplicate efforts, and slow incident response.

## Solution Pattern

Build a comprehensive service catalog in Port:

1. **Single Source of Truth**: All services registered with consistent metadata
2. **Ownership Clarity**: Every service has a team, on-call, and escalation path
3. **Live Status**: Integrated health checks and incident status
4. **Dependencies Visualized**: Clear map of what depends on what
5. **Self-Service Discovery**: Search, filter, and browse services

## Port Implementation

| Component | Configuration |
|-----------|---------------|
| Blueprint | `service` with relations to `team`, `environment` |
| Integration | GitHub/GitLab for service discovery |
| Page | Service catalog with search and filters |
| Scorecard | Service documentation completeness |

## Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Time to find owner | 15 min | 30 sec | 97% reduction |
| "Who owns this?" Slack msgs | 50/week | 5/week | 90% reduction |
| New dev onboarding | 2 weeks | 3 days | 79% reduction |

## Prerequisites

- Source control integration (GitHub/GitLab)
- Team structure defined
- Basic service inventory

## Effort Estimate

**Size**: S (Small)
**Timeline**: 1-2 weeks
**Resources**: 1 SE

## Related Guides

- Kappa: `guides/software-catalog/service-catalog-setup.md`
- Port Docs: `build-your-software-catalog/`

---

**Tags**: developer-experience, service-catalog, ownership, discovery
