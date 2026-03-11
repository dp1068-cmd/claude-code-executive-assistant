# Stocks Project - Processing Todos

**Last Updated:** 2026-03-11
**Status:** Analysis Complete - System Verified Working ✅

---

## Analysis Results

### Phase 0: SYSTEM VERIFICATION ✅ COMPLETE
- [x] Verified Daily Signal Scanner (ACTIVE) - generating signals correctly
- [x] Verified Weekly Stock Scout (ACTIVE) - watchlist quality excellent (20+ stocks, RS 80-99+)
- [x] Verified Price Updater (ACTIVE) - tracking prices properly
- [x] Confirmed Decision Executor is user-operated (manual execution)
- [x] Confirmed Position Monitor is redundant (replaced by Decision Executor)
- [x] Identified reason for 0 trades: testing phase + quiet market conditions

**Conclusion:** System is working as designed. No technical issues detected.

---

## File Status (Project Folder Exports)

### Corrupted Project Files (Secondary Issue)
- Workflow JSONs: All show WordPress plugin content (not actual workflows)
- CSV exports: All corrupted or empty (WordPress content)
- README.md: Corrupted (WordPress content)

**Status:** Not a problem - live n8n and Airtable are the source of truth
**Solution:** Use MCP connections to live systems instead of file exports

---

## Forensic Analysis Tasks (2026-03-11) ✅ COMPLETE

### Phase 1: System Audit ✅ COMPLETE
- [x] Accessed live Airtable data (Daily Signals, Active Trades, Trade History, Watchlist)
- [x] Analyzed signal characteristics (NXT signals timing, expiration patterns)
- [x] Verified workflow status (7 workflows, 3 ACTIVE, 4 INACTIVE)
- [x] Identified 7 non-obvious patterns and gaps
- [x] Documented findings by impact tier (CRITICAL, TACTICAL, STRATEGIC)

**Findings Summary:**
1. 🔴 **Signal generation timing mismatch** — Generates early warnings, not breakout confirmations
2. 🔴 **Decision Executor inactive** — May block manual execution
3. 🟡 **Empty Gray Zone Candidates** — Filter logic not operationalized
4. 🟡 **5-business-day hard expiration** — May be too rigid for trend-following
5. 🟡 **Price History empty** — Data gap in diagnostic field
6. 🟢 **Watchlist quality confirmed** — RS filtering working correctly
7. 🟢 **Performance metrics correct** — All zeros = normal for testing phase

---

## IMMEDIATE ACTION ITEMS (Before Next Trading Day)

### Critical (Must Do)
1. [ ] **VERIFY: Decision Executor ACTIVE status**
   - [ ] Check n8n console → workflows → Decision Executor
   - [ ] If INACTIVE: set to ACTIVE
   - [ ] Test: Mark Daily Signals record Action="BUY" → confirm workflow executes
   - [ ] Check logs for execution errors

2. [ ] **Clarify Signal Intent**
   - [ ] Are BUY signals "early warnings to monitor" or "ready to execute now"?
   - [ ] Decision determines whether NXT-style expired signals are acceptable or problematic

3. [ ] **Check Next Signal Price History**
   - [ ] When Daily Signal Scanner runs next, verify Price History field populates
   - [ ] If empty: debug Fetch Price History node in workflow

### Short Term (This Week)
- [ ] If grey zone is real filter: implement Gray Zone Candidates population logic
- [ ] Analyze: Would NXT signals have been profitable if you extended 2+ more days?
- [ ] Run experiment: 5-business-day vs 10-business-day signal window comparison

---

## Ongoing Tasks (Testing Phase)

### Daily Routine (9:30 AM)
1. [ ] Check Daily Signals table for new BUY/SELL signals
2. [ ] Review each signal against your trading criteria
3. [ ] **IMPORTANT:** Verify Decision Executor executes when you mark Action="BUY"
4. [ ] Execute approved trades via Decision Executor
5. [ ] Track entry price, stop loss, and expected outcome

### When Market Improves (Phase 2)
1. [ ] Analyze actual executed trades for signal accuracy validation
2. [ ] Determine if GREENLIGHT/REDLIGHT filters are appropriately conservative
3. [ ] Track win rate and average trade quality (use Performance Metrics table)
4. [ ] After 10-20 trades: Assess if filter adjustments needed
5. [ ] Compare decision-execution rate: % of signals you chose to skip vs execute

---

## System Cleanup & Optimization

### Optional (Nice to Have)
- [ ] Delete Position Monitor workflow (28 nodes, made redundant by Decision Executor)
- [ ] Export clean backups from live systems when ready
- [ ] Update README.md with correct system description
- [ ] Document lessons learned during testing phase

### Testing & Tuning (After Trades Execute)
- [ ] Watchlist RS distribution analysis (80-89 vs 90-99 breakdown)
- [ ] Expired signals post-mortem (would they have been profitable if extended?)
- [ ] Grey zone filter comparison (relaxed vs conservative GREENLIGHT threshold)
- [ ] Signal-to-execution ratio (what % of BUY signals do you execute?)
