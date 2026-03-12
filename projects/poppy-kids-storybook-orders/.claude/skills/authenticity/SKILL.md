---
name: authenticity
description: "Auto-invoke when generating story content or illustration briefs. Ensures all story details come exclusively from form data — no invented characters, companions, pets, or personal details."
---

# Skill: Authenticity

**Project:** Poppy.Kids Storybook Orders
**Used by:** Story Generator pipeline, Claude API prompts, illustration briefs

---

## The Golden Rule

**Every detail in the story must come from the form. Nothing is invented.**

If the parent didn't provide it, it doesn't exist in the story.

---

## Form Field → Story Mapping

| Form Field | How It's Used in Story |
|-----------|------------------------|
| Child's First Name | Protagonist name — used exactly as provided |
| Birth Month/Year | Drives age calculation → page count + vocabulary level |
| Girl/Boy | Pronoun and presentation throughout |
| Photo (or written description) | Character appearance → illustration briefs |
| What lights them up (checkboxes) | Adventure theme and setting elements |
| Challenge to overcome (radio) | Story's central conflict |
| Where they live (radio) | Setting type (city/suburban/rural/beach/farm) |
| Town/area (optional) | May appear in narration if provided |
| Companion Yes/No | Whether a companion appears in the story |
| Companion Name/Type | Who the companion is (only if Yes) |
| Book Dedication Message | Verbatim in dedication page |

---

## Companion and Pet Rules (CRITICAL)

**Companions and pets appear ONLY when the form explicitly says Yes.**

- `hasCompanion = "Yes"` → companion appears in story
- `hasCompanion = "No"` → no companion, no exceptions
- `hasPet = "Yes"` → pet appears in story
- `hasPet = "No"` → no pet, no exceptions

**Known field name bug (isPet check):**
The form sends `'Favourite Pet'` not `'Pet'` for the companion type field. Always check both:
```javascript
const isPet = compType === 'Pet' || compType === 'Favourite Pet';
```

**Never:** Invent a pet or companion because it "would be cute." If the parent didn't include one, don't add one.

---

## Name Usage Rules

- Use the child's exact name as spelled on the form — no nicknames, no variations
- Check possessives: "Emma's" — standard apostrophe-s for names not ending in S
- For names ending in S (e.g., James): "James's" is acceptable — pick one and stay consistent
- Name frequency: use name naturally, not every sentence — "she/he" pronouns fill the gaps
- Never misspell the child's name. It's the most visible error a parent will notice.

---

## What "No Invented Details" Means

**Prohibited:**
- Adding a sibling the form didn't mention
- Giving the child a pet the parent didn't provide
- Inventing a friend character
- Making up a specific street, school, or house
- Assigning a hobby or interest not on the form

**Allowed:**
- Generic setting details (the park, the forest, the sky)
- Weather and atmosphere
- Story-world elements (the magic door, the friendly cloud)
- Any detail the child's photo visually suggests about their appearance

---

## Pre-Submission Authenticity Check

- [ ] Every named character came from the form
- [ ] Companion appears only if hasCompanion = Yes
- [ ] Pet appears only if hasPet = Yes (checked both 'Pet' and 'Favourite Pet' field values)
- [ ] Child's name spelled exactly as provided
- [ ] No personal details beyond what the parent provided
- [ ] Town/area only mentioned if the optional field was filled in
