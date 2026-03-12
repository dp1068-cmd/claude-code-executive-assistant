# Poppy.Kids — Workflow Design Report
# Book Completion Pipeline: Story → Images → PDF → Gelato

**Created:** 2026-03-11
**Author:** Claude (analysis of existing system)
**Purpose:** Design the missing 3 workflows to complete the book production pipeline

---

## 1. CURRENT STATE — WHAT EXISTS

### Workflow 01: Personalized Storybook Generator v4 (LIVE)
**ID:** `RY9V5uwD4S6c72c0lP_fi` | Active: Yes | 8 nodes

```
Form Submit → Webhook → Respond to Webhook → Code: Normalise
→ Create Order (Airtable) → HTTP: Generate Story (Claude API)
→ Code: Parse Story → Update Order (Airtable) → Gmail: Notify Parent
```

**What it produces:**
- Order record in Airtable with story text in `generatedStory`
- Illustration briefs (per-page prompts) likely in `illustrationPlan`
- Parent email notification

**What it does NOT do:**
- Does NOT create individual Pages records
- Does NOT generate any images
- Does NOT assemble the book into a PDF
- Does NOT send anything to Gelato

---

## 2. THE GAP — WHAT'S MISSING

Three entire production stages are absent:

| Stage | Status | Airtable evidence |
|-------|--------|------------------|
| Story → individual pages breakdown | ❌ Missing | Pages table is empty |
| Illustration prompt → AI image generation | ❌ Missing | Images table is empty; `characterGoldImageUrl` unused |
| PDF assembly + Gelato delivery | ❌ Missing | `fileUrl`, `illustrationPath` unused |

The existing Airtable schema was designed with these stages in mind. Every field exists. Nothing populates them.

---

## 3. THE CRITICAL CHALLENGE: CHARACTER CONSISTENCY

Before designing the workflows, there is one architectural decision that shapes everything.

**The problem:** A 24-page book requires 24 illustrations of the same child. Standard AI image generation (DALL-E 3, Stability AI) produces different-looking characters each time — even with identical prompts.

**Three approaches to character consistency:**

### Option A: Character Gold Image + Style Lock (RECOMMENDED)
1. Generate one "gold" image of the child on page 1 using the CHARACTER-BIBLE description
2. Store the gold image URL in `characterGoldImageUrl` in Airtable
3. For every subsequent page, use the same detailed character description + "in the same art style as [reference]"
4. Lock art style by including a consistent style token in every prompt: `"watercolour illustration, children's book style, warm palette, soft lines"`

**Pros:** Doable with DALL-E 3 or Stability AI today. No special API needed.
**Cons:** Not pixel-perfect consistency — child looks similar, not identical across pages. Acceptable for children's books.

### Option B: Stability AI + IP-Adapter (Advanced)
Use Stability AI's image-to-image with IP-Adapter to reference the gold image and enforce character appearance.
**Pros:** Much tighter consistency
**Cons:** More complex, extra cost, extra API integration. Harder to set up in n8n.

### Option C: Face-swap post-processing (Complex)
Generate all illustrations, then use a face-consistency tool (e.g., Reactor for Stable Diffusion) to replace faces.
**Pros:** Near-perfect consistency
**Cons:** Requires own GPU server or paid API. Out of scope for now.

**Recommendation: Option A first.** Ship it. The quality will be good enough for initial Etsy validation. Upgrade to Option B when scaling.

---

## 4. IMAGE GENERATION SERVICE

### Options evaluated:

| Service | Cost/image | Quality | n8n Integration | Consistency |
|---------|------------|---------|-----------------|-------------|
| **OpenAI DALL-E 3** | $0.04–$0.08 | Good | Easy (HTTP Request) | Text-based |
| **Stability AI SDXL** | $0.002–$0.01 | Good | Easy (HTTP Request) | Style + Image reference |
| **fal.ai (Flux)** | $0.003–$0.05 | Excellent | Easy (HTTP Request) | Style-based |
| **Ideogram v2** | $0.04 | Good for text | HTTP Request | Style-based |
| Midjourney | N/A | Best | No official API | N/A |

### Recommendation: **OpenAI DALL-E 3**

**Why:**
- Already have Claude API key → OpenAI key is one more credential, widely used
- Simple HTTP Request node in n8n (no SDK needed)
- Child-safe content filtering built in — critical for this product
- Good illustration quality for children's books
- $0.04–$0.08 per image × 24 pages = **$0.96–$1.92 per book in image costs**
- Total AI cost per book: ~$2–4 (Claude story + DALL-E images) vs. $54 sale price

