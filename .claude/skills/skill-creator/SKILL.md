---
name: skill-creator
description: Create and validate skills for Claude Code. Use when creating a new skill, updating an existing skill, initializing a skill template, validating skill structure, or packaging skills. Covers skill anatomy, best practices, progressive disclosure, and bundled resources (scripts, references, assets).
---

# Skill Creator

Create effective skills that extend Claude's capabilities with specialized knowledge, workflows, and tools.

## Core Principles

### Concise is Key

The context window is precious. Skills share it with system prompts, conversation history, and other skills.

**Default assumption: Claude is already smart.** Only add context Claude doesn't already have. Challenge each piece: "Does Claude really need this?" and "Does this justify its token cost?"

Prefer concise examples over verbose explanations.

### Set Appropriate Degrees of Freedom

Match specificity to task fragility:

- **High freedom (text instructions)**: Multiple approaches valid, decisions depend on context
- **Medium freedom (pseudocode/parameters)**: Preferred pattern exists, some variation acceptable
- **Low freedom (specific scripts)**: Operations fragile, consistency critical

### Anatomy of a Skill

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/          # Executable code (Python/Bash)
    ├── references/       # Documentation loaded into context as needed
    └── assets/           # Templates, icons, fonts (not loaded into context)
```

#### SKILL.md (required)

- **Frontmatter (YAML)**: `name` and `description` fields. The description is the primary triggering mechanism.
- **Body (Markdown)**: Instructions loaded AFTER the skill triggers.

**Critical**: Put ALL "when to use" information in the `description` field. Do NOT include "When This Activates" sections in the body - they're wasteful since the body only loads after triggering.

#### scripts/

Executable code for tasks requiring deterministic reliability or repeated execution.

- **When to include**: Same code rewritten repeatedly, deterministic reliability needed
- **Benefits**: Token efficient, deterministic, can execute without loading into context

#### references/

Documentation loaded into context as needed.

- **When to include**: Documentation Claude should reference while working
- **Examples**: API docs, schemas, domain knowledge, detailed workflow guides
- **Best practice**: Keep SKILL.md lean; move detailed info to references/

#### assets/

Files used in output, not loaded into context.

- **When to include**: Templates, images, boilerplate needed in final output
- **Examples**: PowerPoint templates, logo files, font files

### Progressive Disclosure

Skills use a three-level loading system:

1. **Metadata (name + description)** - Always in context (~100 words)
2. **SKILL.md body** - When skill triggers (<500 lines)
3. **Bundled resources** - As needed by Claude

Keep SKILL.md under 500 lines. Split content into reference files when approaching this limit.

## Skill Creation Process

1. **Understand** with concrete examples
2. **Plan** reusable contents (scripts, references, assets)
3. **Initialize** the skill (run `scripts/init_skill.py`)
4. **Edit** the skill (implement resources and write SKILL.md)
5. **Validate** the skill (run `scripts/quick_validate.py`)
6. **Package** if needed (run `scripts/package_skill.py`)

### Step 1: Understanding with Examples

Clarify concrete usage patterns:
- "What functionality should the skill support?"
- "What would a user say that should trigger this skill?"
- "Can you give examples of how this skill would be used?"

### Step 2: Planning Reusable Contents

For each concrete example, identify:
- Scripts for repeated code
- References for documentation Claude should read
- Assets for output templates

### Step 3: Initialize the Skill

```bash
scripts/init_skill.py <skill-name> --path .claude/skills
```

Creates skill directory with template SKILL.md and example resource directories.

### Step 4: Edit the Skill

Write SKILL.md with:

**Frontmatter:**
```yaml
---
name: skill-name
description: [WHAT it does] + [WHEN to use - specific triggers, scenarios, file types]
---
```

**Body:** Instructions using imperative form ("Create", not "Creating").

See `references/output-patterns.md` for output formatting patterns.
See `references/workflows.md` for workflow patterns.

### Step 5: Validate

```bash
scripts/quick_validate.py .claude/skills/<skill-name>
```

### Step 6: Package (optional)

```bash
scripts/package_skill.py .claude/skills/<skill-name> ./dist
```

Creates a `.skill` file (zip format) for distribution.

## Quality Standards

- [ ] Description includes WHAT + WHEN + specific triggers
- [ ] No "When This Activates" or "When to Use" section in body
- [ ] Under 500 lines
- [ ] Imperative form throughout
- [ ] Examples over verbose descriptions
- [ ] Self-contained (own references/examples where needed)
