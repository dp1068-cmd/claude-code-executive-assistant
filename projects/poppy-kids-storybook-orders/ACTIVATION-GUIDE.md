# Workflow Activation Guide — Poppy.Kids Book Pipeline

**Last Updated:** 2026-03-12
**Status:** All 3 workflows built ✅ | Waiting on 5 blocking issues 🔴

---

## OVERVIEW

Three n8n workflows are built and ready to deploy:
- **WF02:** `4QIKySZ66oxBLp6M` — Story → Pages + Illustration Prompts
- **WF03:** `f7Qhg0Wks4Hm6djA` — Image Generation (Gemini + JSON DNA)
- **WF04:** `8EiGyKlr9I9D7bQN` — Book Assembly and Delivery

**Current Status:**
- ✅ All workflows validated (no structural errors)
- ✅ All nodes connected and expressions correct
- ❌ **5 blocking issues** preventing activation

**Estimated time to activate:** 30–45 minutes

---

## BLOCKING ISSUES — IN PRIORITY ORDER

### 🔴 ISSUE #1: Airtable Table IDs (Required for all 3 workflows)

**Problem:** WF02, WF03, WF04 have placeholder table IDs:
- `PAGES_TABLE_ID_HERE` (appears in 3 nodes)
- `IMAGES_TABLE_ID_HERE` (appears in 3 nodes)

**Affected Nodes:**
| Workflow | Node Name | Field | Current Value |
|----------|-----------|-------|----------------|
| WF02 | Create Page Record | tableId | PAGES_TABLE_ID_HERE |
| WF03 | Get Pages for Order | tableId | PAGES_TABLE_ID_HERE |
| WF03 | (Code node: Generate All Images) | PAGES_TABLE | PAGES_TABLE_ID_HERE |
| WF03 | (Code node: Generate All Images) | IMAGES_TABLE | IMAGES_TABLE_ID_HERE |
| WF04 | Get All Pages | tableId | PAGES_TABLE_ID_HERE |
| WF04 | Get All Images | tableId | IMAGES_TABLE_ID_HERE |

**How to get the IDs:**
1. Open Airtable: https://airtable.com/
2. Go to your **Storybook Orders** base
3. Click on the **Pages** table
4. Look at the URL bar — it will show: `https://airtable.com/[BASE_ID]/[TABLE_ID]`
5. Copy the TABLE_ID (format: `tblXXXXXXXXXXXXXX`)
6. Repeat for the **Images** table

**Example URL:**
```
https://airtable.com/appvZD0iMvxgsew7U/tblXXXXXXXXXXXXXX/viwXXXXXXXXXXXXXX
                              ↑ Base ID        ↑ Table ID
```

**How to fix in n8n:**
1. Open n8n: https://david.n8n.cloud/ (or your n8n instance)
2. Go to workflow `4QIKySZ66oxBLp6M` (WF02)
3. Click on node **"Create Page Record"**
4. In the **Table** dropdown, select the **Pages** table
5. Verify it auto-populates the correct table ID
6. Repeat for WF03 nodes: "Get Pages for Order" → select Pages table
7. Repeat for WF04 nodes: "Get All Pages" → select Pages table, "Get All Images" → select Images table
8. For WF03 Code node, the Code will auto-read from the Airtable node references (no manual edit needed)

**Validation:** After updating, each node should show a green checkmark with the full table ID visible.

---

### 🔴 ISSUE #2: n8n Environment Variables

**Problem:** The Code nodes in WF03 reference environment variables that don't exist yet in n8n.

**Required Variables:**
| Variable | Value | Source |
|----------|-------|--------|
| `GEMINI_API_KEY` | Your Google AI Studio API key | Already in your .env file |
| `IMGBB_API_KEY` | Free image hosting API key | https://imgbb.com/api/ |
| `AIRTABLE_TOKEN` | Your Airtable personal access token | https://airtable.com/account/tokens |
| `ANTHROPIC_API_KEY` | Your Claude API key | https://console.anthropic.com/keys |

**How to set in n8n:**
1. Open n8n dashboard
2. Click **Settings** (top right) → **Variables**
3. Click **Create New**
4. Add each variable one by one:
   - Name: `GEMINI_API_KEY` → Value: [paste from your .env file]
   - Name: `IMGBB_API_KEY` → Value: [generate free at imgbb.com/api/]
   - Name: `AIRTABLE_TOKEN` → Value: [create at airtable.com/account/tokens]
   - Name: `ANTHROPIC_API_KEY` → Value: [copy from Anthropic console]
