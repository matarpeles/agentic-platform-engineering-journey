# MVP Plan - Agentic Customer Journey Pipeline

## Vision

User answers questions in Lovable → Agents run on a dedicated branch/PR → User receives credentials for a fully configured Port organization.

---

## Session Management (Branch-Based)

Each customer journey runs in its own session:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           SESSION LIFECYCLE                                   │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  1. NEW SESSION                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │  Lovable: "Create New Session"                                          │ │
│  │  → Creates branch: sessions/{company-name}-{timestamp}                  │ │
│  │  → Opens Draft PR with checklist template                               │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
│  2. PR CHECKLIST (tracks progress)                                           │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │  ## Session: Acme Corp                                                  │ │
│  │  - [ ] Discovery questions answered                                     │ │
│  │  - [ ] User stories generated (10-15)                                   │ │
│  │  - [ ] Stories selected (up to 3)                                       │ │
│  │  - [ ] Implementation plan created                                      │ │
│  │  - [ ] Port environment built                                           │ │
│  │  - [ ] Credentials delivered                                            │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
│  3. AGENTS RUN ON SESSION BRANCH                                              │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │  Each agent:                                                            │ │
│  │  - Runs via GitHub Action on session branch                            │ │
│  │  - Commits outputs to branch                                           │ │
│  │  - Updates PR checklist                                                │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
│  4. COMPLETION                                                                │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │  All checkboxes filled → Label: "solution-ready"                        │ │
│  │  → Automation: Slack notification for review                           │ │
│  │  → Port automation can orchestrate fixes if needed                     │ │
│  │  → Merge PR to archive the session                                     │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## The 3 Agents

### 1. PM Agent
**Purpose**: Craft user stories from discovery input

| Aspect | Details |
|--------|---------|
| **MCP Tools** | Port (discovery), Kappa (guides) |
| **Skills** | Craft user stories |
| **Context** | Port solutions, Port capabilities & limitations, good/bad story examples |

**Flow**: Discovery input → 10-15 ranked user stories

---

### 2. Solution Agent (formerly Planner)
**Purpose**: Translate desired outcomes into concrete use cases with expected ROI

| Aspect | Details |
|--------|---------|
| **MCP Tools** | Kappa |
| **Skills** | Data model best practices, Self-service best practices, Interfaces best practices, AI agents best practices, Translate user story → use case |
| **Context** | Good examples, Historical plans, Previous demo environments (saved in repo) |

**Flow**: Selected stories → Use cases with ROI hints → Decision to proceed

---

### 3. Builder Agent
**Purpose**: Plan and execute the build in Port

| Aspect | Details |
|--------|---------|
| **MCP Tools** | Port MCP (connected to NEW org), Kappa (via search_port_knowledge_sources) |
| **Skills** | Data model best practices, Self-service best practices, Building in Port |
| **Context** | Standard blueprint library, Sample data templates |

**Flow**: Use cases → Build Port environment → Deliver credentials

**Special**: Runs via dedicated `build-demo.yml` workflow that:
1. Triggers SSA to create new Port org (via service account)
2. Fetches `client_id`/`client_secret` from `workshop_organization` entity
3. Runs builder agent with new org credentials

---

## MVP Flow

```
┌────────────────────────────────────────────────────────────────────────────┐
│                              MVP FLOW                                       │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PHASE 1: SESSION SETUP                                                     │
│  Lovable creates branch + draft PR with checklist                          │
│                           │                                                 │
│                           ▼                                                 │
│  PHASE 2: DISCOVERY (PM Agent)                                              │
│  User answers questions → PM Agent generates 10-15 user stories            │
│  → Commits to branch, updates PR checklist                                 │
│                           │                                                 │
│                           ▼                                                 │
│  PHASE 3: SELECTION                                                         │
│  User selects up to 3 stories in Lovable UI                                │
│                           │                                                 │
│                           ▼                                                 │
│  PHASE 4: SOLUTION (Solution Agent)                                         │
│  Translates stories → concrete use cases with ROI                          │
│  → User decides whether to proceed                                         │
│  → Commits to branch, updates PR checklist                                 │
│                           │                                                 │
│                           ▼                                                 │
│  PHASE 5: BUILD (Builder Agent)                                             │
│  Creates implementation plan → Builds Port environment                     │
│  → Provisions credentials → Delivers to user                               │
│  → Commits to branch, updates PR checklist                                 │
│                           │                                                 │
│                           ▼                                                 │
│  PHASE 6: COMPLETION                                                        │
│  All checkboxes checked → "solution-ready" label                           │
│  → Slack notification → Review → Merge                                     │
│                                                                             │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Work Streams

| Stream | Focus | Can Start Now |
|--------|-------|---------------|
| A | Lovable UI + Session Management | Yes |
| B | PM Agent | Yes (needs Kappa) |
| C | Solution Agent | Yes (needs Kappa) |
| D | Builder Agent | Yes (needs Port MCP) |
| E | GitHub Actions + PR Automation | Yes |

See `tasks/` folder for detailed task breakdowns.

---

## Agent Communication

Agents communicate via files in the `outputs/{customer_name}/` directory:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AGENT DATA FLOW                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PM Agent                                                                    │
│  ────────                                                                    │
│  Input:  discovery.json (from Lovable UI)                                    │
│  Output: user-stories.json                                                   │
│                                                                              │
│                    ↓                                                         │
│                                                                              │
│  [User Selection in Lovable UI]                                              │
│  Output: selected-stories.json                                               │
│                                                                              │
│                    ↓                                                         │
│                                                                              │
│  Solution Agent                                                              │
│  ──────────────                                                              │
│  Input:  selected-stories.json                                               │
│  Output: use-cases.json                                                      │
│                                                                              │
│                    ↓                                                         │
│                                                                              │
│  Builder Agent (via build-demo.yml)                                          │
│  ─────────────                                                               │
│  Input:  use-cases.json + workshop_org_id                                    │
│  Output: build-log.json, credentials.json                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Key Artifacts

```
outputs/{customer_name}/
├── discovery.json          # User input from questionnaire
├── user-stories.json       # PM Agent output
├── selected-stories.json   # User selection
├── use-cases.json          # Solution Agent output
├── build-log.json          # Builder Agent execution log
└── credentials.json        # Final output with login details
```

---

## PR Template

```markdown
## Session: {Company Name}

**Created**: {timestamp}
**Branch**: sessions/{company}-{timestamp}

### Progress

- [ ] Discovery questions answered
- [ ] User stories generated
- [ ] Stories selected (up to 3)
- [ ] Use cases defined with ROI
- [ ] Implementation plan created
- [ ] Port environment built
- [ ] Credentials delivered

### Outputs

- User Stories: [link to file]
- Use Cases: [link to file]
- Implementation Plan: [link to file]
- Port Environment: [URL]

### Notes

{Agent logs and notes appear here}
```

---

*Last Updated*: 2025-01-11
