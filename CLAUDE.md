# Agentic Platform Engineering Journey - Entry Point

This is Port's agentic pipeline for the Platform Engineering Journey. It helps SEs and TSMs guide customers from discovery to implementation using AI agents.

## Session Start Sequence

At the start of EVERY new conversation:

1. **Sync first** (interactive only): Run `git pull origin main` to get latest changes
   - **Skip if running via GitHub Actions** - the workflow handles git operations

2. **Greet**: "Platform Engineering Journey Agent ready"

3. **Load essential context**:
   - [meta/PROJECT-OVERVIEW.md](meta/PROJECT-OVERVIEW.md) - What this system does
   - [meta/START-PROTOCOL.md](meta/START-PROTOCOL.md) - How to operate

4. **Read working instructions**: [AGENTS.md](AGENTS.md)
   - How to work in this repo
   - Agent specs location
   - Session data structure

5. **Confirm readiness** and proceed

## Folder Structure

```
.
├── CLAUDE.md           # This file - entry point for Claude Code
├── AGENTS.md           # Working instructions for Claude Code
├── README.md           # Project overview with diagrams
├── meta/               # Repo behavior and configuration
│   ├── PROJECT-OVERVIEW.md
│   └── START-PROTOCOL.md
├── tasks/              # Implementation planning and work streams
│   ├── MVP-PLAN.md
│   └── [work stream files]
├── .claude/
│   ├── agents/         # Agent implementation specs (PM, Solution, Builder)
│   ├── skills/         # Reusable agent capabilities
│   └── [config files]
├── sessions/           # Session data and outputs
├── ideas-bank/         # Knowledge base that feeds agents
└── reference/          # External context and guides
```

## Available Integrations

- **Kappa MCP/API**: Port technical documentation and guides
- **Port MCP**: Discovery of existing environment (blueprints, integrations)
- **Pages MCP**: Dashboard and page creation

---

**Working Instructions**: [AGENTS.md](AGENTS.md)
**Repo Behavior**: [meta/](meta/)
