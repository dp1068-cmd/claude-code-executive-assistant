# Archive — Poppy.Kids Storybook Orders

**Created:** 2026-03-11
**Purpose:** Central location for outdated, superseded, and test files

## Archiving Principle

**NEVER DELETE FILES.** This archive exists to preserve project history and provide recovery options. Every file here is:
- Documented with a README explaining why it was archived
- Organized by category (old versions, test files, deprecated workflows, etc.)
- Kept in its original state (no modifications)
- Traceable and recoverable if needed

## Archive Structure

| Folder | Contents | Status | Recovery |
|--------|----------|--------|----------|
| `old-form-versions/` | HTML form versions v2-v9 | Superseded by WPForms | Reference old structures if needed |
| `test-files/` | Test descriptions and validation files | No longer needed | Review for test patterns |
| `deprecated-workflows/` | Old n8n workflow v1 | Superseded by v4 | Check for lost functionality |
| `bricks-builder-tests/` | CSS/HTML experiments | No longer needed | Reference design patterns if needed |

## How to Use This Archive

### Understand What Was Archived
1. Read the README in the specific folder you're interested in
2. It explains what was archived and why
3. Check the "Related Files" section for current equivalents

### Recover a File
1. Locate the file in the appropriate folder
2. Copy it to the active project location
3. Verify it works with current systems
4. Update CLAUDE.md with the recovery reason

### Add to Archive
1. Create a new folder in `_archive/[category]/`
2. Add a README.md explaining what's archived and why
3. Move files into the folder
4. Update this file's table above

### Never Delete
Even if a file seems completely obsolete:
1. Archive it instead of deleting
2. Create a README explaining why it was archived
3. Keep it for at least 1 year for recovery purposes

## Current Active Files

For current Poppy.Kids development:
- **Form:** WPForms at https://poppy.kids/create-my-book/
- **Website:** Bricks Builder at https://poppy.kids/
- **Workflow:** n8n (ID: RY9V5uwD4S6c72c0lP_fi)
- **Airtable:** Orders, Pages, Images tables
- **Documentation:** See `/projects/poppy-kids-storybook-orders/CLAUDE.md`

## Questions?

Refer to:
- `CLAUDE.md` — Project overview and standards
- `TODO.md` — Current work and blockers
- `INSIGHTS.md` — Findings and recommendations
- Individual folder READMEs — Specific archive details

