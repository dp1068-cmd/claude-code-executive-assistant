---
name: illustration-prompts
description: "Auto-invoke when generating illustration briefs or image prompts. Ensures character appearance is locked from the photo, and each page brief is structured and consistent."
---

# Skill: Illustration Prompts

**Project:** Poppy.Kids Storybook Orders
**Used by:** Illustration Brief pipeline (ILLUSTRATION-BRIEF Claude API prompt)

---

## Character Appearance Lock

The child's appearance in ALL illustrations must come from their photo or written description. This is locked at the start and never varies.

**Character reference format (set once, use every page):**
```
CHARACTER REFERENCE — [Child's Name]:
- Hair: [color, length, texture from photo]
- Eyes: [color if visible]
- Skin tone: [description]
- Build: [e.g., small and slight / sturdy / tall for their age]
- Typical expression: [e.g., bright grin / curious look / determined frown]
- Any notable features: [freckles, glasses, distinctive clothing style if applicable]
```

This block is prepended to every illustration brief. Consistency is non-negotiable — the child must look the same on every page.

---

## Per-Page Brief Structure

Each page brief must contain these six elements:

```
PAGE [N]:
Scene: [What is happening — one sentence, action-focused]
Setting: [Where — be specific: inside/outside, time of day, key environment features]
Character(s): [Who is in frame — child + companion/pet if applicable]
Mood/Tone: [The emotional feel — e.g., tense and shadowy / warm and golden / exciting and kinetic]
Key detail: [The single most important visual element the illustrator must capture]
Style note: [Any deviation from the standard style — e.g., "wider establishing shot" or "close-up on hands"]
```

---

## Consistency Rules Across All Pages

- Same character appearance every page (use CHARACTER REFERENCE)
- Same art style throughout — do not switch between styles mid-book
- Colour palette should stay within the book's emotional tone
- Backgrounds evolve with the story but maintain geographic/setting consistency
- If a companion or pet appears on page 3, they look the same on page 15

---

## Age-Appropriate Visual Tone

| Age | Visual Tone |
|-----|-------------|
| 1–2 years | Bold, simple shapes. High contrast. Large faces. Minimal background detail. |
| 3–4 years | Warm, colourful. Expressive characters. Simple but recognisable settings. |
| 5+ years | Richer detail. Dynamic compositions. More complex scenes with depth. |

---

## Pre-Submission Check

- [ ] CHARACTER REFERENCE block defined and consistent with photo/description
- [ ] Every page has all six elements (Scene, Setting, Characters, Mood, Key detail, Style note)
- [ ] No characters appear who weren't in the form (no invented friends)
- [ ] Pet/companion only appear if form says Yes
- [ ] Page count matches age bracket
- [ ] Visual tone appropriate for child's age
