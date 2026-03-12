# Poppy.Kids Storybook Orders — TODO

**Last Updated:** 2026-03-12
**Purpose:** Track current work, blocking issues, and completed tasks

---

## IN PROGRESS

- [ ] **ACTIVATE WORKFLOWS** — All 3 workflows built ✅ and validated ✅. Ready for activation once 5 blocking issues resolved.
  - **👉 See ACTIVATION-GUIDE.md for detailed step-by-step instructions**
  - Follow: Issue #1 → #2 → #3 → #4 → #5 → Validate → Activate
  - Estimated time: 30–45 minutes

---

## VALIDATION RESULTS (2026-03-12)

### ✅ WF02 — Story to Pages + Illustration Prompts
- Structure: VALID (11 nodes, all connected)
- Connections: ✅ All 10 connections correct
- Expressions: ✅ 3 expressions validated
- Status: Ready (awaiting table IDs + Airtable credential)

### ✅ WF03 — Image Generation (Gemini + JSON DNA)
- Structure: VALID (9 nodes, all connected)
- Connections: ✅ All 8 connections correct
- Expressions: ✅ 2 expressions validated
- Status: Ready (awaiting table IDs + env vars + Airtable credential)

### ✅ WF04 — Book Assembly and Delivery
- Structure: VALID (11 nodes, all connected)
- Connections: ✅ All 10 connections correct
- Expressions: ✅ 2 expressions validated
- Status: Ready (awaiting table IDs + Airtable + Gmail credentials)

---

## BLOCKING ISSUES — DETAILED GUIDE IN ACTIVATION-GUIDE.md

### 🔴 ISSUE #1: Airtable Table IDs (CRITICAL)
- Pages table ID and Images table ID are placeholders in 6 workflow nodes
- How to find: Open Airtable → Storybook Orders → click each table → copy ID from URL
- **See ACTIVATION-GUIDE.md § ISSUE #1 for exact steps**

### 🔴 ISSUE #2: n8n Environment Variables
- Required: GEMINI_API_KEY, IMGBB_API_KEY, AIRTABLE_TOKEN, ANTHROPIC_API_KEY
- Location: n8n Settings → Variables
- **See ACTIVATION-GUIDE.md § ISSUE #2 for exact steps**

### 🔴 ISSUE #3: Add `characterJsonDna` Field
- Field type: Long Text (in Orders table)
- Used by: WF03 to store Gemini character description for consistency
- **See ACTIVATION-GUIDE.md § ISSUE #3 for exact steps**

### 🔴 ISSUE #4: Airtable Credentials in n8n
- 8 Airtable nodes across 3 workflows need credential selected
- Use the same credential as WF01
- **See ACTIVATION-GUIDE.md § ISSUE #4 for exact steps**

### 🔴 ISSUE #5: Gmail Credential in n8n
- WF04 "Send Book Preview to Parent" node needs Gmail credential
- Use the same credential as WF01's "Gmail: Notify Parent"
- **See ACTIVATION-GUIDE.md § ISSUE #5 for exact steps**

### 🟡 Payment gate not yet implemented
- Form is currently public-accessible — risk of unauthorised submissions
- Channel 1 (Etsy): Needs Order ID validation in n8n
- Channel 2 (Direct): Needs WooCommerce integration + token generation

---

## UPCOMING (Priority Order)

1. [ ] Run end-to-end test with a family test order (Billie age 5 or Mackenzie age 3)
2. [ ] Upload legal documents (Privacy Policy, Terms & Conditions, Returns Policy) to WordPress
3. [ ] Replace placeholder images on landing page (hero, trust signals, steps)
4. [ ] Implement Etsy Order ID payment gate
5. [ ] Implement direct WooCommerce payment gate + token validation
6. [ ] Style WPForms with brand colors (ACSS design tokens)
7. [ ] Run `/geo audit poppy.kids` for AI search visibility
8. [ ] Add FAQPage schema markup for ChatGPT/Perplexity indexing
9. [ ] (Later) Add PDFShift for proper PDF output → Gelato print integration

---

## COMPLETED (This Session)

- [x] Updated CLAUDE.md with Tasks/Rules framework (adapted from investigations)
- [x] Implemented archiving principle across all project files
- [x] Created TODO.md and INSIGHTS.md
- [x] Full analysis of existing WF01 and Airtable schema gap
- [x] Created WORKFLOW-DESIGN-REPORT.md — 3-workflow pipeline design (WF02/03/04)
- [x] Saved Gemini JSON DNA technique research note
- [x] Decided: Gemini Direct + JSON DNA for image generation and character consistency
- [x] Decided: Gemini model = gemini-2.5-flash-image (Nano Banana), set up .env + .gitignore
- [x] **BUILT WF02** — "02 Story to Pages + Illustration Prompts" (ID: `4QIKySZ66oxBLp6M`)
- [x] **BUILT WF03** — "03 Image Generation (Gemini + JSON DNA)" (ID: `f7Qhg0Wks4Hm6djA`)
- [x] **BUILT WF04** — "04 Book Assembly and Delivery" (ID: `8EiGyKlr9I9D7bQN`)
- [x] Validated all 3 workflows (n8n MCP validation) — ✅ all structurally valid, no critical errors
- [x] Created ACTIVATION-GUIDE.md — comprehensive step-by-step guide with validation checklist
- [x] Updated CLAUDE.md with MCP Connectors Authority Principle for live n8n instance access
- [x] Committed changes to git with clear documentation

---

## WORKFLOW IDs (LIVE IN N8N)

| Workflow | Name | ID | Status |
|----------|------|----|--------|
| WF01 | 01 Personalized Storybook Generator v4 | `RY9V5uwD4S6c72c0lP_fi` | ✅ Active |
| WF02 | 02 Story to Pages + Illustration Prompts | `4QIKySZ66oxBLp6M` | ⏸ Inactive (needs table IDs) |
| WF03 | 03 Image Generation (Gemini + JSON DNA) | `f7Qhg0Wks4Hm6djA` | ⏸ Inactive (needs table IDs + env vars) |
| WF04 | 04 Book Assembly and Delivery | `8EiGyKlr9I9D7bQN` | ⏸ Inactive (needs table IDs) |

---

## NOTES

- Form is live at https://poppy.kids/create-my-book/ but should remain unlisted/private
- Website is live at https://poppy.kids/ with bypass code for testing: `?bypass_code=wdDouGfhzMCIILaC`
- WF04 sends the book as a styled HTML email preview (not PDF yet — PDF/Gelato is Phase 2)
- The JSON DNA character consistency technique: page 1 generates gold image → Gemini extracts JSON → pages 2-24 use JSON DNA for consistency
