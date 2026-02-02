# Self-Service Dev Environments

## User Story

**As a** developer
**I want** to spin up ephemeral development/preview environments on demand
**So that** I can test my changes in isolation without waiting for shared environments

## Context

Development teams face environment bottlenecks:
- Shared environments cause conflicts and queuing
- Environment provisioning requires tickets and waiting
- Stale environments with outdated configurations
- No automatic cleanup, leading to resource waste
- QA blocked waiting for test environments

## Solution Pattern

Build self-service ephemeral environments in Port:

1. **On-Demand Creation**: Developers create environments with one click
2. **From Templates**: Standardized configs ensure consistency
3. **TTL Cleanup**: Automatic deletion after expiry
4. **PR Integration**: Auto-create preview environments on PR
5. **Cost Visibility**: Show environment cost to encourage cleanup

## Port Implementation

| Component | Configuration |
|-----------|---------------|
| Blueprint | `environment` with TTL, owner, status |
| Action | Create dev environment (triggers IaC) |
| Backend | Terraform/Crossplane for provisioning |
| Automation | Auto-delete after TTL expires |
| Dashboard | Active environments with cost/age |

## Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Environment wait time | 2-5 days | 15 min | 97% reduction |
| Environment conflicts | Weekly | None | Eliminated |
| Orphaned environments | Many | Zero | Eliminated |
| Developer productivity | Blocked often | Unblocked | Significant |

## Prerequisites

- Infrastructure as Code setup (Terraform, Crossplane)
- Cloud provider integration
- Environment templates defined

## Effort Estimate

**Size**: M (Medium)
**Timeline**: 2-3 weeks
**Resources**: 1 SE + DevOps support

## Related Guides

- Kappa: `guides/self-service/ephemeral-environments.md`
- Port Docs: `create-self-service-experiences/`

---

**Tags**: ephemeral-environments, self-service, developer-productivity, infrastructure
