---
name: folder-cleanup
description: "Invoke manually when you want to audit and clean up the Stocks folder. Identifies and removes redundant files to keep the folder lean and organized. Use when: files have been converted to skills, structure has changed, or periodic cleanup is needed."
---

# Folder Cleanup Skill

**Project:** Stocks — TrendScout System
**Purpose:** Maintain a lean, organized folder structure with zero redundant files

---

## Core Principle

**Keep only what's actively used.** When files are converted to skills or superseded by new versions, immediately identify and delete the originals.

---

## When to Run This Skill

Invoke this skill manually when:
- Files have been converted to skills (skill is now source of truth)
- Creating a new version of a file
- Restructuring the folder organization
- Consolidating documentation
- Moving files to new locations

---

## The Cleanup Process

### Step 1: Identify What Changed
```
What did I just create or modify?
- New skill: [skill-name]
- New file: [filename]
- Consolidated from: [old files]
- Moved to: [new location]
```

### Step 2: Find Redundant Files
For each change, ask:
- Is there an older version of this file elsewhere?
- Is there a duplicate with a different name?
- Are there source files that are now replaced by a skill?
- Are there documentation files that are now embedded in skills?

**Redundancy Patterns to Watch For (Stocks):**

| Change | Redundant Files | Action |
|--------|-----------------|--------|
| Created `signal-analysis/SKILL.md` | `Skills/signal-analysis.md` | Delete original |
| Created `risk-management/SKILL.md` | `Skills/risk-management.md` | Delete original |
| Converted all skills | `Skills/` folder (entire) | Delete folder after skills moved |

### Step 3: Verify Before Deletion

Before deleting any file, confirm:
- [ ] Is this file superseded by a skill? (skill is the source of truth now)
- [ ] Is this file a duplicate with a different name?
- [ ] Is this file referenced anywhere else in the project?
- [ ] Is this file a historical record that should be kept?
- [ ] Is this file actively used by a workflow or process?

**Safe to Delete:**
- ✅ Old versions of files (when new version exists)
- ✅ Duplicate files with different names
- ✅ Source files now converted to skills
- ✅ Historical records older than 1 month (unless needed for audit trail)

**Keep:**
- ✅ Working rules (CLAUDE.md)
- ✅ Workflow JSON files (source of truth)
- ✅ Airtable exports (schema reference)
- ✅ Support files actively used by workflows

### Step 4: Delete and Report

```bash
# Delete redundant files
rm -f [file1] [file2] [file3]

# Report what was cleaned up
echo "✅ Cleanup complete:"
echo "- Deleted: [list]"
echo "- Kept: [list]"
```

### Step 5: Update Documentation (if needed)

If the cleanup affects:
- File structure → update CLAUDE.md
- Available skills → update CLAUDE.md
- Workflow references → update relevant workflow comments

---

## Lean Folder Philosophy

### Essential Files ONLY

The Stocks folder should contain **only**:

```
I:\n8n\Claude Code\Stocks\
├── .claude/
│   └── skills/              [3 organized skills]
│
├── CLAUDE.md                [Working rules — REQUIRED]
├── Workflows/               [n8n workflow JSON files — REQUIRED]
├── Airtable/                [CSV schema exports — REQUIRED]
├── Keys/                    [API credentials — REQUIRED]
├── Files/                   [Strategy docs, charts]
└── Screenshots/             [Visual references]
```

### What Gets Removed

- ❌ Old skill files (superseded by `.claude/skills/`)
- ❌ Old `Skills/` folder (skills moved to `.claude/skills/`)
- ❌ Duplicate files with different names
- ❌ Historical records older than needed
- ❌ Unused configuration files

---

## Quick Cleanup Checklist

After making ANY changes, scan for:

### File Conversion Redundancy
- [ ] Did I create a skill? Delete the original .md file
- [ ] Did I move a file? Delete the old location
- [ ] Did I consolidate files? Delete the originals

### Folder Redundancy
- [ ] Is the old `Skills/` folder still needed? (If all skills moved to `.claude/skills/`, delete it)

### Naming Redundancy
- [ ] Are there files with similar names?
- [ ] Are there versioned files? (e.g., `v1`, `v2`)

---

## Automation Rules

### Auto-Delete (Immediate, No Confirmation)
- Old skill source files after conversion
- Duplicate files with identical content
- Old `Skills/` folder after skills are moved

### Manual Review (Ask First)
- Files older than 1 month
- Files with unclear purpose
- Historical records or archives

---

## Summary

**Goal:** Zero redundant files. Lean, organized, purposeful folder structure.

Before committing changes:
1. Identify what's new/changed
2. Find redundant files
3. Verify before deletion
4. Delete and report
5. Update documentation if needed
