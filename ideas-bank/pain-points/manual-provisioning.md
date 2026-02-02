# Pain Point: Manual Provisioning & Ticket Queues

## Description

Developers wait in ticket queues for resources that could be self-served, slowing down development and creating bottlenecks on platform teams.

## Symptoms

- Long wait times for environment provisioning
- Platform team overwhelmed with repetitive requests
- Developers blocked waiting for access/resources
- Shadow IT as developers work around slow processes
- Inconsistent configurations across environments

## Root Causes

1. **No Self-Service**: Developers must request everything through tickets
2. **Fear of Chaos**: Platform team worried about ungoverned access
3. **Manual Processes**: Even simple requests require human intervention
4. **No Templates**: Each request handled as unique
5. **Audit Concerns**: Lack of visibility into who created what

## Discovery Signals

Look for these in customer environment:
- No self-service actions in Port
- High volume of Jira tickets for provisioning
- Platform team capacity complaints
- Developers mentioning "waiting for" in standups

## Quantification Questions

Ask the customer:
- How many provisioning requests per week?
- What is the average wait time for common requests?
- How much platform team time goes to repetitive requests?
- What resources do developers request most often?

## Related User Stories

- Self-service environment creation
- Automated access requests
- Template-based provisioning
- Day 2 operations automation

## Potential Impact

| Metric | Typical Improvement |
|--------|---------------------|
| Provisioning time | 90-99% reduction (days → minutes) |
| Platform team tickets | 60-80% reduction |
| Developer wait time | 80-95% reduction |
| Configuration consistency | Near 100% |

---

**Tags**: self-service, provisioning, platform-team, developer-experience
