# Kubernetes Runtime Visibility

## User Story

**As a** Platform Engineer or Developer
**I want** to see the runtime status of my services in Kubernetes without using kubectl
**So that** I can quickly understand deployment health and troubleshoot issues

## Context

Kubernetes complexity creates visibility gaps:
- Developers lack kubectl access or expertise
- Runtime state disconnected from service catalog
- Deployment status unclear (is it running? healthy?)
- ArgoCD sync status not visible to service owners
- Troubleshooting requires platform team involvement

## Solution Pattern

Build Kubernetes visibility in Port:

1. **Runtime Status**: Pod status, replicas, resource usage
2. **ArgoCD Integration**: Sync status, last deployment time
3. **Health Indicators**: Readiness, liveness, restart counts
4. **Service Mapping**: Connect K8s workloads to services
5. **Self-Service Actions**: Restart, scale from Port

## Port Implementation

| Component | Configuration |
|-----------|---------------|
| Blueprint | `workload` with K8s properties |
| Integration | Kubernetes exporter, ArgoCD |
| Properties | Pod count, status, sync state, image |
| Actions | Restart pod, scale replicas, sync ArgoCD |
| Dashboard | Runtime health by service/environment |

## Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Time to check status | 10 min (kubectl) | 10 sec | 98% reduction |
| Platform team requests | 20/week | 5/week | 75% reduction |
| Deployment visibility | Platform only | Everyone | Democratized |
| Troubleshooting time | 30 min | 5 min | 83% reduction |

## Prerequisites

- Kubernetes cluster with exporter access
- ArgoCD for GitOps (optional)
- Service catalog with workload mapping

## Effort Estimate

**Size**: M (Medium)
**Timeline**: 2-3 weeks
**Resources**: 1 SE

## Related Guides

- Kappa: `guides/kubernetes/runtime-visibility.md`
- Port Docs: `build-your-software-catalog/sync-data-to-catalog/kubernetes/`

---

**Tags**: kubernetes-argocd, runtime, visibility, devops, platform
