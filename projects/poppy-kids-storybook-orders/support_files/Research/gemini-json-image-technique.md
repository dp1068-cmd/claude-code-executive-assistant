# Gemini JSON Image Technique — Research Note

**Source:** YouTube video transcript (shared 2026-03-12)
**Topic:** Using JSON to extract and replicate image "DNA" in Google Gemini (Imagen model)
**Relevance:** Solves the character consistency problem in Poppy.Kids book illustration pipeline

---

## VIDEO TRANSCRIPT (VERBATIM)

Stop guessing when you edit AI images. If you're tired of ruining a great picture just to fix one tiny detail, I'm going to show you a hidden JSON trick. This gives you perfect control over every element while keeping your style 100% consistent. Today, we're using Google's Gemini and its upgraded Nano Banana 2 model to show you exactly how it works.

**Extracting Your Image's DNA - JSON**

First, upload an image. In the prompt box, type "extract all the information from this image and convert it into structured JSON." Send. You'll see that Gemini translates the entire image into code. Inside that JSON, you'll find the style, colors, objects, and even the spatial structure of the image. This is basically the image's DNA.

**Changing Colors and Objects with JSON**

Upload the same image again. Then type "modify the image based on the following JSON data." Click the copy button on the JSON block. Paste it after your prompt. And now you're essentially filling in the blanks. For example, if I want to change a black lounge chair to red, I just find "lounge chair" in the JSON, locate the property that says "black," and change it to "red." Select "create images," hit submit, and just like that, the color updates instantly. The overall structure stays completely intact.

**Replicating Photography Styles**

Once you truly understand JSON, you can take this to a whole new level. For example, I really love the style of this portrait photo. All I have to do is upload the image and type "describe the photography techniques in this image in JSON format." Within seconds, it generates a complete JSON prompt, including lighting, composition, color palette, optics, focus, and post-processing. Basically breaking down every photography technique used in that image.

Now, here's where it gets really powerful. Upload your own photos, ideally two or three from different angles, so the AI can better recognize your face, and then type "generate a photo of this person based on the following JSON file." Paste in the photography JSON you just generated. Go to tools and select "create image." Hit submit and instantly it recreates your photo in that exact same style.

**Edit JSON prompts using Gemini**

Now, what if you want to tweak something more specific like the outfit, but you're not sure how to edit the JSON yourself? No problem. Just let Gemini handle it. Type "add a suit and a red shirt to this person in the JSON prompt." Then paste your previous JSON underneath. To keep everything consistent, download the newly generated image and upload it again. Hit submit. Within seconds, the outfit changes and everything else stays perfectly consistent.

**Precision Editing with Brush & Text Tools**

Besides using JSON, Gemini also comes with built-in brush and text tools that let you edit images with incredible precision. Just upload your image and click on it. You'll see the brush tool and the text tool right away. First, I'll select the brush and draw an arrow. Then, using the text tool, I'll type "turn the couch red." Next, I'll draw another arrow pointing to the chair and type "put a teddy bear on the chair." In the top right corner, you'll find undo and redo buttons so you can easily tweak or refine your instructions. Once you're finished, click done and wait a few seconds. The image updates automatically. Everything changes exactly as requested.

**Resize images to any aspect ratio**

I'm going to upload a 16:9 image. Then I'll just type "aspect ratio 9:16" and done. It instantly switches to vertical. Now let's change it again. This time to 1:1. Done. We can even push it further. Try 21:9. And just like that, you can freely adjust the aspect ratio to whatever you need.

**Extend images with AI outpainting**

AI outpainting: I'll upload the image we just generated and type "generate a full body image of this person wearing jeans and holding a briefcase, 9:16 aspect ratio." Now it extends the image into a full body shot.

**Upscale images to 4K**

You can also improve the image quality. For example, if your image looks blurry, just upload it and type "upscale this image to 4K" and that's it. The AI automatically enhances the resolution.

---

## KEY TECHNIQUES EXTRACTED

### Technique 1: JSON DNA Extraction
```
Prompt: "Extract all the information from this image and convert it into structured JSON"
```
- Returns: style, colours, objects, spatial structure
- The JSON is the "DNA" of the image — every property that defines it

### Technique 2: JSON-Based Modification
```
Prompt: "Modify the image based on the following JSON data: [paste JSON]"
```
- Edit individual properties in the JSON (e.g., colour: "black" → "red")
- Rest of image stays completely intact
- Surgical, non-destructive editing

