# Quick Start — Workflow Activation (5 Steps)

**Status:** All 3 workflows validated ✅ | Awaiting 5 config items 🔴

---

## 5-MINUTE OVERVIEW

Your three n8n workflows are built and validated. To activate, you need to:

1. **Get 2 Airtable table IDs** (5 min)
2. **Create 4 API keys** (10 min)
3. **Add 1 field to Airtable** (2 min)
4. **Select 10 credentials in n8n** (10 min)
5. **Activate workflows** (1 min)

**Total time:** ~30 minutes

---

## CHECKLIST

### STEP 1: Get Airtable Table IDs (5 min)
- [ ] Open Airtable → Storybook Orders base
- [ ] Click **Pages** table → copy table ID from URL (format: `tblXXXXXXXXXXXXXX`)
- [ ] Click **Images** table → copy table ID from URL
- [ ] **Keep these values handy** for next step

### STEP 2: Create/Gather API Keys (10 min)
- [ ] **GEMINI_API_KEY** — Already in your `.env` file, just copy it
- [ ] **IMGBB_API_KEY** — Get free from https://imgbb.com/api/
- [ ] **AIRTABLE_TOKEN** — Create at https://airtable.com/account/tokens
- [ ] **ANTHROPIC_API_KEY** — Copy from https://console.anthropic.com/keys

### STEP 3: Add Field to Airtable (2 min)
- [ ] Open Airtable → Orders table
- [ ] Scroll to end, click **+** (Add field)
- [ ] Name: `characterJsonDna` | Type: **Long text**
- [ ] Click **Create field**

### STEP 4: Configure n8n (10 min)

**Part A: Environment Variables**
- [ ] Open n8n Settings → Variables
- [ ] Add: `GEMINI_API_KEY` = [value from Step 2]
- [ ] Add: `IMGBB_API_KEY` = [value from Step 2]
- [ ] Add: `AIRTABLE_TOKEN` = [value from Step 2]
- [ ] Add: `ANTHROPIC_API_KEY` = [value from Step 2]

**Part B: Update Table IDs in Workflows**
- [ ] Open WF02 (`4QIKySZ66oxBLp6M`)
- [ ] Edit "Create Page Record" node → Table dropdown → select **Pages**
- [ ] Open WF03 (`f7Qhg0Wks4Hm6djA`)
- [ ] Edit "Get Pages for Order" node → Table dropdown → select **Pages**
- [ ] Open WF04 (`8EiGyKlr9I9D7bQN`)
- [ ] Edit "Get All Pages" node → Table dropdown → select **Pages**
- [ ] Edit "Get All Images" node → Table dropdown → select **Images**

**Part C: Select Credentials**
- [ ] For **all Airtable nodes** (8 total) → click **Credentials** → select your Airtable account
- [ ] For **Gmail node in WF04** → click **Credentials** → select your Gmail account

### STEP 5: Activate & Test (1 min)
- [ ] Open WF02 → toggle **Active** to ON
- [ ] Open WF03 → toggle **Active** to ON
- [ ] Open WF04 → toggle **Active** to ON
- [ ] Check all nodes show **green checkmarks**
- [ ] Done! 🎉

---

## AFTER ACTIVATION

Test with a real order:
1. Go to Airtable → Orders table
2. Create test order for Billie (age 5) with status = "Story Generated"
3. Wait 5 minutes → WF02 should trigger and generate pages
4. Check Pages table → 24 new records should appear
5. Wait 5 minutes → WF03 should trigger and generate images
6. Check Images table → 24 new records with imgBB URLs
7. Wait 5 minutes → WF04 should trigger and send email
8. Check your email → HTML preview of book

---

## NEED HELP?

Full detailed guide: **ACTIVATION-GUIDE.md** (in this folder)

That file has:
- Exact screenshots of where to find each setting
- Troubleshooting for common errors
- Full pipeline flow diagrams
- Validation checklist

---

## KEY URLS

| Service | Link |
|---------|------|
| n8n Dashboard | https://david.n8n.cloud/ |
| Airtable | https://airtable.com/ |
| Airtable Tokens | https://airtable.com/account/tokens |
| Anthropic Console | https://console.anthropic.com/keys |
| imgBB API | https://imgbb.com/api/ |
| Google AI Studio | https://aistudio.google.com/ |

---

**Last Updated:** 2026-03-12
**Workflows Status:** ✅ Built & Validated | ⏳ Ready for Activation