5. Click **Save** after each

**Getting imgBB API Key (free):**
1. Go to https://imgbb.com/
2. Click **Sign Up** (free account)
3. Go to **API** → **API Key**
4. Copy the long alphanumeric key

**Getting Airtable Token:**
1. Go to https://airtable.com/account/tokens
2. Click **Create Token**
3. Set name: "Poppy Kids Workflows"
4. Grant permissions: **data.records:read, data.records:write**
5. Copy the token (looks like: `pat...`)

**Validation:** All 4 variables should appear in Settings → Variables with checkmarks.

---

### 🔴 ISSUE #3: Add `characterJsonDna` Field to Airtable Orders Table

**Problem:** WF03 stores the Gemini-generated character DNA as JSON in a field that doesn't exist yet.

**Field Specification:**
| Property | Value |
|----------|-------|
| Field Name | `characterJsonDna` |
| Field Type | **Long text** |
| Description | "JSON description of character for consistency across illustrations" |

**How to add in Airtable:**
1. Open Airtable → Storybook Orders base → **Orders** table
2. Scroll right to the end of columns
3. Click **+** (Add field)
4. Set:
   - **Field name:** `characterJsonDna`
   - **Field type:** Long text
   - **Description:** JSON description of character for consistency (optional)
5. Click **Create field**

**Validation:** The field should appear in the Orders table, visible when you open any order record.

---

### 🔴 ISSUE #4: Airtable Credentials in n8n

**Problem:** Airtable nodes (WF02, WF03, WF04) need an Airtable credential selected to connect to your base.

**Affected Nodes:** 8 Airtable nodes across all 3 workflows

**How to fix:**
1. Open WF02 (`4QIKySZ66oxBLp6M`)
2. Click on node **"Find Pending Orders"** (first Airtable node)
3. Click **Credentials** (top right of node settings)
4. Choose your existing Airtable credential (same one used in WF01)
   - If you don't see one, click **Create New** → authenticate with Airtable
5. A green checkmark should appear
6. **Repeat for all remaining Airtable nodes:**
   - WF02: "Lock Order (Processing Pages)", "Create Page Record", "Update Order: Prompts Ready"
   - WF03: "Find Orders With Prompts Ready", "Lock Order (Generating Images)", "Get Pages for Order", "Update Order: Images Complete"
   - WF04: "Find Orders Ready to Assemble", "Lock Order (Assembling Book)", "Get All Pages", "Get All Images", "Update Order: Book Sent"

**Pro Tip:** You can select the credential for the first node, then n8n will suggest it for similar nodes.

**Validation:** All Airtable nodes should show a green checkmark with a credential selected.

---

### 🔴 ISSUE #5: Gmail Credential in n8n

**Problem:** WF04 has a Gmail node that sends the book preview email. It needs Gmail credentials.

**Affected Node:** WF04 → **"Send Book Preview to Parent"**

**How to fix:**
1. Open WF04 (`8EiGyKlr9I9D7bQN`)
2. Click on node **"Send Book Preview to Parent"**
3. Click **Credentials** (top right of node settings)
4. Choose your existing Gmail credential (same one used in WF01)
   - If you don't see one, click **Create New** → authenticate with Gmail
   - You'll be asked to grant n8n permission to send emails on your behalf
5. A green checkmark should appear

**Validation:** Node should show a green checkmark with Gmail credential selected.

---

## ACTIVATION CHECKLIST

Print this out or check off as you complete:

- [ ] **Step 1:** Get Pages and Images table IDs from Airtable
- [ ] **Step 2:** Update all 6 table ID placeholders in n8n nodes
- [ ] **Step 3:** Create/gather 4 API keys (Gemini, imgBB, Airtable, Anthropic)
- [ ] **Step 4:** Add 4 environment variables to n8n Settings → Variables
- [ ] **Step 5:** Add `characterJsonDna` field (Long Text) to Orders table in Airtable
- [ ] **Step 6:** Select Airtable credential for 8 Airtable nodes across all 3 workflows
- [ ] **Step 7:** Select Gmail credential for the Gmail node in WF04
- [ ] **Step 8:** Validate all 3 workflows (green checkmarks on all nodes)
- [ ] **Step 9:** Activate WF02, WF03, WF04 (toggle "Active" to ON)
- [ ] **Step 10:** Test end-to-end with Billie or Mackenzie test order

---

## VALIDATION CHECKLIST

Before activating, verify:

