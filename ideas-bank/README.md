# Ideas Bank

This folder contains the knowledge base that feeds all agents. Content here is anonymized, pattern-based, and designed to inspire agent outputs.

## Structure

```
ideas-bank/
├── user-stories/          # Example user stories by domain
│   ├── incident-management/
│   ├── developer-experience/
│   └── security/
├── pain-points/           # Common customer challenges
└── solutions/             # Solution patterns and architectures
```

## How Agents Use This

| Agent | Uses |
|-------|------|
| PM Agent | User stories as templates, pain points for matching |
| Solution Agent | Solutions for implementation patterns |
| Builder Agent | Solutions for component patterns |

## Contributing

When you discover new patterns during customer engagements:

1. **Anonymize**: Remove customer-specific details
2. **Generalize**: Extract the reusable pattern
3. **Template**: Follow the existing file structure
4. **Tag**: Add relevant tags for discovery

### User Story Template

```markdown
# [Story Title]

## User Story
**As a** [role]
**I want** [action]
**So that** [outcome]

## Context
[Why this matters]

## Solution Pattern
[How to implement]

## Port Implementation
[Specific components]

## Impact
[Metrics and improvements]

## Prerequisites
[What's needed first]

## Effort Estimate
[S/M/L and timeline]

## Related Guides
[Kappa and docs references]

---
**Tags**: [comma-separated tags]
```

### Pain Point Template

```markdown
# Pain Point: [Name]

## Description
[What the pain is]

## Symptoms
[Observable indicators]

## Root Causes
[Why it happens]

## Discovery Signals
[What to look for in Port]

## Quantification Questions
[Questions to ask customer]

## Related User Stories
[Links to solutions]

## Potential Impact
[Typical improvements]

---
**Tags**: [comma-separated tags]
```

## Maintenance

- Review quarterly for relevance
- Update metrics based on new customer data
- Add new patterns as they emerge
- Remove outdated content
