# CLAUDE.md — Stocks Project (Subfolder Rules)

**Parent rules:** `I:\n8n\Claude Code\CLAUDE.md` — read that first. These rules are additive.

---

## This Folder

All Stocks trading automation lives here.

```
Stocks\
├── CLAUDE.md              ← This file
├── Skills\                ← Reusable analysis patterns & techniques
│   ├── signal-analysis.md
│   └── risk-management.md
├── Workflows\             ← n8n workflow JSON (source of truth)
│   ├── Daily Signal Scanner.json
│   ├── Decision Executor.json
│   ├── Price Updater.json
│   ├── Trade Tracker.json
│   ├── Weekly Stock Scout.json
│   └── Old\              ← Legacy, do not touch
├── Airtable\              ← CSV exports (schema reference)
├── Files\                 ← Charts, strategy docs
├── Keys\                  ← API credentials (never modify)
└── Screenshots\           ← Visual references
```

---

## Workflow Files — Quick Reference

| File | Role | Runs |
|------|------|------|
| `Daily Signal Scanner.json` | Scans watchlist, generates BUY/SELL signals, writes to Airtable | Daily |
| `Decision Executor.json` | Reads pending decisions, executes trades, updates Active Trades | On trigger |
| `Price Updater.json` | Updates current prices for all open positions | Daily |
| `Trade Tracker.json` | Calculates performance metrics, saves to Airtable | Daily/Weekly |
| `Weekly Stock Scout.json` | Screens for new candidates to add to watchlist | Weekly |

---

## Skills Folder

The `Skills\` folder contains reusable reference documents that explain how to
approach specific analytical tasks when working on these workflows.

Load the relevant skill file before working on:
- Signal logic → `Skills\signal-analysis.md`
- Risk/stop-loss logic → `Skills\risk-management.md`

---

## Key Rules (Stocks-Specific)

1. **Never modify workflow IDs or node IDs** — they are referenced by n8n internally
2. **Airtable field names are case-sensitive** — verify against `Airtable\` CSV exports
3. **Loop variable scoping** — nodes INSIDE a loop must use `$json`, never `$('NodeName').item.json`
4. **HTTP nodes replace `$input`** — always spread original data in the next Code node
5. **No live API calls during review** — FMP, Airtable, and Telegram all cost money or have rate limits

---

## Do Not Touch

- `Keys\` — credentials, never edit or commit changes
- `Workflows\Old\` — legacy files, kept for reference only
- Node IDs, credential IDs inside any workflow JSON
