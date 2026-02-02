# API Catalog & Marketplace

## User Story

**As a** Platform Engineer or API Developer
**I want** a centralized catalog of all APIs with ownership, documentation, and quality scores
**So that** teams can discover and reuse APIs instead of building duplicates

## Context

Organizations with growing API portfolios struggle with:
- No single source of truth for APIs
- Duplicate APIs built by different teams
- Tribal knowledge about API ownership and usage
- Inconsistent documentation and quality
- Slowed modernization due to unknown dependencies

## Solution Pattern

Build an API marketplace in Port:

1. **API Catalog**: All APIs registered with consistent metadata
2. **Ownership Clarity**: Every API has a team owner and contact
3. **Documentation**: Links to specs, usage guides, examples
4. **Quality Scorecards**: Rate APIs on docs, versioning, deprecation policy
5. **Self-Service Scaffolding**: Templates to create new APIs correctly

## Port Implementation

| Component | Configuration |
|-----------|---------------|
| Blueprint | `api` with relations to `service`, `team` |
| Properties | Version, status, docs URL, OpenAPI spec |
| Scorecard | API quality (docs, versioning, SLA defined) |
| Action | Scaffold new API from template |
| Page | API marketplace with search and filters |

## Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Time to find API | 2 hours | 5 min | 96% reduction |
| Duplicate APIs created | 15%/year | <5% | 67% reduction |
| API onboarding time | 2 weeks | 2 days | 86% reduction |
| Undocumented APIs | 40% | <10% | 75% reduction |

## Prerequisites

- API inventory or discovery mechanism
- Team structure defined
- API documentation standards

## Effort Estimate

**Size**: M (Medium)
**Timeline**: 2-3 weeks
**Resources**: 1 SE

## Related Guides

- Kappa: `guides/api-management/api-catalog.md`
- Port Docs: `build-your-software-catalog/`

---

**Tags**: api-management, catalog, marketplace, governance, reuse
