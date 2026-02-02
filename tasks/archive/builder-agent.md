# Stream D: Builder Agent

## Overview

Plan and execute the build in Port.

## Agent Definition

| Aspect | Details |
|--------|---------|
| **MCP Tools** | Kappa, Port builder tools, Custom APIs |
| **Skills** | Data model best practices, Self-service best practices, Interfaces best practices, AI agents best practices, Building implementation plans, Provisioning Port environments, Sharing credentials |
| **Context** | Good examples, Historical plans, Troubleshooting guides |

## Tasks

### D1: Update Agent Instructions
Update `.claude/agents/builder-agent.md`:
- Dual role: planning + execution
- Skills definitions
- MCP tools usage
- Context sources

### D2: Implementation Plan Schema
Define plan format:
```json
{
  "plan": {
    "phases": [
      {
        "name": "Foundation",
        "tasks": [
          {
            "type": "create_blueprint",
            "spec": {...}
          }
        ]
      }
    ]
  }
}
```

### D3: Port Builder Tools Documentation
Document available MCP tools:
- `mcp__port__create_blueprint`
- `mcp__port__create_entity`
- `mcp__port__create_scorecard`
- `mcp__port__create_action`
- Usage patterns and error handling

### D4: Environment Provisioning
Define provisioning approach:
- How to get/create Port org for demo
- User credential creation
- Cleanup/reset strategy

### D5: Troubleshooting Guide
Create `context/troubleshooting.md`:
- Common build errors and fixes
- Blueprint validation issues
- Relation dependency problems
- How to recover from failures

### D6: Credential Delivery
Define secure credential handling:
- Format for credentials.json
- How to surface in Lovable UI
- Security considerations

### D7: Branch Integration
Agent must:
- Read use cases from session branch
- Commit implementation-plan.json
- Commit build-log.json
- Commit credentials.json
- Update PR checklist
- Mark PR ready when done
