---
name: folder-cleanup
description: "Invoke manually to audit and clean up the Poppy.Kids project folder. Identifies redundant, outdated, or misplaced files and moves them to the correct archive location. Never deletes — always archives."
---

# Skill: Folder Cleanup (Poppy.Kids)

**Project:** Poppy.Kids Storybook Orders
**Principle:** NEVER DELETE FILES — always move to `_archive/`

---

## Folder Structure Reference

```
projects/poppy-kids-storybook-orders/
├── CLAUDE.md                    ← Project rules (required)
├── SKILLS.md                    ← Skill index
├── TODO.md                      ← Current task list
├── INSIGHTS.md                  ← Findings and recommendations
├── .claude/
│   └── skills/                  ← Project skills
│       ├── age-appropriate-writing/SKILL.md
│       ├── authenticity/SKILL.md
│       ├── character-voice/SKILL.md
│       ├── folder-cleanup/SKILL.md
│       ├── illustration-prompts/SKILL.md
│       ├── storybook-brand-guide/SKILL.md
│       └── workflow-audit/SKILL.md
├── context/                     ← Training materials + learning files
│   ├── brand-voice-guide.md
│   └── form-data-mapping.md
├── support_files/
│   └── Submission Form/         ← Form reference materials
└── _archive/                    ← All superseded/outdated files go here
    ├── README.md                ← What was archived and why
    └── [category]/
```

---

## Archiving Procedure

1. **Identify** what's outdated, superseded, or no longer in use
2. **Determine the archive category** (e.g., `old-prompts/`, `superseded-briefs/`, `old-docs/`)
3. **Move the file** to `_archive/[category]/`
4. **Update** `_archive/README.md` with what was moved and why
5. **Update** any references to the old file location

---

## What to Archive vs What to Keep

### Archive (move to `_archive/`)
- Old versions of prompts or briefs (when new version exists)
- Superseded context files (when content merged into CLAUDE.md)
- Draft files that became final
- Reference docs no longer actively used

### Keep (never move)
- `CLAUDE.md` — source of truth for this project
- Active `.claude/skills/` SKILL.md files
- Context files in `/context/` (actively read each session)
- `support_files/` used by live workflows
- `_archive/` and its README

---

## Cleanup Checklist

Run this when the folder feels cluttered:

- [ ] Are there any files with version numbers (v1, v2, draft, old)?
- [ ] Are there any files that were converted to skills but the originals remain?
- [ ] Are there any docs that got merged into CLAUDE.md?
- [ ] Is `_archive/README.md` current — does it explain everything in `_archive/`?
- [ ] Does `SKILLS.md` reflect all current skills accurately?
- [ ] Does `TODO.md` have completed items that should be cleared?
