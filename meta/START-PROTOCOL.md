# Start Protocol

> **Session Entry Checklist** - Complete these steps at the start of every conversation

---

## Step 1: Sync (Interactive Sessions Only)

> **Skip this step if running via GitHub Actions** - the workflow handles git operations automatically.

For interactive CLI sessions, pull latest changes:

```bash
git pull origin main
```

---

## Step 2: Greeting

Begin every session with:

```
Platform Engineering Journey Agent ready
```

---

## Step 3: Load Essential Context

Read these files to establish baseline understanding:

| Order | File | Purpose |
|-------|------|---------|
| 1 | [PROJECT-OVERVIEW.md](PROJECT-OVERVIEW.md) | What this system does |
| 2 | [../AGENTS.md](../AGENTS.md) | The 3 application agents |

---

## Step 4: Confirm Readiness

After loading context, briefly acknowledge:

1. **System**: Platform Engineering Journey pipeline
2. **Agents**: PM, Solution, Builder
3. **Ready**: Prepared to route to appropriate agent

**Format:**
```
Platform Engineering Journey Agent ready

Context loaded:
- Pipeline: Discovery → Solution Design → Building
- 3 Agents: PM, Solution, Builder

Ready to help! What would you like to work on?
```

---

## Step 5: Task Routing

Proceed with task identification:

| If user wants... | Route to... |
|------------------|-------------|
| Discover pain points / Generate user stories | PM Agent |
| Design use cases / Create implementation plan | Solution Agent |
| Build demo in Port | Builder Agent |
| Work on development tasks | `tasks/` folder |

---

## What This Protocol Achieves

- **Consistent initialization** - Every session starts with the same foundation
- **Efficient context loading** - Only essential files, not everything
- **Clear readiness signal** - User knows you're properly contextualized
- **Faster first response** - No fumbling or basic questions

---

## When to Re-run Protocol

**Once per conversation session** - at the very start

**Do NOT re-run** mid-conversation unless:
- User explicitly requests it
- You've lost critical context
- Starting a fundamentally different task type

---

**Last Updated**: January 2026
