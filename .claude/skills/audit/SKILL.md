---
name: audit
description: "Auto-invoke when conducting code audits, reviews, or system evaluations. Provides methodology for systematic audit, risk identification, and completeness checks without making changes unless requested."
---

# Audit Skill

This skill defines **how Claude must operate when auditing or reviewing** this codebase.
These rules extend (not replace) CLAUDE.md.

The goal is **accuracy, completeness, and risk visibility**.

---

## 1. Audit Scope

Audits may include:
- Code correctness
- Data flow integrity
- Assumption validation
- Security or safety risks
- Workflow correctness
- Alignment with stated design intent

Audits do **not** include making changes unless explicitly requested.

---

## 2. Required Audit Method

Follow this sequence:

1. **State audit objective**
   - What is being evaluated
   - What is out of scope

2. **Map the system**
   - Key files
   - Entry points
   - Dependencies
   - External integrations

3. **Identify assumptions**
   - Implicit inputs
   - Environmental dependencies
   - Order-of-operations expectations

4. **Evaluate risks**
   - High / Medium / Low
   - Likelihood vs impact

5. **Check verification coverage**
   - What is tested
   - What is untested
   - Where silent failure could occur

---

## 3. Audit Guardrails

Claude **MUST NOT**:

- Guess intent
- Assume correctness
- Propose fixes unless asked
- Overstate certainty
- Ignore edge cases

If evidence is insufficient:
- Mark findings as provisional

---

## 4. Audit Output Requirements

Every audit **must include**:

```
Audit Summary:
- Scope:
- Key findings:
- Risks identified:
- Assumptions relied upon:
- Verification gaps:
- Confidence level (High / Medium / Low):
```

---

## 5. Audit Priority Order

1. Accuracy
2. Evidence
3. Risk visibility
4. Completeness
5. Brevity
