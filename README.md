# Claude Code – n8n Workflow Repository

This repository contains **n8n workflows and supporting assets** managed with the help of **Claude Code**.

The goal of this repo is to:
- Safely evolve complex n8n workflows
- Avoid silent breakage from accidental JSON changes
- Keep reasoning, debugging, auditing, and refactoring clearly separated

This is a **workflow-as-data** repository. The JSON files are the source of truth.

---

## Repository Structure

```
.
├─ Stocks/
│  ├─ Airtable/        # Airtable schemas, mappings, or notes
│  ├─ Files/           # Supporting files used by workflows
│  └─ Workflows/       # n8n workflow JSON exports (source of truth)
│     ├─ Signal Scanner.json
│     ├─ Stock Scout.json
│     └─ Trade Tracker.json
│
├─ tools/              # Helper scripts or utilities (non-n8n)
├─ workflows/          # Additional workflow-related docs or examples
│  └─ README.md
│
├─ CLAUDE.md           # Default Claude Code rules (read first)
├─ CLAUDE-debug.md     # Debugging-only rules (root cause fixes)
├─ CLAUDE-audit.md     # Audit/review rules (no changes unless asked)
├─ CLAUDE-refactor.md  # Refactor rules (opt-in, no behavior change)
│
├─ .env.example        # Example environment variables (never commit secrets)
├─ .gitignore
└─ README.md           # You are here
```

---

## How to Work With This Repo

### 1. Default changes (most work)
Use **CLAUDE.md** only.

Typical use cases:
- Small workflow edits
- Node configuration changes
- Adding or adjusting logic
- Updating mappings or comments

**Prompt to use:**
```
Follow the repo rules in CLAUDE.md strictly. First read CLAUDE.md, then proceed. Do not guess. End with the required Summary block.
```

---

### 2. Debugging broken or incorrect workflows
Use **CLAUDE.md + CLAUDE-debug.md**.

Typical use cases:
- Workflow fails or errors
- Wrong output
- Items/binary mismatch
- Expressions not behaving as expected

**Prompt to use:**
```
Follow CLAUDE.md + CLAUDE-debug.md strictly. Use the Required Debugging Method. End with the Debug Summary block.
```

---

### 3. Auditing workflows or logic
Use **CLAUDE.md + CLAUDE-audit.md**.

Typical use cases:
- Validate correctness
- Check data quality
- Identify risks or assumptions
- Review workflow design

**Prompt to use:**
```
Follow CLAUDE.md + CLAUDE-audit.md strictly. Do not change code. Produce the Audit Summary block.
```

---

### 4. Refactoring (opt-in only)
Use **CLAUDE.md + CLAUDE-refactor.md**.

Typical use cases:
- Improve readability
- Reduce duplication
- Clarify structure or naming
- Cleanup without changing behavior

**Prompt to use:**
```
Follow CLAUDE.md + CLAUDE-refactor.md strictly. Preserve behavior exactly. End with the Refactor Summary block.
```

---

## Important n8n Notes

- Workflow JSON files are **fragile**
- Node IDs, expressions, credentials, and webhook configs must be preserved
- Do not beautify or reorder JSON unless explicitly requested
- Many changes cannot be fully verified without running n8n — this must be stated

See the **n8n Safety Appendix** in `CLAUDE.md` for mandatory rules.

---

## What This Repo Is NOT

- It is not a compiled application
- It does not have a build step
- It does not auto-run tests
- It does not store secrets

Execution and validation happen **inside n8n**, not here.

---

## Guiding Principles

1. Correctness over speed
2. Minimal change over refactors
3. Explicit verification over assumptions
4. Separation of modes (build / debug / audit / refactor)
5. Clarity for future-you

---

## Getting Started (Quick)

1. Read `CLAUDE.md`
2. Choose the correct mode (default / debug / audit / refactor)
3. Use the matching prompt
4. Review diffs carefully before importing into n8n

---

## Final Note

This setup is intentionally conservative.

It is designed to protect **long-lived, high-value workflows** where silent errors are costly.

If something is unclear:
- Stop
- Ask
- Do not guess
