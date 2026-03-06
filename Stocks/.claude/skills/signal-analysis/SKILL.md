---
name: signal-analysis
description: "Auto-invoke when working on signal generation logic, routing, scoring, or monitoring windows. Explains how trade signals are created, scored, lifecycle, and critical loop variable rules."
---

# Skill: Signal Analysis

**Project:** Stocks — TrendScout System
**Used by:** Daily Signal Scanner, Weekly Stock Scout

---

## What This Skill Covers

How to reason about and work with trade signals in this system. Load this file
when working on signal generation logic, routing, or scoring.

---

## Signal Types

| Signal | Meaning | Source |
|--------|---------|--------|
| `BUY` | Stock meets entry criteria — begin monitoring | Daily Signal Scanner |
| `SELL` | Open position meets exit criteria | Daily Signal Scanner |
| `HOLD` | Stock in watchlist already owned — no new signal | Daily Signal Scanner |
| `NONE` | Stock scanned but does not qualify | Daily Signal Scanner |

---

## Signal Lifecycle

```
Stock qualifies on Day 1
    → Scanner creates BUY signal
    → Status = 'New', Monitoring Start Date = today
    → Confirmation Due = +5 business days

Day 2–5: stock still qualifies
    → Scanner UPDATES same signal
    → Status = 'Monitoring'
    → Change From Yesterday %, Price History updated

Day 6+ (business days): isMonitoringExpired = true
    → Signal becomes NONE
    → Routed to "Expire Dead Signals"

User marks Action = BUY in Airtable
    → Decision Executor creates Active Trade
    → Status = 'Executed', Executed = TRUE

User marks Action = SELL
    → Decision Executor closes Active Trade, creates Trade History
    → Status = 'Executed'

User marks Action = SKIP
    → Status = 'Skipped', Executed = TRUE
```

---

## Signal Scoring Logic

Signals are scored by `Generate Signals` (Code node in Daily Signal Scanner).

Key scoring inputs:
- **Relative Strength (RS)** — stock strength vs market benchmark
- **Price vs 52-week high** — proximity to breakout level
- **Volume** — above/below average
- **Market Condition** — `🟢 GREENLIGHT` only generates new BUY signals

Signal is suppressed (becomes HOLD or NONE) when:
- Stock is already in Active Trades (owned position)
- Market Condition = `🔴 REDLIGHT`
- Price has not held above entry level

---

## Critical Expression Rules Inside Loops

The scanner loops over each stock. Inside that loop:

```javascript
// CORRECT — uses current item's data
$json.action.entryPrice

// WRONG — references stale cached data from first iteration
$('Route Signal').item.json.action.entryPrice
```

**Rule:** Any node INSIDE the loop must use `$json` or the enrichment Code node output —
never reference a Switch/Route node via `.item.json` from inside a loop.

---

## Monitoring Window Calculation

Uses business days (weekdays only, no weekends):

```javascript
// From Generate Signals Code node:
function countBusinessDays(startDate, endDate) { ... }
function addBusinessDays(date, days) { ... }

// isMonitoringExpired = true when businessDaysSinceStart >= 5
```

---

## Data Sources

| Field | Source | Notes |
|-------|--------|-------|
| `previousClose` | FMP quote API | Extracted in Generate Signals — no extra call |
| `Price History` | FMP historical price EOD | Only for BUY signals (~5–15 API calls/day) |
| `entryPrice` | Calculated in Generate Signals | Based on breakout level |
| `stopLoss` | Calculated in Generate Signals | % below entry |

---

## Common Bugs to Check

1. **Stale loop context** — nodes INSIDE loops must use `$json`, never `.item.json` from outside
2. **HTTP node replacing input** — Enrich Buy Signal pattern: always spread original data
3. **HOLD signals** — stock is owned, scanner should skip creating new BUY
4. **Expiry logic** — `isMonitoringExpired` uses business days, not calendar days
