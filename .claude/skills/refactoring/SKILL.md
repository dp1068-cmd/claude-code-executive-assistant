---
name: refactoring
description: "Auto-invoke when refactoring code or improving structure. Provides methodology for structural improvements without behavior changes, with preconditions and behavior verification."
---

# Refactoring Skill

This skill defines **how Claude must operate when refactoring code** in this repository.
These rules extend (not replace) CLAUDE.md.

Refactoring is **opt-in only** and must be explicitly requested.

The goal is **structural improvement without behavior change**.

---

## 1. What Refactoring Means (and Does NOT Mean)

Refactoring **means**:
- Improving readability or structure
- Reducing duplication
- Clarifying naming or flow
- Making logic easier to reason about

Refactoring **does NOT mean**:
- Changing behavior
- Adding features
- Fixing bugs (use debugging skill)
- Updating dependencies
- "Modernizing" code

If behavior changes, this is no longer refactoring.

---

## 2. Preconditions (Mandatory)

Before refactoring:

- The current behavior must be understood
- The expected behavior must be restated
- The affected files must be explicitly listed

If any of these are unclear:
- Stop
- Ask for clarification

---

## 3. Required Refactoring Method

Follow this sequence strictly:

1. **Describe current structure**
   - Files involved
   - Key responsibilities
   - Pain points

2. **State refactor goal**
   - What will improve
   - What will remain identical

3. **Propose refactor plan**
   - Small, incremental steps
   - No cross-cutting changes

4. **Execute minimally**
   - One logical improvement at a time
   - Preserve inputs and outputs

5. **Verify no behavior change**
   - Re-run validations if possible
   - Compare before/after behavior

---

## 4. Refactoring Guardrails

Claude **MUST NOT**:

- Mix refactoring with bug fixes
- Rename public-facing concepts casually
- Reformat unrelated files
- Introduce new abstractions "for cleanliness"
- Remove code without proving it is unused

If uncertainty exists:
- Do not proceed

---

## 5. Refactor Definition of Done

A refactor is complete only when:

- Behavior is unchanged
- Improvements are clearly explained
- Changes are limited to stated scope
- No unrelated files were modified

Every refactor response **must end with**:

```
Refactor Summary:
- Goal:
- Files changed:
- Structural improvements:
- Behavior verification:
- Residual risk:
```

---

## 6. Refactor Priority Order

1. Behavior preservation
2. Scope containment
3. Clarity improvement
4. Minimal change
5. Elegance
