# Agentic Platform Engineering Journey

An AI-powered pipeline that guides Port customers from discovery to implementation using 3 specialized agents.

## What This Does

This system automates the platform engineering journey for Port:
1. **Discovers** customer pain points and existing environment
2. **Surfaces** 10-15 relevant user story ideas from Port guides
3. **Designs** use cases with persona flows and Port components
4. **Builds** the live demo environment in Port

## System Architecture

```mermaid
flowchart TB
    subgraph UI["Lovable App"]
        INPUT[/"SE inputs credentials"/]
        SELECT[/"Select 3 user stories"/]
        APPROVE[/"Approve solution design"/]
    end

    subgraph AGENTS["AI Agents (Claude Code)"]
        PM["PM Agent<br/>Discovery & Ideation"]
        SOLUTION["Solution Agent<br/>Use Cases & Components"]
        BUILDER["Builder Agent<br/>Port Demo"]
    end

    subgraph INPUTS["Data Sources"]
        KAPPA["Kappa<br/>Port Guides"]
        PORT_READ["Port MCP<br/>Environment Discovery"]
        IDEAS["Ideas Bank<br/>Examples & Patterns"]
    end

    subgraph OUTPUTS["Outputs"]
        SESSIONS["Sessions<br/>JSON & MD outputs"]
        PORT_DEMO["Port<br/>Live Demo"]
    end

    INPUT --> PM
    PM --> KAPPA
    PM --> PORT_READ
    PM --> IDEAS
    PM --> SELECT
    SELECT --> SOLUTION
    SOLUTION --> APPROVE
    APPROVE --> BUILDER

    SOLUTION --> SESSIONS
    BUILDER --> PORT_DEMO
```

## The 3 Agents

| Agent | Role | Output |
|-------|------|--------|
| **PM Agent** | Discovery + ideation - finds opportunities, writes user stories | 10-15 user story ideas |
| **Solution Agent** | Translates stories into use cases with persona flows and components | Implementation plan |
| **Builder Agent** | Builds live demo in Port | Port environment |

See [AGENTS.md](AGENTS.md) for detailed specifications.

> **Future Agents**: ROI Agent and Reviewer Agent specs are in [tasks/improvements/](tasks/improvements/) for later implementation.

## Folder Structure

```
.
├── CLAUDE.md                 # Entry point for Claude Code
├── AGENTS.md                 # Application agent specifications
├── README.md                 # This file
├── meta/                     # Repo behavior and configuration
│   ├── PROJECT-OVERVIEW.md   # What this system does
│   └── START-PROTOCOL.md     # How to operate
├── tasks/                    # Implementation planning
│   ├── MVP-PLAN.md           # MVP roadmap and session management
│   └── [work stream files]
├── .claude/
│   ├── agents/               # Detailed agent instructions
│   ├── skills/               # Reusable agent capabilities
│   └── [config files]
├── ideas-bank/               # Knowledge base that feeds agents
└── reference/                # External context and guides
```

## Data Flow

```mermaid
flowchart LR
    subgraph INPUTS["Inputs"]
        K["Kappa API<br/><small>Port technical guides</small>"]
        P["Port MCP<br/><small>Environment discovery</small>"]
        I["Ideas Bank<br/><small>Patterns & examples</small>"]
    end

    subgraph AGENTS["Agents"]
        A["3 AI Agents"]
    end

    subgraph OUTPUTS["Outputs"]
        S["Sessions<br/><small>JSON & MD outputs</small>"]
        PD["Port Demo<br/><small>Live environment</small>"]
    end

    K --> A
    P --> A
    I --> A
    A --> S
    A --> PD
```

## Quick Start

### Prerequisites

- Claude Code CLI installed
- Port API credentials
- Kappa API access
- Google Workspace credentials

### Running the PM Agent

```bash
# Clone the repo
git clone https://github.com/port-experimental/agentic-platform-engineering-journey.git
cd agentic-platform-engineering-journey

# Run with Claude Code
claude "Run PM Agent for customer Acme Corp in existing_customer mode"
```

### Running via GitHub Actions

```bash
curl -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d '{"event_type": "run-agent", "client_payload": {"agent": "pm-agent", "company": "Acme Corp"}}'
```

## Key Design Decisions

### Session Management

Each customer journey runs on its own branch:
- Branch: `sessions/{company-name}-{timestamp}`
- Draft PR tracks progress via checklist
- Completion: PR merged to archive session

See [tasks/MVP-PLAN.md](tasks/MVP-PLAN.md) for details.

---

**Maintained by**: Port Product Team
