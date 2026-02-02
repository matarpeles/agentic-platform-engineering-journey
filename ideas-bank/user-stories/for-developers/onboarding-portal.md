# Developer Onboarding Portal

## User Story

**As a** new developer
**I want** a single place to access all onboarding resources, request access, and track my progress
**So that** I can become productive quickly without chasing down information

## Context

New developers face a fragmented onboarding experience:
- Multiple wikis and documentation sources
- Manual access requests to different teams
- No clear checklist of what to complete
- Tribal knowledge not documented

## Solution Pattern

Create a personalized onboarding portal in Port:

1. **Onboarding Checklist**: Tracked tasks visible to dev and manager
2. **Access Requests**: Self-service access to repos, tools, environments
3. **Team Context**: Automatic population of team info, services, on-call
4. **Resource Hub**: Curated links to docs, training, key contacts
5. **Progress Tracking**: Manager visibility into onboarding status

## Port Implementation

| Component | Configuration |
|-----------|---------------|
| Blueprint | `developer` with relations to `team`, onboarding status |
| Action | Self-service access requests with approval workflow |
| Page | Personalized onboarding dashboard |
| Automation | Create onboarding entity when new hire detected |

## Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Time to first commit | 10 days | 3 days | 70% reduction |
| Access request tickets | 8/new hire | 1/new hire | 88% reduction |
| Manager overhead | 5 hrs/hire | 1 hr/hire | 80% reduction |

## Prerequisites

- HR system integration (optional)
- Access management tools (Okta, etc.)
- Team structure in Port

## Effort Estimate

**Size**: M (Medium)
**Timeline**: 2-3 weeks
**Resources**: 1 SE + customer stakeholder

## Related Guides

- Kappa: `guides/developer-portal/onboarding-workflow.md`
- Port Docs: `create-self-service-experiences/`

---

**Tags**: developer-experience, onboarding, self-service, productivity
