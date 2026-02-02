# Stream A: Lovable UI + Session Management

## Overview

Build the dashboard and implement branch-based session management.

## Tasks

### A1: Session Creation
- "New Session" button creates branch `sessions/{company}-{timestamp}`
- Opens draft PR with checklist template
- Stores session ID for subsequent agent calls

### A2: Discovery Questionnaire
- Multi-step form: company name, tech stack, pain points, goals
- Tech stack multi-select (K8s, GitHub, PagerDuty, etc.)
- Pain points options + free text
- Submit triggers PM Agent on session branch

### A3: User Story Display
- Display 10-15 stories from PM Agent
- Show title, story, impact, effort
- Multi-select up to 3 stories

### A4: Solution Review
- Display use cases from Solution Agent
- Show ROI hints for each
- "Proceed to Build" or "Revise" options

### A5: Credentials Display
- Show Port URL, username, password
- Copy buttons, show/hide password
- List of implemented features

### A6: Session Selector
- List existing sessions (open PRs)
- Resume session from any phase
- Show progress (which checkboxes done)

### A7: GitHub Integration
- Trigger workflows via `repository_dispatch`
- Poll for completion or use webhook callback
- Read outputs from session branch

## API Contracts

**Create Session**:
```
POST /repos/{owner}/{repo}/git/refs
→ Creates branch

POST /repos/{owner}/{repo}/pulls
→ Creates draft PR with template
```

**Trigger Agent**:
```json
{
  "event_type": "run-agent",
  "client_payload": {
    "agent": "pm|solution|builder",
    "session_branch": "sessions/acme-20250111",
    "context": {...}
  }
}
```
