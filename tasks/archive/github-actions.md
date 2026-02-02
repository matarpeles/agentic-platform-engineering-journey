# Stream E: GitHub Actions + PR Automation

## Overview

Workflows for running agents and PR lifecycle automation.

## Tasks

### E1: Session Branch Workflow
Update `run-agent.yml` to:
- Accept `session_branch` parameter
- Checkout session branch
- Commit outputs to session branch
- Support all 3 agents (pm, solution, builder)

### E2: PR Checklist Update Action
Create workflow or action that:
- Parses PR description for checkboxes
- Updates checkbox based on agent completion
- Runs after each agent completes

### E3: Completion Detection Workflow
Create `.github/workflows/session-complete.yml`:
- Triggers on PR description edit
- Checks if all checkboxes are checked
- Adds `solution-ready` label when complete
- Sends Slack notification

### E4: PR Template
Create `.github/PULL_REQUEST_TEMPLATE/session.md`:
```markdown
## Session: {Company Name}

**Created**: {timestamp}

### Progress
- [ ] Discovery questions answered
- [ ] User stories generated
- [ ] Stories selected (up to 3)
- [ ] Use cases defined with ROI
- [ ] Implementation plan created
- [ ] Port environment built
- [ ] Credentials delivered

### Outputs
- User Stories: [pending]
- Use Cases: [pending]
- Implementation Plan: [pending]
- Port Environment: [pending]
```

### E5: Secrets Configuration
Document and configure:
- `ANTHROPIC_API_KEY`
- `REPO_TOKEN_GITHUB`
- `PORT_CLIENT_ID`
- `PORT_CLIENT_SECRET`
- `SLACK_WEBHOOK_URL`

### E6: Agent Output Commits
Each agent workflow must:
```yaml
- name: Commit outputs
  run: |
    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"
    git add sessions/
    git commit -m "Agent output: {agent} for {company}"
    git push
```

### E7: PR Update Action
After commit, update PR description:
```yaml
- name: Update PR checklist
  uses: actions/github-script@v7
  with:
    script: |
      // Get PR, update checkbox in body, save
```
