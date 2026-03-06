---
name: age-appropriate-writing
description: "Auto-invoke when generating story content for children. Ensures vocabulary, sentence length, page count, and pacing match the child's developmental stage from age 1–10."
---

# Skill: Age-Appropriate Writing

**Project:** Storybook Orders — Personalized Children's Stories

---

## What This Skill Covers

How vocabulary, sentence length, page count, and pacing should change based on the
child's age. Load this file when working on prompt tuning or reviewing story output
for vocabulary and length issues.

---

## The Age-to-Writing Table

This is the authoritative reference:

| Age | Sentences/Page | Vocabulary | Page Count | Pacing |
|-----|----------------|------------|------------|--------|
| 1–2 | 1–2 | Single words, phrases, sounds | 12–16 | Very slow, repetitive, soothing |
| 3–4 | 2–3 | Simple sentences, known words | 18–20 | Slow, with gentle repetition |
| 5–6 | 3–4 | Age-appropriate prose, a few new words | 22–24 | Moderate, clear cause/effect |
| 7–8 | 4–5 | Rich vocabulary, descriptive | 24 | Varied, some complexity |
| 9–10 | 5–6 | Descriptive, multi-clause | 24 | Faster, subplot OK |

`sentencesPerPage` and `vocabularyLevel` are computed by Build Story Context node
from `childAge` and passed to the agent. Do not override them in prompts.

---

## What "Age-Appropriate" Actually Means

### Ages 1–3
- Rhyme and rhythm matter more than plot
- Repeat key phrases (children love anticipating the repeat)
- Simple, warm, sensory: soft, warm, cozy, quiet
- No complex emotions — comfort and safety only
- Resolution = sleep, cuddles, home

### Ages 4–5
- Simple story arc: go out → encounter something → come home safely
- Child can have a small problem and solve it with help
- Introduce 1–2 new vocabulary words maximum
- Emotional content: happy, excited, a little scared but safe
- `whatLightsThemUp` should drive the middle section

### Ages 6–7
- Child protagonist can solve problems independently
- Cause and effect is understood and satisfying
- Mild conflict is OK (getting lost, feeling left out, being nervous)
- Character growth within the story is appropriate
- Can handle gentle suspense — resolved within 2–3 pages

### Ages 8–10
- Inner thoughts and self-reflection are appropriate
- Multiple-step problems with non-obvious solutions
- Friends and social dynamics can feature
- Longer sentences with subordinate clauses
- Can end with the child having genuinely changed or learned something

---

## Bedtime Story Pacing (All Ages)

Regardless of age, bedtime stories have a specific arc:

```
Pages 1–6:   Child is active, energetic — this is NOW
Pages 7–12:  World begins to slow down — evening, animals settling
Pages 13–18: Child starts winding down — tired but content
Pages 19–22: Home, warmth, familiar — everything is safe
Pages 23–24: Sleep. Peace. Loved.
```

Each spread should be measurably calmer than the last. By page 20, sentence
length should be at the short end of the age range, and sensory words should
be tactile and warm (soft, cozy, warm, quiet, still).

---

## Adventure Story Pacing (All Ages)

```
Pages 1–3:   Setup — ordinary world, child's special skill established
Pages 4–8:   Call to adventure — something is needed or discovered
Pages 9–16:  Journey — challenges that match the child's traits
Pages 17–20: Climax — child uses their specific ability/quality to succeed
Pages 21–22: Resolution — the thing is achieved
Pages 23–24: Return — back safe, slightly changed, triumph celebrated
```

---

## Problem-Solving Story Pacing (All Ages)

```
Pages 1–4:   The challenge is introduced (matches challengeType field)
Pages 5–10:  Child tries to understand or face it
Pages 11–16: Attempt(s) — with small setbacks appropriate to age
Pages 17–20: Breakthrough — child's specific trait is the key
Pages 21–22: Resolution — challenge is addressed (not magically erased)
Pages 23–24: New normal — child feels capable
```

---

## Vocabulary Checklist

Before approving a story, scan for age-mismatched words:

**Too advanced for under-5:** contemplated, realization, magnificent, reluctant,
cascade, phenomenon, perplexed

**Borderline for 5–7 (use sparingly):** discovered, adventure, enormous, determined,
excited, wondered, mysterious

**Safe for all ages:** soft, warm, cozy, happy, safe, bright, friend, home, love,
together, smile, laugh, night, dream, sleep

---

## Page Count Compliance

The `Split Story + Illustrations` node expects exactly 24 `PAGE N:` blocks.
For younger ages (1–4) where the spec says fewer pages:
- The prompt must still produce 24 blocks (for PDF layout compatibility)
- BUT pages for young ages should be shorter (1–2 sentences)
- Do not reduce page count — adjust sentence count and vocabulary instead

This is a technical constraint of the PDF/print format. Always output 24 pages.
