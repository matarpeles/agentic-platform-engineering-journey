# Pain Point: Lack of Service Ownership Clarity

## Description

Developers and teams don't know who owns what services, leading to delays in communication, incident response, and decision-making.

## Symptoms

- "Who owns this?" questions in Slack constantly
- Incidents escalated to wrong teams
- Orphaned services with no clear maintainer
- Duplicate efforts when teams don't know what exists
- New developers take weeks to understand the landscape

## Root Causes

1. **No Central Registry**: Service information scattered across repos, wikis, spreadsheets
2. **Stale Data**: Whatever registry exists is outdated
3. **Unclear Definitions**: "Owner" means different things to different people
4. **Team Changes**: Ownership not updated when people move
5. **No Enforcement**: No process to ensure ownership is maintained

## Discovery Signals

Look for these in customer environment:
- No service blueprint or very sparse data
- Missing `owner` or `team` properties on services
- Multiple sources of "truth" for service info
- High volume of discovery-related Slack messages

## Quantification Questions

Ask the customer:
- How long does it take to find a service owner?
- How many "who owns this?" questions per week?
- What percentage of services have clear ownership defined?
- How much time do new developers spend understanding the landscape?

## Related User Stories

- [Service Catalog](../user-stories/developer-experience/service-catalog.md)
- [Developer Onboarding](../user-stories/developer-experience/onboarding-portal.md)
- Team structure visualization

## Potential Impact

| Metric | Typical Improvement |
|--------|---------------------|
| Time to find owner | 90-97% reduction |
| Discovery Slack noise | 80-90% reduction |
| New dev onboarding | 50-70% faster |
| Incident routing accuracy | 40-60% improvement |

---

**Tags**: ownership, service-catalog, developer-experience
