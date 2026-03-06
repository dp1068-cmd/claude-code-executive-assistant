---
name: risk-management
description: "Auto-invoke when working on stop-loss logic, position monitoring, trade sizing, or risk limits. Explains how stop-loss levels are set, tracked, and managed across the system."
---

# Skill: Risk Management

**Project:** Stocks — TrendScout System
**Used by:** Daily Signal Scanner, Decision Executor, Price Updater

---

## What This Skill Covers

How stop-loss levels, position sizing, and risk limits work in this system.
Load this file when working on exit logic, stop-loss fields, or trade sizing.

---

## Stop-Loss Logic

Stop-loss is calculated at signal generation time and stored in Airtable.

```
stopLoss = entryPrice × (1 - stopLossPct)
```

`stopLossPct` is defined per signal type and market condition in `Generate Signals`.

**Fields in Daily Signals table:**
- `entryPrice` — price at which the trade would be entered
- `stopLoss` — absolute price level to exit if breached
- `Distance To Stop %` — `(currentPrice - stopLoss) / currentPrice × 100`

---

## Position Monitoring (Price Updater)

The Price Updater workflow runs daily and:
1. Reads all `Open` positions from Active Trades
2. Fetches current price for each ticker
3. Updates `currentPrice`, `unrealizedPL`, `unrealizedPLPct`
4. Flags positions where `currentPrice ≤ stopLoss` (near stop-loss alert)

**Airtable view for near-stop positions:** `Active Trades-Near Stop Loss.csv`

---

## Trade Sizing Rules

Trade sizing is NOT automated — the user decides position size manually.
The system generates signals and tracks performance; it does not submit orders.

**What the system does:**
- Generates entry/exit levels
- Tracks open positions
- Calculates P&L and performance metrics

**What the user does:**
- Reviews signals in Airtable
- Marks Action = BUY/SELL/SKIP
- Executes the actual trade in their brokerage

---

## Market Condition Gating

New BUY signals are only generated when:
- Market Condition = `🟢 GREENLIGHT` (stored in System Settings table)

When Market Condition = `🔴 REDLIGHT`:
- Scanner still runs
- Existing monitoring signals are updated
- No new BUY signals are created
- SELL signals are still generated (risk management takes priority)

---

## Risk Fields in Airtable

### Active Trades Table
| Field | Type | Notes |
|-------|------|-------|
| `entryPrice` | Number | Price at trade entry |
| `stopLoss` | Number | Exit level if breached |
| `currentPrice` | Number | Updated daily by Price Updater |
| `unrealizedPL` | Currency | `(currentPrice - entryPrice) × shares` |
| `unrealizedPLPct` | Percent | `(currentPrice - entryPrice) / entryPrice` |

### Daily Signals Table
| Field | Type | Notes |
|-------|------|-------|
| `entryPrice` | Number | Projected entry at signal time |
| `stopLoss` | Number | Stop level at signal time |
| `Distance To Stop %` | Percent | How far current price is from stop |
| `Change From Yesterday %` | Percent | Daily movement |
| `Change From Start %` | Percent | Cumulative since monitoring start |

---

## Performance Tracking

Trade Tracker workflow calculates monthly performance and writes to
`Performance Metrics` table (UPSERT on Period field to prevent duplicates).

Key metrics tracked:
- Win rate (%)
- Average winner / average loser
- Profit factor
- Total return by period
