# Project Overview

The Agentic Platform Engineering Journey is an AI-powered pipeline that helps Port SEs and TSMs guide customers from discovery to implementation.

## What This System Does

1. **Discovers** customer pain points and existing environment
2. **Surfaces** 10-15 relevant user story ideas from Port guides
3. **Designs** use cases with persona flows and Port components
4. **Builds** the live demo environment in Port

## Target Users

- **Primary**: Port SEs and TSMs working with customers
- **Secondary**: Partners implementing Port for their clients

## The Flow

```
SE Input (credentials) → PM Agent (discovery) → Select Stories → Solution Agent → Builder
```

## Folder Structure

| Folder | Purpose |
|--------|---------|
| `CLAUDE.md` | Entry point for Claude Code sessions |
| `AGENTS.md` | Application agent specifications |
| `meta/` | **This folder** - repo behavior and configuration |
| `tasks/` | Implementation planning and work streams |
| `.claude/agents/` | Detailed agent instructions |
| `.claude/skills/` | Reusable agent capabilities |
| `ideas-bank/` | Knowledge base that feeds agents |
| `reference/` | External context and guides |

## Available Integrations

| Integration | Purpose |
|-------------|---------|
| **Kappa MCP/API** | Port technical documentation and guides |
| **Port MCP** | Discovery of existing environment |
| **Google Workspace** | Output generation (Docs, Sheets) |

## How to Run Agents

### Via GitHub Actions

Agents are triggered via GitHub Actions `repository_dispatch`:

```bash
curl -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d '{"event_type": "run-agent", "client_payload": {"agent": "pm-agent", "company": "Acme Corp"}}'
```

### Via Claude Code Directly

```bash
cd /path/to/agentic-customer-journey
claude "Run PM Agent for Acme Corp, existing customer mode"
```

## Session Management

Each customer journey runs on its own branch:
- Branch: `sessions/{company-name}-{timestamp}`
- Draft PR tracks progress via checklist
- Agents commit outputs to the session branch
- Completion: PR merged to archive the session

See [tasks/MVP-PLAN.md](../tasks/MVP-PLAN.md) for the full session lifecycle.

---

**Last Updated**: January 2026
