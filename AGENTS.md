# AGENTS.md - Claude Code Instructions

Instructions for Claude Code when working in this repository.

## Context Loading

When starting work, load these files:

| File | Purpose |
|------|---------|
| [README.md](README.md) | Pipeline overview and architecture |
| [tasks/](tasks/) | Current work streams and improvements |
| [.claude/agents/](.claude/agents/) | Agent implementation specs |

## The Pipeline Agents

| Agent | Spec File | Purpose |
|-------|-----------|---------|
| PM Agent | [.claude/agents/pm-agent.md](.claude/agents/pm-agent.md) | Discovery + user story generation |
| Solution Agent | [.claude/agents/solution-agent.md](.claude/agents/solution-agent.md) | Use case design (static/demo) |
| Solution Agent v2 | [.claude/agents/solution-agent-v2.md](.claude/agents/solution-agent-v2.md) | Use case design (dynamic, uses Port knowledge base) |
| Builder Agent | [.claude/agents/builder-agent.md](.claude/agents/builder-agent.md) | Build Port environment |

Future agents (ROI, Reviewer) are in [tasks/improvements/](tasks/improvements/).

## Skills

| Skill | Location | Purpose |
|-------|----------|---------|
| craft-user-stories | [.claude/skills/craft-user-stories/](.claude/skills/craft-user-stories/) | User story generation with quality standards |
| skill-creator | [.claude/skills/skill-creator/](.claude/skills/skill-creator/) | Create and validate new skills |

## Working on This Repo

### Agent Development

When modifying an agent:
1. Read the agent spec in `.claude/agents/`
2. Check `tasks/` for related work items
3. Test changes against a session in `sessions/`

### Session Data

Sessions live in `sessions/{session_id}/`:
- `discovery.json` - Input from user
- `user-stories.json` - PM Agent output
- `selected-stories.json` - User selection
- `use-cases.json` - Solution Agent output
- `build-report.md` - Builder Agent output

### Writing Standards

Follow `.claude/skills/craft-user-stories/references/writing-guidelines.md`:
- Be specific and actionable
- Avoid vague language
- Use active voice
- No promotional fluff

### Key Files to Know

| File | What It Does |
|------|--------------|
| `.github/workflows/run-agent.yml` | GitHub Action that triggers agents |
| `.github/PULL_REQUEST_TEMPLATE/session.md` | PR template for sessions |
| `ideas-bank/` | Knowledge base for agents |

## Folder Structure

```
.claude/
├── agents/                 # Agent specifications
│   ├── pm-agent.md
│   ├── solution-agent.md   # Static/demo version
│   ├── solution-agent-v2.md # Dynamic version
│   └── builder-agent.md
├── skills/                 # Reusable skills
│   ├── craft-user-stories/
│   │   ├── SKILL.md
│   │   └── references/     # port-solutions, story-quality, etc.
│   └── skill-creator/
└── [config files]

ideas-bank/                 # Knowledge base
├── user-stories/          # Examples by category
├── pain-points/           # Common problems
└── solutions/             # Implementation patterns
```

## Task Routing

| User wants to... | What to do |
|------------------|------------|
| Run an agent | Check `.claude/agents/` for the spec |
| Fix an agent bug | Look at spec + recent session outputs |
| Add a feature | Check `tasks/` for related work |
| Create a new skill | Use skill-creator skill |
| Understand the pipeline | Read README.md |

---

**This file is for Claude Code. For pipeline documentation, see [README.md](README.md).**