### Technique 3: Style DNA Capture
```
Prompt: "Describe the photography/illustration techniques in this image in JSON format"
```
- Returns: lighting, composition, colour palette, optics, focus, post-processing
- Can then apply this style to a different subject

### Technique 4: Character + Style Merge
```
Prompt: "Generate a photo of this person based on the following JSON file: [paste style JSON]"
```
- Upload 2-3 photos of the person from different angles
- Apply a pre-captured style JSON
- Result: same person, new style, consistent

### Technique 5: Iterative JSON Modification (via Gemini)
```
Prompt: "Add [change] to this person in the JSON prompt: [paste JSON]"
```
- Let Gemini modify the JSON for you
- Download new image → upload again → continue editing
- Maintains full consistency across iterations

---

## APPLICATION TO POPPY.KIDS ILLUSTRATION PIPELINE

### The Problem This Solves
The biggest risk in generating 24 illustrations of the same child is character inconsistency — the child looking different on every page. The JSON technique solves this.

### How to Apply It

**Step 1: Generate the Character Gold Image (Page 1)**
- Generate the first illustration using the child's CHARACTER-BIBLE description
- This becomes the "gold standard" for all subsequent pages

**Step 2: Extract the Image JSON DNA**
Call Gemini API:
```
"Extract all the information from this image and convert it into structured JSON"
```
Store the resulting JSON in Airtable → new field: `characterJsonDna`

**Step 3: Generate Each Subsequent Page Using JSON**
For every page 2–24, call Gemini:
```
"Modify the image based on the following JSON data.
Change the scene to: [page scene description].
Keep the character identical.
JSON: [characterJsonDna]"
```

**Result:** Every page uses the exact same character DNA. Only the scene changes. Character remains visually consistent across all 24 pages.

### Workflow Integration

This changes **WF03 (Image Generation)** significantly:

```
Page 1:
  → Generate gold image (Gemini: text-to-image with CHARACTER-BIBLE)
  → Extract JSON DNA (Gemini: image → JSON)
  → Store JSON in Airtable (characterJsonDna field)
  → Store image URL (characterGoldImageUrl field)

Pages 2–24 (loop):
  → Fetch characterJsonDna from Airtable
  → Modify JSON: inject page scene from Pages record
  → Generate image (Gemini: JSON-modified image generation)
  → Store image URL in Images record
```

### n8n Implementation
Both the DNA extraction and the JSON-modified generation can be done via HTTP Request nodes to the Gemini API:
- API endpoint: `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash-exp:generateContent`
- Or the Imagen-specific endpoint when image output is needed
- Gemini API key: create at aistudio.google.com (free tier available)

### Aspect Ratio Note
The video shows Gemini can switch aspect ratios on command. Children's books typically use square (1:1) or portrait (2:3) format. This is relevant for the PDF assembly stage — images can be generated at exactly the right ratio for the page layout.

---

## REVISED IMAGE SERVICE RECOMMENDATION

This technique shifts the image generation recommendation from **DALL-E 3** to **Gemini (Imagen)**:

| Aspect | DALL-E 3 (original plan) | Gemini + JSON (new plan) |
|--------|--------------------------|--------------------------|
| Character consistency | Text-based only (moderate) | JSON DNA (high) |
| Style consistency | Style token in prompt | Locked via JSON |
| API complexity | Simple | Moderate (2 calls for pages 2-24) |
| Cost | $0.04-0.08/image | Similar or lower |
| Integration in n8n | HTTP Request | HTTP Request |
| Editing capability | Regenerate only | Surgical JSON edits |

**New recommendation: Gemini (Imagen model) with JSON DNA technique**

---

## ACTION ITEMS

- [ ] Identify exact Gemini model name ("Nano Banana 2" = likely Gemini 2.0 Flash Experimental or Imagen 3)
- [ ] Test JSON DNA extraction with a sample illustration
- [ ] Design the JSON DNA storage field in Airtable (characterJsonDna - text/long text field)
- [ ] Update WORKFLOW-DESIGN-REPORT.md WF03 section to reflect this approach
- [ ] Investigate Gemini API pricing for image generation
- [ ] Test: does Gemini maintain children's illustration style through JSON edits?

---

*Saved: 2026-03-12*
*Related files: WORKFLOW-DESIGN-REPORT.md*
