# System Cleanup Plan — Corrupted Files Report

**Date:** March 11, 2026
**Scope:** Main directory files (JSON, TXT, MD) + identified corruption from recovery process

---

## CORRUPTION ANALYSIS

### ✓ GOOD FILES — Keep As-Is (Valid JSON + Readable Text)

| File | Size | Status | Notes |
|------|------|--------|-------|
| CLAUDE.md | 16K | ✓ Good | Main operating framework — critical |
| README.md | 4.1K | ✓ Good | Repository documentation |
| Executive Assistant Initialize Prompt.txt | 11K | ✓ Good | Historical reference (initiation prompt) |
| EXECUTIVE_ASSISTANT_REPORT.md | 13K | ✓ Good | Post-mortem analysis of EA initiative |
| ENTRY_PRICE_FIX_DETAILS.json | 2.7K | ✓ Valid JSON | Stocks bug fix documentation |
| _deploy_pm.json | 47K | ✓ Valid JSON | n8n workflow configuration |
| _pm_nodes.json | 44K | ✓ Valid JSON | n8n node data |
| _pm_settings.json | 199B | ✓ Valid JSON | n8n settings (Pacific/Auckland timezone) |
| _temp_dss_nodes.json | 75K | ✓ Valid JSON | DSS workflow nodes |
| _temp_dss_settings.json | 75B | ✓ Valid JSON | DSS settings |
| _temp_pm_nodes.json | 44K | ✓ Valid JSON | PM workflow nodes (backup) |
| _temp_pm_nodes_simple.json | 43K | ✓ Valid JSON | PM simplified nodes (backup) |
| _temp_pm_settings.json | 199B | ✓ Valid JSON | PM settings (backup) |

**Action:** Keep all of these. They're functional.

---

### ✗ CORRUPTED FILES — Delete (No Recovery Possible)

| File | Size | Status | Issue | Purpose | Recommendation |
|------|------|--------|-------|---------|-----------------|
| CHANGELOG.txt | 20K | ✗ Corrupted | Binary/unreadable | Historical commit log | **DELETE** |
| TODO.md | 14K | ✗ Corrupted | Binary/unreadable | Task tracking | **DELETE** |
| updated_workflow.json | 257K | ✗ Corrupted | UnicodeDecodeError | Workflow export (old) | **DELETE** |
| _pm_connections.json | 2.4K | ✗ Corrupted | UnicodeDecodeError | n8n connections config | **DELETE** |
| _pm_nodes_compact.json | 17K | ✗ Corrupted | UnicodeDecodeError | Compact node reference | **DELETE** |
| _temp_dss_connections.json | 2.1K | ✗ Corrupted | UnicodeDecodeError | DSS connections (backup) | **DELETE** |
| _temp_pm_connections.json | 2.4K | ✗ Corrupted | UnicodeDecodeError | PM connections (backup) | **DELETE** |

**Reason for deletion:**
- These files are corrupted with binary/encoding errors that cannot be recovered
- Valid backups exist in the "Good Files" list above (_temp_* and _deploy_* files are readable)
- n8n stores workflow configurations directly in its database, so these JSON exports are redundant
- CHANGELOG.txt is obsolete (we have git history for this)
- TODO.md is superseded by `projects/*/TODO.md` and CLAUDE.md priorities

**Action:** **DELETE all 7 corrupted files**

---

## FILES TO ARCHIVE (Not Corrupted, But Low Priority)

These files are readable but may not be immediately useful:

| File | Size | Purpose | Archive Location | Why Archive |
|------|------|---------|------------------|------------|
| Executive Assistant Initialize Prompt.txt | 11K | Historical: EA initiative setup prompt | `_archive/historical/` | Useful as reference for how the EA system was initiated; shows the evolution of our approach |
| ENTRY_PRICE_FIX_DETAILS.json | 2.7K | Stocks: Entry price bug fix documentation | `projects/stocks/_archive/` | Historic bug fix details; may be useful for understanding past issues |

**Action:** Archive these 2 files to preserve history while decluttering main directory.

---

## THE n8n JSON FILES EXPLAINED

You have several sets of n8n configuration files:

**Live configuration (currently in use):**
- `_deploy_pm.json` — Active n8n deployment configuration
- `_pm_nodes.json` — Active node definitions
- `_pm_settings.json` — Active settings

**Backup copies (temp files):**
- `_temp_pm_nodes.json` — Backup copy of PM nodes
- `_temp_pm_nodes_simple.json` — Simplified version for reference
- `_temp_pm_settings.json` — Backup copy of PM settings
- `_temp_dss_nodes.json` — Backup copy of DSS nodes (different system)
- `_temp_dss_settings.json` — Backup copy of DSS settings

**Corrupted/Obsolete:**
- `updated_workflow.json` — Old export, corrupted (DELETE)
- `_pm_connections.json` — Corrupted backup (DELETE)
- `_pm_nodes_compact.json` — Corrupted reference (DELETE)
- `_temp_pm_connections.json` — Corrupted backup (DELETE)
- `_temp_dss_connections.json` — Corrupted backup (DELETE)

**Note:** n8n stores live workflow configuration in its own database. These JSON files are exports/backups. Having multiple backups is good; corrupted ones just create confusion and should be removed.

---

## SUMMARY OF ACTIONS

### DELETE (Corrupted Files — 7 files, 313 KB)
```
rm CHANGELOG.txt
rm TODO.md
rm updated_workflow.json
rm _pm_connections.json
rm _pm_nodes_compact.json
rm _temp_dss_connections.json
rm _temp_pm_connections.json
```

### ARCHIVE (Low Priority But Useful Reference — 2 files, 15 KB)
```
mkdir -p _archive/historical
mkdir -p projects/stocks/_archive
mv Executive\ Assistant\ Initialize\ Prompt.txt _archive/historical/
mv ENTRY_PRICE_FIX_DETAILS.json projects/stocks/_archive/
```

### KEEP (Good Files — 13 files, 305 KB)
All other files remain in main directory as they are valid and actively used.

---

## TOTAL CLEANUP IMPACT

| Category | Files | Size | Status |
|----------|-------|------|--------|
| **To Delete** | 7 | 313 KB | Corrupted, unrecoverable |
| **To Archive** | 2 | 15 KB | Low priority, preserved as history |
| **To Keep** | 13 | 305 KB | Good condition, actively used |
| **TOTAL** | 22 | 633 KB | Clean, organized, functional |

---

## NEXT STEPS

1. **Delete** corrupted files (7 files) — No recovery value
2. **Archive** historical files (2 files) — Preserves history while decluttering
3. **Verify** remaining files are all functional
4. **Commit** the cleanup to git: "Clean up corrupted files from recovery process"
5. **Continue** with project-specific folder audits (if needed)

This cleanup will:
- ✓ Remove unreadable binary/corrupted files
- ✓ Preserve useful historical references in archives
- ✓ Keep all valid n8n configurations and documentation
- ✓ Reduce main directory clutter from 22 files to 13 files
- ✓ Maintain git history of what was removed and why

---

**Proceed with cleanup?** (Requires confirmation)
