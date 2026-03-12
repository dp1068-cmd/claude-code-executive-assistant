---
name: skill-creator
description: "Auto-invoke when user asks to create a new skill. Ensures all new skills follow the standard structure with correct file path, YAML frontmatter, and appropriate content. Works across all projects."
---

# Skill Creator

When asked to create a new skill, follow this process exactly.

---

## File Location

Skills live at:
- **Root project skills:** `I:\n8n\Claude Code\.claude\skills\[skill-name]\SKILL.md`
- **Poppy-Kids skills:** `projects/poppy-kids-storybook-orders/.claude/skills/[skill-name]/SKILL.md`
- **Stocks skills:** `projects/stocks/.claude/skills/[skill-name]/SKILL.md`

Use hyphens for multi-word names (e.g., `signal-analysis`, `age-appropriate-writing`).

---

## Required Structure

Every SKILL.md MUST start with YAML frontmatter:

```yaml
---
name: [skill-name]
description: "When Claude should use this skill — be specific about triggers. Include: what task it supports, what signals indicate it's needed."
---
```

Then add the skill body — methodology, rules, reference data, or templates.

---

## Skill Types

| Type | When to use | Example |
|------|-------------|---------|
| **Methodology** | Defines HOW to approach a task | audit, debugging, refactoring |
| **Reference** | Domain knowledge Claude needs | signal-analysis, storybook-brand-guide |
| **Checklist** | Step-by-step process | workflow-audit-checklist, folder-cleanup |
| **Template** | Content patterns or formats | illustration-prompts, character-voice |

---

## Description Field — Write It Well

The `description` field is how Claude decides when to load this skill. Be specific:

**Good:**
`"Auto-invoke when working on stop-loss logic, position monitoring, trade sizing, or risk limits."`

**Bad:**
`"Risk management skill"`

Include:
- When to auto-invoke (triggers)
- What task it supports
- Any disambiguation (e.g., what it's NOT for)

---

## After Creating the Skill

1. Confirm the exact file path to the user
2. Add the skill to the relevant CLAUDE.md skills table (if one exists)
3. If it replaces a standalone file, flag the old file for archiving via `folder-cleanup` skill

---

## Example Skill File

```markdown
---
name: my-skill
description: "Auto-invoke when [specific trigger]. Provides [what it does]. Used by [who/what]."
---

# My Skill

**Purpose:** [One sentence]

---

## When to Use

[Trigger conditions]

---

## Method

[Step-by-step or rules]

---

## Guardrails

[What NOT to do]
```
