# Poppy.Kids Storybook Orders — INSIGHTS

**Last Updated:** 2026-03-11
**Purpose:** Track findings, patterns, opportunities, and issues ranked by impact

---

## HIGH IMPACT FINDINGS

### 1. Outdated Form Versions (Critical Cleanup)
**Issue:** 10+ versions of form HTML in `support_files/Submission Form/`
- storybook-form-v2-UPDATED.html through v9.html
- storybook-form-WITH-SUBMIT.html
- storybook-form.html (original)

**Status:** These are superseded by WPForms (live form at /create-my-book/)
**Action:** Archive to `_archive/old-form-versions/README.md`
**Impact:** Removes confusion; clarifies that WPForms is the single source of truth

### 2. Test/Reference Files (Medium Cleanup)
**Issue:** Multiple test description files in `support_files/`
- description-billie.txt, florence.txt, mackenzie.txt, maggie.txt, poppy.txt, child-description.txt

**Status:** These are test case descriptions from form validation phase
**Action:** Archive to `_archive/test-files/README.md`
**Impact:** Reduces clutter; keeps project focused on live implementation

### 3. Deprecated Workflow Files (Medium Cleanup)
**Issue:** Old workflow JSON in `support_files/Workflows/Old/`
- 03 Generate Pages_Images V1.json

**Status:** Superseded by current n8n workflow (01 Personalized Storybook Generator v4)
**Action:** Archive to `_archive/deprecated-workflows/README.md`
**Impact:** Clarifies active workflow; prevents accidental use of old workflow

### 4. CSS/HTML Test Files (Low Cleanup)
**Issue:** Bricks CSS template files and test HTML in `support_files/CSS-Inverted_border/`
- flexible.css, flexible.html, index.html, style.css, tesla.webp

**Status:** Test files from early Bricks Builder experimentation
**Action:** Archive to `_archive/bricks-builder-tests/README.md`
**Impact:** Reduces noise; keeps project files relevant

---

## MEDIUM IMPACT FINDINGS

### 5. Reference Documentation (Consider Consolidation)
**Files:**
- DOCUMENTATION_INDEX.md (index of docs)
- START_HERE.md (entry point)
- README.md (project overview)
- MASTER-PLAN.md (roadmap)
- SKILLS.md (skills guide)

**Status:** Some redundancy with main CLAUDE.md
**Recommendation:** Consolidate into CLAUDE.md; archive the rest as reference
**Impact:** Single source of truth; easier maintenance

### 6. Data Validation & Schema Files
**Files:**
- AIRTABLE-SCHEMA.js
- DATA-VALIDATION.js
- HTTP-PAYLOADS.js
- TEST-CASES.js

**Status:** Reference documentation for n8n/API integration
**Recommendation:** Keep (still relevant); consider moving to separate `_reference/` folder for clarity
**Impact:** Better organization; easier for future developers

---

## LOW IMPACT / KEEP

- `.claude/skills/` — Active skills specific to Poppy.Kids (keep all)
- `.claude/settings.local.json` — Local settings (keep)
- CHANGELOG.txt — Project history (keep)
- Airtable CSV exports — Current data snapshots (keep)
- Images folder — Test child photos (keep for reference)

---

## RECOMMENDATIONS (Ranked by Priority)

| # | Recommendation | Effort | Impact | Status |
|---|---|---|---|---|
| 1 | Archive old form versions | Low | High | 🔴 TODO |
| 2 | Archive test files | Low | Medium | 🔴 TODO |
| 3 | Archive deprecated workflows | Low | Medium | 🔴 TODO |
| 4 | Archive Bricks test files | Low | Low | 🔴 TODO |
| 5 | Consolidate documentation | Medium | Medium | 🔴 BACKLOG |
| 6 | Organize reference files | Low | Low | 🔴 BACKLOG |

---

## NEXT STEPS

1. Create archive directories with README files explaining each archive
2. Move files as recommended above
3. Update CLAUDE.md with consolidated documentation
4. Create a clear reference folder structure for active development files

---

## PATTERNS OBSERVED

- **Version proliferation:** Multiple versions suggest the form was iterated many times before settling on WPForms. This is healthy (shows iteration) but needs cleanup.
- **Test artifacts:** Test files left behind from validation phase. Standard for projects; needs archiving.
- **Documentation overlap:** Too many "entry point" files (START_HERE, README, DOCUMENTATION_INDEX). Consolidate to one.
- **Good practices:** Skills are organized, Airtable schema is separate (good), n8n workflow is version-controlled.