### WF02 — Story to Pages + Illustration Prompts
- [ ] Node "Find Pending Orders" has Airtable credential
- [ ] Node "Create Page Record" shows Pages table ID (not placeholder)
- [ ] Node "Find Pending Orders" filter formula: `AND({status} = "Story Generated", {imageQueued} = 1)`
- [ ] All nodes have green checkmarks

**Expected Flow:**
1. Every 5 minutes, checks Orders table for status = "Story Generated"
2. If found, locks order and calls Claude API to generate 12/18/20/24 pages
3. Creates a Page record for each page (text + prompt)
4. Updates order status to "Prompts Ready"

---

### WF03 — Image Generation (Gemini + JSON DNA)
- [ ] Node "Find Orders With Prompts Ready" has Airtable credential
- [ ] Code node contains valid API keys via `$env.GEMINI_API_KEY` etc.
- [ ] Nodes "Get Pages for Order", "Get All Images" show correct table IDs
- [ ] All nodes have green checkmarks

**Expected Flow:**
1. Every 5 minutes, checks Orders table for status = "Prompts Ready" + imageQueued = true
2. Calls Gemini API to generate images for each page
3. For page 1: generates image, extracts JSON DNA, stores in `characterJsonDna` field
4. For pages 2–24: uses JSON DNA to maintain character consistency
5. Uploads all images to imgBB (free hosting)
6. Creates Image records and links to Pages
7. Updates order status to "Images Complete"

---

### WF04 — Book Assembly and Delivery
- [ ] Node "Find Orders Ready to Assemble" has Airtable credential
- [ ] Node "Send Book Preview to Parent" has Gmail credential
- [ ] Nodes "Get All Pages", "Get All Images" show correct table IDs
- [ ] All nodes have green checkmarks

**Expected Flow:**
1. Every 5 minutes, checks Orders table for status = "Images Complete" + fileUrl = ""
2. Locks order and retrieves all pages + images
3. Builds beautiful HTML email with all 24 pages, dedication, branding
4. Sends HTML email preview to parent's email address
5. Updates order status to "Book Sent to Parent"

---

## TESTING THE END-TO-END PIPELINE

Once all 5 blocking issues are resolved and all 3 workflows are activated:

### Test Case: Billie (Age 5)
1. Go to Airtable → Orders table
2. Create a test order manually:
   - Child Name: Billie
   - Age: 5
   - Status: "Story Generated" (to kick off WF02)
   - imageQueued: true (to kick off WF03)
   - parentsEmail: your email address
3. WF02 should trigger within 5 minutes → generates 24 pages
4. Check Pages table → should have 24 new records
5. WF03 should trigger within 5 minutes → generates images
6. Check Images table → should have 24 new image records (with imgBB URLs)
7. WF04 should trigger within 5 minutes → sends email preview
8. Check your email → should receive beautiful HTML preview of the book

**Troubleshooting:**
- If workflow doesn't trigger: Check status field is EXACTLY "Story Generated" (case-sensitive)
- If Code node errors: Check environment variables are set correctly in n8n Settings
- If Airtable node errors: Check credentials are selected and token is valid
- If Gmail doesn't send: Check Gmail credential is authenticated and has permission to send

---

## NEXT STEPS AFTER ACTIVATION

Once all workflows are running:
1. Test with Billie and Mackenzie test cases
2. Verify book HTML quality and email delivery
3. Implement payment gate for Etsy Order ID validation
4. Deploy form link on Etsy product pages
5. **Phase 2 (future):** Add PDFShift for PDF generation + Gelato integration

---

## REFERENCE: Workflow Logic Summary

**The Pipeline Chain:**
```
WF01 (existing)
  ↓ outputs: Story Generated status
WF02 (Story to Pages)
  ↓ outputs: Prompts Ready status + Page records
WF03 (Image Generation)
  ↓ outputs: Images Complete status + Image records
WF04 (Assembly & Delivery)
  ↓ outputs: Book Sent to Parent status + email sent
  ✅ DONE — parent has HTML preview
```

**Key Dependencies:**
- WF02 requires: ANTHROPIC_API_KEY (Claude API)
- WF03 requires: GEMINI_API_KEY, IMGBB_API_KEY, AIRTABLE_TOKEN
- WF04 requires: Gmail credentials + valid email address in Orders table

---

## CONTACT & SUPPORT

If you get stuck:
1. Check the Validation Checklist above
2. Verify all green checkmarks appear in n8n
3. Check n8n workflow execution logs for specific error messages
4. Review this guide section by section

Good luck! 🚀
