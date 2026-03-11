---
name: skill-creator
description: "Auto-invoke when user asks to create a new skill. Ensures all new skills follow the standard structure: saved as .claude/skills/[skill-name]/SKILL.md with YAML frontmatter containing name and description fields."
---

# Skill Creator

When the user asks you to create a new skill, follow this standard structure:

## File Location
- Path: `.claude/skills/[skill-name]/SKILL.md`
- Replace `[skill-name]` with the actual skill name (use hyphens for multi-word names)

## File Contents

Every skill file MUST include YAML frontmatter at the top:

```yaml
---
name: [skill-name]
description: "Brief explanation of what the skill does and when Claude should use it."
---
```

Then add the skill documentation and implementation below.

## Confirmation
After creating the skill file, always confirm the exact file path where it was saved.

## Example Structure
```
.claude/skills/
  skill-creator/
    SKILL.md (this file)
  another-skill/
    SKILL.md
```