**If consistency becomes an issue after testing:** Switch pages 2–24 to Stability AI with IP-Adapter referencing the DALL-E gold image from page 1.

---

## 5. BOOK ASSEMBLY APPROACH

### The problem
24 images + 24 text blocks need to become a print-ready PDF at Gelato's specifications.

### Gelato's requirements
- File format: PDF
- Book size: dependent on product (e.g., 20×20cm hardcover)
- Resolution: 300 DPI minimum
- Bleed: 3mm on all sides
- Colour profile: CMYK or RGB (Gelato converts)

### Recommended approach: **HTML → PDF via API**

Build a styled HTML template that:
- Places each page image as background or main visual
- Overlays page text in styled font (matching brand: Nunito/DM Serif)
- Includes front cover (title + child's name) and back cover
- Generates via a PDF conversion service

**PDF generation service options:**

| Service | Approach | n8n fit |
|---------|----------|---------|
| **WeasyPrint** (self-hosted) | HTML → PDF | n8n Execute Command or HTTP |
| **PDFShift** | HTML → PDF API | HTTP Request |
| **DocRaptor** | HTML → PDF API | HTTP Request |
| **Browserless.io** | Headless Chrome PDF | HTTP Request |
| **Gotenberg** | Docker-based HTML→PDF | HTTP to local container |

**Recommendation: PDFShift or Gotenberg**
- PDFShift: ~$9/month for 250 PDFs. Simple REST API. n8n HTTP Request node.
- Gotenberg: Free, self-hostable Docker container on Hostinger VPS.

Since Hostinger VPS is already in use for n8n — **Gotenberg (self-hosted) is the best long-term choice.** Zero per-book cost. One-time setup.

---

## 6. THREE NEW WORKFLOWS

### Overview

```
[WF01 - EXISTS] Form → Story → Airtable (generatedStory)
        ↓ (triggers WF02)
[WF02 - NEW] Story → Pages breakdown → Image prompts → Airtable Pages records
        ↓ (triggers WF03)
[WF03 - NEW] Image prompts → DALL-E 3 images → Airtable Images records
        ↓ (triggers WF04)
[WF04 - NEW] Images + Pages → HTML book → PDF → Gelato → Parent email
```

---

### WORKFLOW 02: Story → Pages + Illustration Prompts

**Name:** `02 Story to Pages + Illustration Prompts`
**Trigger:** Airtable record update — when `status` changes to `"Story Generated"` (or poll every 5 minutes for new orders without Pages records)
**Purpose:** Break the story into individual pages. Generate a detailed illustration prompt for each page. Store in Pages table.

**Nodes:**

```
1. Airtable Trigger (or Schedule Poll)
   └─ Watch for Orders where status = "Story Generated"

2. Airtable: Get Order
   └─ Fetch full order record (generatedStory, childName, childAge, gender,
      hairColour, hairStyle, eyeColour, skinTone, distinguishingFeature,
      hasCompanion, companionName, companionType, petName, petType,
      illustrationPlan, illustrationStyle, environment)

3. Code: Parse Pages
   └─ Split generatedStory into individual page objects:
      [{pageNumber: 1, pageText: "...", mustInclude: "..."}]
   └─ Count = 12/18-20/24 depending on age (from pageCount field)

4. HTTP: Generate Illustration Prompts (Claude API)
   └─ Pass CHARACTER-BIBLE + all page texts
   └─ Return: array of {pageNumber, promptFinal} with DALL-E 3 optimised prompts
   └─ Include style lock token in every prompt
   └─ First prompt (page 1) = "character gold image" — full character reveal

5. Code: Combine Pages + Prompts
   └─ Merge pageText array with promptFinal array by pageNumber

6. Airtable: Create Pages Records (loop)
   └─ For each page: create record in Pages table
   └─ Fields: orderID, pageNumber, pageText, promptFinal, mustInclude, status="Prompt Ready"

7. Airtable: Update Order
   └─ status = "Prompts Ready"
   └─ imageQueued = true
```

**Key design note on prompts:**
Each prompt must contain:
- Art style lock: `"children's book watercolour illustration, warm soft palette, gentle lines"`
- Character description (from CHARACTER-BIBLE): hair, eyes, skin, outfit
- Scene: what's happening on this specific page
- Mood: the emotional tone
- What NOT to include (negative): `"text, words, letters, adult content, realistic photography"`

---

### WORKFLOW 03: Image Generation

**Name:** `03 Image Generation`
**Trigger:** Airtable poll — every 5 minutes for orders where `imageQueued = true` AND `imagesStatus != "Complete"`
**Purpose:** Loop through all Pages records for an order, generate one DALL-E 3 image per page, store results.

**Critical constraint:** DALL-E 3 generates one image at a time. 24 pages = 24 sequential API calls. Estimated time: ~2–4 minutes per book.

**Nodes:**

```
1. Schedule Trigger (every 5 min)

2. Airtable: Find Queued Orders
   └─ Filter: imageQueued = true, imagesStatus != "Complete"
   └─ Limit: 1 order at a time (prevent parallel processing conflicts)

3. Airtable: Get Pages for Order
   └─ Filter Pages table: orderID = current order
   └─ Sort by pageNumber ascending

4. Code: Set Loop State
   └─ Prepare iteration: pageIndex = 0, pages array

5. [LOOP START] HTTP: DALL-E 3 Image Generation
   └─ POST https://api.openai.com/v1/images/generations
   └─ model: "dall-e-3"
   └─ prompt: pages[pageIndex].promptFinal
   └─ size: "1024x1024"
   └─ quality: "standard" (or "hd" for final product)
   └─ n: 1

6. Airtable: Create Image Record
   └─ orderID, pageNumber, model="dall-e-3"
   └─ imageUrl = response.data[0].url
   └─ rawResponse = full response JSON
   └─ costEstimate = $0.04 (standard) or $0.08 (hd)

7. Airtable: Update Page Record
   └─ status = "Image Generated"
   └─ imageRecordId = newly created image record ID

8. Code: Increment Loop / Check Done
   └─ pageIndex++
   └─ if pageIndex < pages.length → back to step 5
   └─ else → continue to step 9
   [LOOP END]

9. Airtable: Update Order
   └─ imagesStatus = "Complete"
   └─ imageQueued = false

10. (Optional) HTTP: Trigger WF04
    └─ Call WF04 webhook with orderID
```

**Character gold image strategy:**
- Page 1 prompt is specifically designed as a character establishment shot
- After page 1 image is generated, store its URL in `characterGoldImageUrl` on the Order record
- Pages 2–24 prompts include: `"Consistent character: [detailed description matching page 1]"`

---

### WORKFLOW 04: Book Assembly + Gelato Delivery

**Name:** `04 Book Assembly and Delivery`
**Trigger:** Webhook (called from WF03) OR Airtable poll for orders where `imagesStatus = "Complete"` AND `fileUrl` is empty
**Purpose:** Assemble the book into a print-ready PDF. Upload it. Send to Gelato. Notify parent.

**Nodes:**

```
1. Webhook (or Schedule Trigger)

2. Airtable: Get Full Order
   └─ All fields including storyTitle, childName, dedicationMessage

3. Airtable: Get All Pages (sorted by pageNumber)
   └─ pageNumber, pageText, imageRecordId

4. Airtable: Get All Images
   └─ pageNumber, imageUrl (matched to pages)

5. Code: Build HTML Book Template
   └─ Generate full HTML document with:
      - Front cover (title + child's name + hero image)
      - Page 1–24 (alternating: image page, text page OR combined)
      - Back cover (Poppy.Kids branding + dedication)
   └─ CSS: book dimensions, typography (Nunito/DM Serif), bleed marks

6. HTTP: PDF Generation (Gotenberg or PDFShift)
   └─ POST HTML to PDF service
   └─ Return: PDF binary

7. HTTP: Upload PDF to Cloud Storage
   └─ Upload to Cloudflare R2 / Google Drive / S3
   └─ Get permanent URL

8. Airtable: Update Order
   └─ fileUrl = PDF URL
   └─ illustrationPath = storage path
   └─ status = "PDF Ready"

9. HTTP: Gelato API — Create Print Order
   └─ POST to Gelato API
   └─ Product: hardcover book (correct SKU for page count)
   └─ File: PDF URL
   └─ Shipping: parent's address (from order)
   └─ Note: Gelato API key required

10. Airtable: Update Order
    └─ status = "Sent to Print"
    └─ gelatoOrderId = response.orderId

11. Gmail: Final Confirmation to Parent
    └─ "Your book is being printed!"
    └─ Include: book title, estimated delivery date
    └─ Attach or link: preview of first 3 pages
```

---

## 7. BOOK LAYOUT — PAGE DESIGN DECISION

This is a critical design decision you need to make before WF04 is built.

**Option A: Image page + text page (alternating)**
- Left page: full-bleed illustration
- Right page: text only, white background, styled font
- Total pages: 24 images + 24 text pages = 48 pages printed

**Option B: Combined image + text on one page (most children's books)**
- Each page: illustration takes ~70% of page, text below or overlaid
- Total pages: 24 combined pages
- More like a traditional picture book

**Option C: Mostly image, text in speech bubbles or captions**
- Comic-book style
- More complex HTML template

**Recommendation: Option B** — it's the standard picture book format and uses 24 pages (matching the page count calculation already in the system). This matches what Gelato will price for.

---

## 8. COST MODEL PER BOOK

| Item | Cost | Notes |
|------|------|-------|
| Claude API (story gen) | ~$0.50–1.00 | Haiku/Sonnet for story + illustration prompts |
| DALL-E 3 images × 24 | $0.96–$1.92 | Standard quality; HD = double |
| PDF generation | ~$0.04 | Gotenberg = free; PDFShift = $0.036/page |
| Cloud storage | ~$0.01 | Negligible |
| Gelato print + shipping | ~$17–30 | Hardcover, NZ shipping |
| **Total cost** | **~$19–33** | |
| **Sale price** | **$54.00** | |
| **Gross margin** | **~$21–35** | **39–65% margin** |

---

## 9. WHAT I NEED FROM YOU BEFORE BUILDING

Before I build these workflows, I need your decisions on:

| # | Decision | Options | My Recommendation |
|---|----------|---------|-------------------|
| 1 | **Book page layout** | A: separate pages / B: combined / C: comic | **B (combined)** |
| 2 | **Image generation service** | DALL-E 3 / Stability AI / fal.ai | **DALL-E 3** |
| 3 | **Image quality** | Standard ($0.04) / HD ($0.08) | **HD for final product** |
| 4 | **PDF service** | Gotenberg (self-hosted) / PDFShift ($9/mo) | **Gotenberg** |
| 5 | **Workflow trigger method** | Airtable polling / webhook chaining | **Webhook chaining** |
| 6 | **Gelato integration** | Now or later? | **Build hook now, activate later** |

---

## 10. IMPLEMENTATION ORDER

Once you approve the decisions above:

**Phase 1 (WF02 — fastest win):**
- Build story-to-pages parser
- Build illustration prompt generator
- Validate output with a test order (use Billie or Mackenzie test cases)

**Phase 2 (WF03 — image generation):**
- Set up OpenAI API key in n8n credentials
- Build image generation loop
- Test with 1 page first, then 24
- Validate character consistency across pages

**Phase 3 (WF04 — book assembly):**
- Design HTML book template (this is the most work)
- Set up Gotenberg on Hostinger
- Test PDF output and quality
- Integrate Gelato API
- End-to-end test with real order

**Total estimate:** Phase 1 = 1 session. Phase 2 = 1 session. Phase 3 = 2 sessions.

---

## 11. RISKS AND MITIGATIONS

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| Character inconsistency across 24 pages | High | Use gold image + detailed description lock. Upgrade to IP-Adapter if needed. |
| DALL-E 3 content filter triggering | Low | Children's book prompts are safe by default; add safety language to prompts |
| WF03 timeout (24 images, ~4 min) | Medium | n8n handles long workflows; split into sub-workflows if needed |
| Gotenberg setup complexity | Low | Docker container, well-documented |
| Gelato API integration | Medium | Test in sandbox first; Gelato has good docs |
| PDF print quality | Medium | Test physical print before selling |

---

## 12. WHAT YOU NEED TO BUY / SET UP

| Item | Status | Action |
|------|--------|--------|
| OpenAI API key | Unknown | Create at platform.openai.com if not done |
| Gelato API key | Unknown | Get from gelato.com developer portal |
| Gotenberg Docker | Not set up | Deploy on Hostinger VPS (30 min setup) |
| Cloud storage (R2 or S3) | Unknown | Cloudflare R2 is cheapest for this use case |

---

*This report was generated by analysing the live n8n workflow, Airtable schema, and project files. Ready to build immediately upon your decisions in Section 9.*
