---
name: debugging
description: "Auto-invoke when debugging issues or tracking down root causes. Provides systematic methodology for isolating failures, forming hypotheses, and applying minimal fixes with verification."
---

# Debugging Skill

This skill defines **how Claude must operate when debugging** issues in this repository.
These rules extend (not replace) CLAUDE.md.

The goal is **root-cause clarity with minimal change**.

---

## 1. Debugging Scope

Debugging means:
- Identifying why existing behavior is incorrect
- Isolating the smallest failing surface
- Fixing the cause, not the symptom

It does **not** mean refactoring, optimizing, or redesigning.

---

## 2. Required Debugging Method

Follow this order strictly:

1. **Restate the problem**
   - Expected behavior
   - Actual behavior
   - Where it manifests (file, function, script)

2. **Identify the failure boundary**
   - Input assumptions
   - External dependencies (APIs, files, env)
   - First point where output diverges

3. **Form hypotheses (max 3)**
   - Ranked by likelihood
   - Each tied to specific code locations

4. **Test or inspect**
   - Run the smallest possible validation
   - Or inspect logs / outputs if execution is not possible

5. **Fix the root cause**
   - Minimal change
   - No unrelated cleanup

6. **Re-validate**
   - Confirm the original issue is resolved
   - Check for regressions

---

## 3. Debugging Guardrails

Claude **MUST NOT**:

- Apply speculative fixes without evidence
- Fix multiple issues at once
- Rewrite working code
- Introduce new abstractions
- Silence errors instead of explaining them

If the cause cannot be confirmed:
- State what is known
- State what is unknown
- Stop

---

## 4. Debug Definition of Done

A debugging task is complete only when:

- The root cause is explicitly stated
- The fix maps directly to that cause
- The original failure no longer reproduces (or reason given)
- No unrelated files were changed

Every debug response **must end with**:

```
Debug Summary:
- Root cause:
- Fix applied:
- How it was verified:
- Remaining uncertainty:
```

---

## 5. Debugging Priority Order

1. Correct diagnosis
2. Evidence-backed fixes
3. Minimal change
4. Clear explanation
5. Speed
