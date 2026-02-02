# Solution: Self-Service Portal

## Overview

A self-service portal empowers developers to provision resources, request access, and perform day-2 operations without waiting in ticket queues.

## What It Provides

1. **Resource Provisioning**: Create environments, databases, infrastructure on-demand
2. **Access Management**: Request and grant access with approval workflows
3. **Day-2 Operations**: Restart services, scale resources, trigger deployments
4. **Scaffolding**: Generate new services from templates
5. **Information Access**: Query system status, find documentation

## Port Implementation

### Key Components
| Component | Purpose |
|-----------|---------|
| Self-Service Actions | Define available operations with forms |
| Approval Workflows | Human-in-the-loop for sensitive actions |
| Automations | Execute backend logic (Terraform, scripts) |
| Audit Logs | Track who did what and when |

### Common Actions
- Create new service from template
- Provision development environment
- Request production access
- Scale service replicas
- Trigger deployment to staging

## Governance Model

| Action Type | Approval Required |
|-------------|-------------------|
| Read-only | None |
| Dev resources | Auto-approve |
| Staging access | Team lead |
| Production changes | Manager + Security |
| Infrastructure creation | Platform team |

## Integration Pattern

```
Developer Request → Port Action → Approval (if needed) → Backend Execution → Entity Update
```

Backend options:
- GitHub Actions
- n8n workflows
- Custom webhooks
- Terraform/Pulumi

## Success Metrics

| Metric | Target |
|--------|--------|
| Self-service adoption | 70% of eligible actions |
| Ticket reduction | 60-80% fewer platform tickets |
| Provisioning time | <5 minutes (was days) |
| Developer satisfaction | NPS improvement |

---

**Tags**: self-service, developer-experience, platform-engineering
